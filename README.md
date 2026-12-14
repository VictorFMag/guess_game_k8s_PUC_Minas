# Guess Game no Kubernetes (k3d + Helm)

Este repositório contém a reimplementação, em Kubernetes, do trabalho da Unidade I (Docker Compose) baseado no
[jogo de adivinhação](https://github.com/fams/guess_game). Todos os objetos aplicados ao cluster encontram-se no
diretório [`/k8s`](k8s), organizados como um **Helm Chart** (`k8s/guess-game`).

- O código-fonte das aplicações **não foi modificado**. As instruções originais do jogo estão em
  [README-jogo.md](README-jogo.md).
- A versão em Docker Compose (Unidade I) permanece documentada em [README-docker.md](README-docker.md). Repositório
  original da Unidade I: https://github.com/VictorFMag/guess_game_PUC_Minas_CON
- As imagens estão publicadas no Docker Hub, de modo que **não é necessário construí-las**:
  - [`victorfmag/guess-game-backend:1.0.0`](https://hub.docker.com/r/victorfmag/guess-game-backend)
  - [`victorfmag/guess-game-frontend:1.0.0`](https://hub.docker.com/r/victorfmag/guess-game-frontend)

## Arquitetura

Siglas utilizadas no diagrama: HPA (*Horizontal Pod Autoscaler*, escalonador horizontal automático de pods),
PVC (*PersistentVolumeClaim*, requisição de volume persistente) e CPU (*Central Processing Unit*, unidade central de
processamento).

```mermaid
flowchart TD
    U[Navegador] -->|NodePort 30080| F[Service frontend<br/>NodePort]
    F --> FP[Deployment frontend<br/>NGINX + React]
    FP -->|/api| B[Service backend<br/>ClusterIP]
    B --> BP[Deployment backend<br/>Flask, 2 a 6 pods]
    H[HPA backend<br/>CPU 50%] -.escala.-> BP
    BP -->|db:5432| D[Service db<br/>headless]
    D --> DP[StatefulSet db<br/>Postgres 16]
    DP --- V[(PVC pgdata<br/>local-path)]
    S[Secret postgres-credentials] -.-> DP
    S -.-> BP
```

O navegador comunica-se exclusivamente com o NGINX (frontend), que serve a aplicação React na rota `/` e encaminha
as requisições de `/api/*` ao Service `backend`. Esse Service distribui as requisições entre os pods do Flask, cuja
quantidade é controlada pelo HPA.

## Componentes instalados

Todos os objetos são criados pelo chart [`k8s/guess-game`](k8s/guess-game). Os parâmetros configuráveis estão
definidos em [`values.yaml`](k8s/guess-game/values.yaml).

| Objeto | Nome | Arquivo | Função |
|---|---|---|---|
| Secret | `postgres-credentials` | `templates/postgres.yaml` | Armazena usuário, senha e nome do banco de dados, consumidos pelo Postgres e pelo backend |
| StatefulSet | `db` | `templates/postgres.yaml` | Executa o Postgres 16 com uma réplica e identidade estável (`db-0`) |
| PersistentVolumeClaim | `pgdata-db-0` | `templates/postgres.yaml` | Volume de 1 GiB para os dados, gerado pelo `volumeClaimTemplates` no StorageClass `local-path` do k3d |
| Service (headless) | `db` | `templates/postgres.yaml` | Fornece o nome DNS (*Domain Name System*) `db:5432` utilizado pelo backend |
| Deployment | `backend` | `templates/backend.yaml` | Executa a API (*Application Programming Interface*) Flask (`victorfmag/guess-game-backend`), com duas réplicas iniciais |
| Service (ClusterIP) | `backend` | `templates/backend.yaml` | Balanceia o tráfego entre os pods do backend (porta 5000), substituindo o `upstream` estático do NGINX usado no Compose |
| HorizontalPodAutoscaler | `backend` | `templates/backend.yaml` | Ajusta o backend entre **2 e 6 réplicas**, com alvo de **50%** de utilização média de CPU em relação ao *request* |
| ConfigMap | `frontend-nginx` | `templates/frontend.yaml` | Contém o `default.conf` do NGINX adaptado ao Kubernetes (encaminha `/api` ao Service `backend`) |
| Deployment | `frontend` | `templates/frontend.yaml` | Executa o NGINX com o *build* do React (`victorfmag/guess-game-frontend`) |
| Service (NodePort) | `frontend` | `templates/frontend.yaml` | Expõe a aplicação na porta **30080** do nó |

O chart também depende de dois componentes já incluídos no k3d: o **metrics-server**, que fornece as métricas de CPU
dos pods ao HPA, e o **local-path-provisioner**, responsável pelo provisionamento dinâmico dos volumes dos PVCs.

### Decisões de projeto

- **Postgres em StatefulSet com PVC:** os dados persistem à recriação do pod e a operações de `helm upgrade`. O PVC
  também não é removido por `helm uninstall`; sua exclusão deve ser feita manualmente (ver [Remoção](#remoção)).
- **Credenciais em Secret:** o backend recebe as variáveis `FLASK_DB_*` por meio de `secretKeyRef`, evitando que a
  senha conste nos manifestos dos Deployments.
- **Ordem de inicialização do backend:** a aplicação estabelece a conexão com o banco durante a inicialização. Por
  isso, o `initContainer` `wait-for-db` aguarda a resposta do `pg_isready` antes de iniciar o Flask.
- **Ordem de inicialização do frontend:** o NGINX não inicia caso não consiga resolver o nome `backend`. Como o DNS
  interno de um cluster recém-criado pode levar alguns segundos para ficar disponível, o `initContainer`
  `wait-for-backend-dns` aguarda a resolução desse nome.
- **Probes:**
  - backend: `readinessProbe` em `/health`, para que o pod só receba tráfego quando estiver apto, e `livenessProbe`
    com o mesmo `healthcheck.py` utilizado no Compose. A aplicação mantém uma única conexão com o banco e não a
    restabelece em caso de falha; quando essa conexão é perdida, a probe falha e o Kubernetes reinicia o contêiner,
    que estabelece uma nova conexão.
  - Postgres: `pg_isready`. Frontend: requisição HTTP (*Hypertext Transfer Protocol*) `GET /`.
- **HPA:** a utilização de CPU é calculada em relação ao `requests.cpu` do contêiner (100m). Por esse motivo, os
  contêineres possuem `requests` e `limits` definidos.
- **Reaproveitamento da imagem do frontend:** a imagem contém o `default.conf` do Compose, que referencia
  `backend1` e `backend2`. No Kubernetes, esse arquivo é substituído pelo ConfigMap `frontend-nginx`, montado com
  `subPath`, o que dispensa a reconstrução da imagem.
- **Acesso externo:** realizado por NodePort (30080), mapeado para o host na criação do cluster k3d. O acesso por
  `port-forward` também é suportado.

## Pré-requisitos

O projeto pode ser executado em Linux, Windows ou macOS, desde que estejam disponíveis:

- Docker ([Docker Desktop](https://docs.docker.com/get-docker/) no Windows/macOS ou Docker Engine no Linux), em execução
- [k3d](https://k3d.io/stable/#installation) 5.x
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Helm](https://helm.sh/docs/intro/install/) 3

Os comandos deste documento utilizam sintaxe bash. No Windows, recomenda-se executá-los no Git Bash ou no WSL (*Windows Subsystem for Linux*), uma
vez que o PowerShell trata as aspas do JSON (*JavaScript Object Notation*) dos exemplos com `curl` de forma diferente.

Exemplo de instalação das ferramentas no Linux, por meio dos scripts oficiais de cada projeto:

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER          # é necessário encerrar e reabrir a sessão em seguida
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
curl -fsSLo kubectl "https://dl.k8s.io/release/$(curl -fsSL https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -m 755 kubectl /usr/local/bin/kubectl && rm kubectl
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

No Windows, por meio do [winget](https://learn.microsoft.com/windows/package-manager/winget/):
`winget install k3d.k3d Kubernetes.kubectl Helm.Helm`

## Instalação e execução

**1. Clonagem do repositório**

```bash
git clone https://github.com/VictorFMag/guess_game_k8s_PUC_Minas.git
cd guess_game_k8s_PUC_Minas
```

**2. Criação do cluster k3d**, com publicação da porta 30080 (NodePort do frontend) no host:

```bash
k3d cluster create guess -p "30080:30080@server:0" --wait
kubectl get nodes
```

**3. Instalação do chart:**

```bash
helm install guess k8s/guess-game --wait --timeout 5m
kubectl get pods,svc,hpa,pvc
```

Ao final, todos os pods devem apresentar o estado `Running` e `1/1`. O backend leva alguns segundos a mais, pois
aguarda a disponibilidade do banco.

Na primeira instalação, um dos pods do backend pode apresentar `RESTARTS 1`. Esse comportamento é esperado: durante a
inicialização, o Postgres executa um servidor temporário para criar o banco e, em seguida, reinicia. O backend que se
conectou ao servidor temporário perde a conexão, a `livenessProbe` detecta a falha e o Kubernetes reinicia o
contêiner, que se conecta novamente.

**4. Acesso à aplicação:** **http://localhost:30080**

Alternativamente, sem utilizar o NodePort:

```bash
kubectl port-forward svc/frontend 8080:80
# acesso em http://localhost:8080
```

### Utilização do jogo
1. Selecionar *Create a Game* (ou *Maker* no menu), informar a senha secreta e registrar o `game_id` gerado.
2. Selecionar *Join a Game* (ou *Breaker* no menu), informar o `game_id` e realizar as tentativas.

### Teste da API

```bash
curl -X POST http://localhost:30080/api/create -H "Content-Type: application/json" -d '{"password":"kube"}'
# {"game_id":"XXXXXXXX"}
curl -X POST http://localhost:30080/api/guess/XXXXXXXX -H "Content-Type: application/json" -d '{"guess":"kube"}'
# {"result":"Correct"}
```

## Teste do escalonamento automático (HPA)

Em um terminal, acompanhar o estado do HPA:

```bash
kubectl get hpa backend -w
```

Em outro terminal, gerar carga sobre o backend por meio de um pod temporário, que executa 20 laços concorrentes de
requisições:

```bash
kubectl run carga --image=busybox:1.36 --restart=Never -- /bin/sh -c \
  'for i in $(seq 1 20); do (while true; do wget -q -O- http://backend:5000/health >/dev/null; done) & done; wait'
```

Em aproximadamente um minuto, a utilização de CPU ultrapassa o alvo de 50% e o HPA eleva o número de réplicas até o
máximo de 6 (ver as evidências 13 e 14). O pod `carga` destina-se apenas a este teste e não integra o chart.

Para encerrar a carga:

```bash
kubectl delete pod carga
```

Após o fim da carga, o HPA reduz o backend para 2 réplicas ao término da janela de estabilização (5 minutos, valor
padrão do Kubernetes).

## Teste de persistência e recuperação

```bash
# criar um jogo e registrar o game_id (ver "Teste da API")
kubectl delete pod db-0                    # o StatefulSet recria o banco utilizando o mesmo PVC
kubectl rollout restart deploy/backend     # recria os pods do backend, com novas conexões
kubectl rollout status deploy/backend
# o game_id criado anteriormente permanece válido
```

Durante a recriação do banco, os pods do backend perdem a conexão; a `livenessProbe` detecta a falha e reinicia cada
contêiner, que restabelece a conexão em alguns segundos.

## Evidências de funcionamento

A instalação foi realizada a partir de um ambiente limpo (Ubuntu 24.04, k3d v5.9.0 / k3s v1.35), seguindo
integralmente os passos deste documento. As telas do jogo foram obtidas no navegador, em `http://localhost:30080`.

**1. Imagens públicas no Docker Hub:** download das duas imagens sem autenticação (`--config` vazio), o que
demonstra que não é necessário construir as imagens nem efetuar login.

![Imagens públicas](prints/k8s/01-imagens-publicas.png)

**2. Clonagem do repositório.**

![git clone](prints/k8s/02-git-clone.png)

**3. Criação do cluster k3d** com a porta 30080 publicada; o nó encontra-se no estado `Ready`.

![k3d cluster create](prints/k8s/03-k3d-cluster.png)

**4. Instalação do Helm Chart:** release `guess` com status `deployed`.

![helm install](prints/k8s/04-helm-install.png)

**5. Pods, Services, HPA e PVC:** todos os pods em `Running`; o Service `frontend` do tipo `NodePort 80:30080`; o
`backend` do tipo ClusterIP; o HPA configurado com mínimo de 2 e máximo de 6 réplicas; e o PVC `pgdata-db-0` no
estado `Bound`, provisionado pelo `local-path`. O `RESTARTS 1` de um dos pods do backend corresponde ao caso descrito
em [Instalação e execução](#instalação-e-execução).

![kubectl get pods,svc,hpa,pvc](prints/k8s/05-pods-svc-hpa-pvc.png)

**6. Objetos criados pelo chart:** Deployments, StatefulSet, ConfigMap, Secret e HPA.

![Objetos do chart](prints/k8s/06-objetos-do-chart.png)

**7. Aplicação acessada no navegador** pelo NodePort.

![Home](prints/k8s/07-jogo-home.png)

**8. Criação de um jogo (Maker):** a senha `kubernetes` gera o `game_id`.

![Maker](prints/k8s/08-jogo-maker.png)

**9. Tentativa incorreta (Breaker):** a aplicação informa a quantidade de letras nas posições corretas.

![Breaker errado](prints/k8s/09-jogo-breaker-errado.png)

**10. Tentativa correta:** resposta `Correct`.

![Breaker certo](prints/k8s/10-jogo-breaker-certo.png)

**11. API pelo NodePort:** as rotas `/api/create` e `/api/guess` são encaminhadas pelo NGINX ao backend.

![API com curl](prints/k8s/11-api-curl.png)

**12. HPA em repouso:** 2 réplicas e baixa utilização de CPU. A saída do `kubectl top` confirma que o
metrics-server está fornecendo as métricas.

![HPA em repouso](prints/k8s/12-hpa-repouso.png)

**13. HPA sob carga:** com o pod `carga` em execução, a utilização de CPU atinge 347% do *request* e o HPA eleva o
número de réplicas para 4 e, em seguida, para 6 (valor máximo).

![HPA sob carga](prints/k8s/13-hpa-sob-carga.png)

**14. Backend escalonado:** 6 pods do backend compartilhando a carga e os eventos `SuccessfulRescale` registrados
pelo HPA.

![Backend escalado](prints/k8s/14-backend-escalado.png)

**15. Persistência e recuperação:** após a exclusão do pod do banco e a recriação dos pods do backend, o mesmo
`game_id` continua retornando `Correct`, pois os dados foram preservados no PVC.

![Persistência](prints/k8s/15-persistencia.png)

## Configuração

Os parâmetros estão definidos em [`k8s/guess-game/values.yaml`](k8s/guess-game/values.yaml) e podem ser sobrescritos
com `--set`:

```bash
# exemplo: máximo de 10 réplicas no backend e alvo de CPU de 70%
helm upgrade guess k8s/guess-game --set backend.hpa.maxReplicas=10 --set backend.hpa.targetCPUUtilization=70

# exemplo: frontend acessível apenas por port-forward (Service do tipo ClusterIP)
helm upgrade guess k8s/guess-game --set frontend.service.type=ClusterIP
```

### Atualização de versão
Após a publicação de uma nova imagem com outra *tag*, a atualização é realizada com `helm upgrade`. O Deployment
aplica a estratégia *rolling update*, substituindo os pods de forma gradual:

```bash
helm upgrade guess k8s/guess-game --set backend.tag=1.1.0
helm rollback guess        # retorna à revisão anterior, se necessário
```

## Remoção

```bash
helm uninstall guess
kubectl delete pvc pgdata-db-0     # remove os dados do banco
k3d cluster delete guess           # remove o cluster
```

## Estrutura do repositório

| Caminho | Conteúdo |
|---|---|
| `k8s/guess-game/` | Helm Chart (`Chart.yaml`, `values.yaml` e templates) |
| `prints/k8s/` | Evidências de funcionamento no Kubernetes |
| `prints/` (01 a 08) | Evidências da versão em Docker Compose |
| `Dockerfile.backend`, `Dockerfile.frontend` | Dockerfiles utilizados na geração das imagens publicadas |
| `docker-compose.yml`, `nginx/`, `docker/` | Versão em Docker Compose (Unidade I) |
| `guess/`, `repository/`, `frontend/` | Código-fonte original do jogo (não modificado) |
