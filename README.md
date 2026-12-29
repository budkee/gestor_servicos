# 7_gestor-servicos — Orçamento Digital (Gestor de Serviços)

> Sistema web multiusuário de orçamentos/propostas comerciais ("Orçamento Digital") com backend Django REST + JWT, exportação em PDF (WeasyPrint) e frontend Next.js, voltado a prestadores de serviços que precisam controlar clientes, itens, descontos e condições de pagamento.

**Status:** `ativo` (funcional, com bugs conhecidos de testes/cálculo de pagamento, `.env.example` incompleto para pgAdmin e CI nunca executada — detalhes abaixo) · **Domínio/cliente:** prestadores de serviços / orçamentos comerciais (multiusuário com isolamento por dono) · **Herança:** mãe `Desenvolvimento`

## O que é / Para que serve

Repositório público `https://github.com/budkee/gestor_servicos` (licença **GPL-3.0**). **Atenção ao nome:** a pasta na mãe é `7_gestor-servicos`, mas o repositório no GitHub chama-se **`gestor_servicos`** (com underscore e sem `7_`).

O produto é um "Orçamento Digital": cada usuário cadastrado possui seus próprios **clientes** e **orçamentos** (isolamento por `usuario` no backend), compõe orçamentos com múltiplos **itens** (confecção, ajuste etc.), aplica descontos, registra condições de **pagamento** (forma, prazo de entrega), simula valores rapidamente e exporta o orçamento em **PDF** com layout em HTML/CSS e identidade visual (logo SVG).

Possui **duas interfaces sobre o mesmo backend Django**:
1. **Frontend SPA/SSR em Next.js** (porta `3000`) com telas de login, cadastro, recuperação de senha e gestão de orçamentos (`/orcamentos`), que conversa com o backend via route handlers server-side do Next.
2. **Interface web server-rendered do próprio Django** (`/orcamentos/<pk>/` via template `orcamento_detail.html`, protegida por `LoginRequiredMixin`) e **Django Admin** em `/admin/`, além da **API REST** para consumo externo.

> **Branches**: `main` e `develop` existem localmente/remotamente; o checkout local na máquina do autor estava em `hotfix/1.1` (no mesmo commit de `main`/`origin/main`: `203590d`, *"hotfix and merging develop w/ main"*). Nenhuma alteração de branch foi feita neste lote.

## Features e status

### Implementado

- [x] **Autenticação JWT e gestão de conta** (DRF SimpleJWT):
  - Obtenção e refresh de token: `POST /token/` e `POST /token/refresh/` (access token de **60 min**, refresh de **1 dia**, header `Authorization: Bearer <token>`)
  - Registro de usuário `POST /auth/register/`, solicitação e confirmação de redefinição de senha `POST /auth/password-reset/` e `POST /auth/password-reset/confirm/` (`src/backend/core/auth_api.py`)
  - Sessão clássica do Django para as páginas HTML/admin (`/accounts/`, `/admin/`)
- [x] **Isolamento multiusuário nos dados**: models `Cliente` e `Orcamento` têm FK `usuario`; `OrcamentoListCreateView` e `OrcamentoRetrieveUpdateDestroyView` filtram `usuario=self.request.user` (`get_object_or_404` garante 404 ao tentar acessar orçamento de outro usuário); serializador restringe `cliente` aos clientes do usuário autenticado e valida `cliente.usuario_id == usuario.id`
- [x] **Numeração segura de orçamento** (`numero_registro` único por ano, gerado por `_gerar_numero_seguro()` no `save`, formato `RB-<ano>-<sequencial>` — ex.: `RB-2026-001`)
- [x] **Itens e atomicidade de cálculos** (`apps/orcamentos/services/calculos.py` e `atomicidade.py`):
  - Múltiplos itens por orçamento (`ItemOrcamento`, tipos `ORCAMENTO`, `CONFECCAO`, `AJUSTE`) com quantidade, preço unitário e valor calculado no `save` + compatibilidade transitória com payload legado de item único (`descricao`/`quantidade`/`preco_unitario` no topo)
  - Serviços com `transaction.atomic` e `select_for_update` (`criar_item`, `atualizar_item`, `remover_item`, `recalcular_orcamento`) e endpoint dedicado `POST /orcamentos/api/<pk>/itens/`
- [x] **Simulação rápida de valores**: `POST /orcamentos/api/simular/` (`SimularOrcamentoSerializer`: quantidade, preço unitário, desconto percentual → subtotal, desconto em valor e total), usado pelo botão de simulação do frontend
- [x] **CRUD REST completo de orçamentos** (`/orcamentos/api/` e `/orcamentos/api/<int:pk>/`) com criação/cadastro de cliente associado (`ClienteSerializer`, `OrcamentoSerializer` aceitando tanto `cliente` existente quanto dados `cliente_nome`, `cpf_cnpj`, `email`, `celular_wpp`, `instagram`, `facebook`)
- [x] **Exportação em PDF protegida** (`GET /orcamentos/<pk>/pdf/`, view `gerar_pdf_orcamento`): protegida por `@api_view`, `@authentication_classes([JWTAuthentication, SessionAuthentication])` e `IsAuthenticated`, buscando com `get_object_or_404(..., usuario=request.user)` — exige login e só exporta orçamento do próprio usuário. Usa **WeasyPrint 68.1** renderizando `templates/orcamentos/orcamento_pdf.html` + CSS + `static/orcamentos/img/logo-atelie.svg`
- [x] **Frontend Next.js completo** (código em `src/frontend/src/`):
  - Páginas públicas: `/login`, `/register`, `/forgot`, `/reset`
  - Páginas autenticadas em `(app)/orcamentos`: listagem (`page.tsx`), novo orçamento (`novo/`) e detalhe (`[id]/`)
  - Route handlers em `src/frontend/src/app/api/` que intermediam chamadas ao backend: `/api/login`, `/api/logout`, `/api/register`, `/api/password-reset*` e `/api/orcamentos/[id]/pdf` (proxy/download do PDF), `/api/orcamentos/simular` (`API_URL` interna `http://backend:8000` dentro da rede Docker)
- [x] **Dockerfiles e Compose funcionais para dev e prod**:
  - Dev: `compose.yml` (validado com `docker compose config --quiet`) sobe `frontend`, `backend` (roda `migrate` + `runserver`), `db` (PostgreSQL 16 com healthcheck) e `pgadmin`
  - Prod: `compose.prod.yml` usa `Dockerfile.prod` multi-stage do Next (`npm run build`) e Gunicorn 3 workers no backend (`migrate --noinput` + `collectstatic --noinput`), com PostgreSQL 16 **sem publicação de porta no host**
  - Dockerfiles do backend instalam corretamente as libs nativas do WeasyPrint (`libpango-1.0-0`, `libpangoft2-1.0-0`, `libpangocairo-1.0-0`, `libcairo2`, `libgdk-pixbuf-2.0-0`, `libffi-dev`, `shared-mime-info`)
- [x] **Suíte de testes unitários/de API presente** em `src/backend/apps/orcamentos/tests/` (`test_services.py`, `test_auth_api.py`, `test_models.py`, `test_api.py` — cobre cálculos, modelos, auth, login obrigatório, simulação e PDF)
- [x] Higiene de segredos principais: `.env` e `.env.prod` reais **nunca foram commitados** (`.gitignore` os cobre). Existe `src/frontend/.env.local` versionado, mas ele contém **apenas URLs não secretas** (`NEXT_PUBLIC_API_URL=http://localhost:8000` e `API_URL=http://localhost:8000`)

### Problemas conhecidos (documentados — NÃO corrigidos neste lote)

- [~] **6 de 27 testes do backend falham no estado atual** (verificado rodando `manage.py test apps.orcamentos.tests` em ambiente isolado com SQLite `:memory:`, `Django==6.0.2` e stub de header PDF apenas para contornar a falta de `libpango` no macOS — **21 passaram, 6 falharam**):
  - **Causa raiz comum nos testes (`test_api.py` → `OrcamentoAPITest.setUp`)**: `self.cliente` é criado **sem `usuario`** (`usuario=None`) e os `Orcamento.objects.create(cliente=self.cliente, ...)` dos testes também criam orçamentos com `usuario` nulo. Como a view e o serializer filtram por `usuario=request.user`, os objetos não pertencem ao usuário autenticado:
    - `test_criar_orcamento` recebe **400** em vez de 201 (o `cliente` do `setUp` não está no queryset `Cliente.objects.filter(usuario=request.user)` do campo — quando o cliente pertence ao usuário, o mesmo payload cria com **201**).
    - `test_criar_orcamento_sem_cliente_usa_cliente_padrao` falha na asserção: o teste esperava `Cliente Teste`, mas o backend cai no fallback de criar/usar `"Cliente padrão"` para o usuário.
    - `test_detalhar_orcamento`, `test_atualizar_orcamento`, `test_remover_orcamento` e `test_exportar_pdf` recebem **404** em vez de 200/204 porque o `Orcamento` criado direto via ORM no teste tem `usuario=None` e não passa no filtro `usuario=request.user`.
  - Ou seja: falham por **desatualização dos testes** após a introdução do isolamento por `usuario`, não por quebra do isolamento (o teste `test_exportar_pdf_requer_autenticacao` e os testes de 401/404 de usuário não autenticado passam).
  - Observação de ambiente local: `.venv` local da máquina do autor está incompleta (faltam `django-cors-headers` e `djangorestframework-simplejwt`, e `gunicorn` não está instalado) e o host macOS não tem `libpango` carregável pelo WeasyPrint. Via **Docker** (recomendado), as dependências de `requirements.txt` e as libs nativas são instaladas completas. Para rodar testes nativos com PostgreSQL real, use um `.venv` novo criado de `requirements.txt`.
- [~] **BUG DE PERSISTÊNCIA — `Pagamento` gravado com `subtotal`/`desconto_valor`/`total` zerados ao criar orçamento via API com itens + pagamento**:
  - Reproduzido em teste isolado (`POST /orcamentos/api/` com 1 item de 2 × R$ 50,00 e `pagamento.desconto_percentual = 10`): resposta HTTP 201, `Orcamento` salvo no banco corretamente (`subtotal = 100.00`, `total = 90.00`), **mas `Pagamento` salvo no banco com `subtotal = 0.00`, `desconto_valor = 0.00` e `total = 0.00`** — e um `GET /orcamentos/api/<pk>/` seguinte retorna `orcamento.subtotal = 100.00` ao lado de `pagamento.subtotal = 0.00` / `pagamento.total = 0.00`.
  - Causa no código (`serializers.py` → `_sincronizar_pagamento` chamado após `_sincronizar_itens`): `recalcular_orcamento()` faz `orcamento = Orcamento.objects.select_for_update().get(pk=...)` **recriando outra instância local** e a salva/retorna, sem atualizar os atributos do `instance` original recebido no serializer. Como `criar_item` ignora o retorno de `recalcular_orcamento(orcamento)`, `instance.subtotal` continua `0` na memória e `_sincronizar_pagamento` lê `subtotal = instance.subtotal` (`0`) para criar/atualizar `Pagamento`.
  - Impacto: campos monetários do model `Pagamento` ficam inconsistentes com `Orcamento` após criação (o PDF em `orcamento_pdf.html` usa `orcamento.subtotal` e `orcamento.total`, que estão corretos no banco, mas qualquer consumo de `pagamento.total` via API recebe `0`). Correção futura: dar `refresh_from_db` em `instance` (ou usar o retorno de `recalcular_orcamento`) antes de sincronizar `Pagamento`.
- [~] **`.env.example` incompleto para o `pgadmin` (dev)**: `compose.yml` exige `${PGADMIN_DEFAULT_EMAIL}` e `${PGADMIN_DEFAULT_PASSWORD}`, que **não estão** no `.env.example`. Sem adicioná-las manualmente ao `.env`, o container `pgadmin` falha ao iniciar (o `pgAdmin` recusa subir sem essas credenciais) e o Compose emite aviso de variável não definida.
- [~] **Reset de senha por e-mail só funciona de verdade com `DEBUG=True`** (backend de console): em `settings.py`, `EMAIL_BACKEND` de console é usado apenas quando `DEBUG=True`; não há configuração `EMAIL_HOST`/`EMAIL_PORT`/`EMAIL_HOST_USER`/`EMAIL_HOST_PASSWORD` via env. Com `DEBUG=False` (produção), o Django tenta conectar no SMTP padrão `localhost:25`, fazendo o envio do link de redefinição de senha falhar silenciosamente ou por exceção. `from_email` está fixo como `no-reply@orcamentodigital.local`.
- [~] **CI/CD de deploy (`deploy.yml`) nunca executou no GitHub**: workflow `.github/workflows/deploy.yml` dispara em push para `develop`/`main` e faz build/push de imagens Docker Hub `budke/gestor-servicos-backend:latest` e `budke/gestor-servicos-frontend:latest` usando secrets `DOCKERHUB_USERNAME` e `DOCKERHUB_TOKEN`. Consulta à API do GitHub (`actions/runs`) retornou `total_count: 0` — **0 execuções** (workflow nunca disparado ou recém-adicionado em branch não padrão). Além disso:
  - Namespace Docker Hub usado na tag é **`budke`** (diferente do usuário GitHub **`budkee`**) — conferir se o usuário Docker Hub real é `budke` mesmo.
  - `compose.prod.yml` está com as linhas `image:` **comentadas** (faz `build` local dos Dockerfiles), então o deploy de produção hoje **não consome** as imagens que o CI pretende publicar.
- [~] **Dívidas técnicas menores de configuração/dev**:
  - `settings.py` define `CORS_ALLOW_ALL_ORIGINS = DEBUG` e também lista `corsheaders.middleware.CorsMiddleware` **duas vezes** em `MIDDLEWARE`.
  - Frontend de desenvolvimento no `compose.yml` roda `sh -c "npm install && npm run dev"` **toda vez que o container inicia** (lento; o Dockerfile já fez `npm ci`). Não há `.dockerignore` em `src/frontend/` nem em `src/backend/` (build context pode arrastar `.next`/`node_modules` locais).
  - `compose.yml` expõe PostgreSQL no host (`${POSTGRES_PORT}:5432`) e `backend` na porta `8000` com `runserver`; `pgadmin` fica em `8080:80`.
  - Não há testes automatizados no frontend (`package.json` tem apenas `dev`, `build`, `start` e `lint`).
  - `setup_docker.sh` é específico para Ubuntu (`sudo`, `apt` — instala Docker na VPS/host Linux, não rodar no macOS).
  - `src/frontend/.env.local` está versionado (hoje sem segredos, só URLs `localhost`). Se no futuro colocarem URLs internas ou chaves nele, vale mover para `.gitignore` (atenção: `.gitignore` raiz ignora `.env` e `.env.prod`, mas não `.env.local`; `src/frontend/src/.gitignore` ignora `.env*` apenas dentro de `src/frontend/src/`).

## Stack

- **Backend**: Python **3.13** (`.python-version` = `3.13.0`, imagem `python:3.13-slim`), **Django 6.0.2**, **Django REST Framework 3.16.1**, `djangorestframework-simplejwt==5.5.1`, `django-cors-headers==4.9.0`, `python-dotenv==1.2.1`, **WeasyPrint 68.1** (PDF via HTML/CSS), Pillow 12.1.1, **Gunicorn 23.0.0** (produção) e `psycopg2-binary==2.9.11`.
- **Banco de dados e admin**: **PostgreSQL 16** e **pgAdmin 4** (`dpage/pgadmin4`, apenas em dev).
- **Frontend**: Next.js **16.1.6**, React **19.2.3**, Tailwind CSS **4** (`@tailwindcss/postcss`), TypeScript 5 e ESLint 9 (`node:20-slim` nas imagens Docker). Código em `src/frontend/src/` (contexto de build do Docker é `src/frontend`, que copia `./src`).
- **Infra / DevOps**: Docker e Docker Compose, Dockerfiles separados para dev e prod (`src/backend/Dockerfile` + `Dockerfile.prod`, `src/frontend/Dockerfile` + `Dockerfile.prod`), GitHub Actions (`.github/workflows/deploy.yml` — ainda sem execuções), scripts `setup_docker.sh` (Ubuntu) e `pyenv_virtualenv_setup.sh`.
- **Licença**: GNU General Public License v3.0 (`LICENSE`).

## Como instalar e executar (Docker)

### Pré-requisitos

- Docker em execução e Docker Compose v2 (`docker compose version`).
- Git com submódulos (clone normal ou via mãe `Desenvolvimento`).
- **Nunca** versionar `.env` ou `.env.prod`.

### A. Ambiente de desenvolvimento (`compose.yml`)

1. Crie o `.env` a partir do exemplo e **adicione as chaves do pgAdmin que faltam no exemplo**:

```sh
cp .env.example .env
```

Edite o `.env` e confira/preencha (valores de exemplo seguros para uso **somente local**):

```dotenv
# Obrigatórios em qualquer caso:
DEBUG=True
SECRET_KEY=<gere uma chave local: python3 -c "import secrets; print(secrets.token_urlsafe(50))">
ALLOWED_HOSTS=localhost,127.0.0.1
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000
CSRF_TRUSTED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000,http://localhost:8000
SECURE_SSL_REDIRECT=False
FRONTEND_URL=http://localhost:3000

# Banco PostgreSQL (atenção: backend dentro do Compose precisa de POSTGRES_HOST=db):
POSTGRES_DB=orcamentos
POSTGRES_USER=postgres
POSTGRES_PASSWORD=<senha_local_forte>
POSTGRES_HOST=db
POSTGRES_PORT=5432
TZ=America/Campo_Grande

# Frontend no navegador precisa alcançar a URL publicada no HOST (não use "backend" aqui):
NEXT_PUBLIC_API_URL=http://localhost:8000

# ADICIONAR MANUALMENTE (ausentes do .env.example, obrigatórias para o container pgadmin):
PGADMIN_DEFAULT_EMAIL=admin@localhost.local
PGADMIN_DEFAULT_PASSWORD=<senha_pgadmin_local>
```

> **Por que `POSTGRES_HOST=db` e `NEXT_PUBLIC_API_URL=http://localhost:8000`?**
> - Dentro do container `backend`, o hostname do banco é o nome do serviço no Compose (`db`), não `localhost`. Como `env_file: .env` injeta `POSTGRES_HOST` no container, deixe `POSTGRES_HOST=db` no `.env`.
> - Já `NEXT_PUBLIC_API_URL` é embutida no JavaScript executado **no navegador da sua máquina**, por isso deve ser `http://localhost:8000` (e não `http://backend:8000`, que só existe na rede interna do Docker). As chamadas server-side do Next (route handlers em `/api/...`) usam `API_URL`, que o próprio `compose.yml` sobrescreve para `http://backend:8000` dentro do container.
> - O arquivo `src/frontend/.env.local` versionado aponta para `http://localhost:8000` e o bind mount de dev monta `./src/frontend` em `/app`, mas o `compose.yml` também injeta `environment` com `${NEXT_PUBLIC_API_URL}` — mantenha ambos coerentes com `http://localhost:8000`.

2. Suba os containers:

```sh
docker compose up -d --build
docker compose ps
docker compose logs -f backend frontend
```

> O `backend` executa `python manage.py migrate` antes de subir o `runserver 0.0.0.0:8000` — ele espera o healthcheck do `db` (`depends_on` com `condition: service_healthy`). O primeiro build instala `libpango`/`cairo` e compila pacotes Python, podendo levar alguns minutos.

3. Acessos:

| Serviço | URL no host | Observação |
|---|---|---|
| **Frontend Next.js (app principal)** | http://localhost:3000 | Telas `/login`, `/register`, `/orcamentos` etc. |
| **Backend API / Django** | http://localhost:8000 | `POST /token/`, `/orcamentos/api/`, `/admin/` (admin criado via `createsuperuser`) |
| **pgAdmin 4** | http://localhost:8080 | Login com `PGADMIN_DEFAULT_EMAIL` e `PGADMIN_DEFAULT_PASSWORD` do seu `.env` |
| **PostgreSQL** | `localhost:${POSTGRES_PORT}` (padrão `5432`) | Publicado no host para conexão com clientes SQL locais |

4. Comandos úteis de manutenção (sempre na raiz do projeto):

```sh
# Criar superusuário do Django admin (interativo)
docker compose exec backend python manage.py createsuperuser

# Rodar a suíte de testes dentro do container (usa Postgres do compose; veja ressalvas acima sobre os 6 testes desatualizados)
docker compose exec backend python manage.py test apps.orcamentos.tests

# Parar e limpar
docker compose down          # para containers, PRESERVA o volume postgres_data (dados do banco)
docker compose down -v       # CUIDADO: apaga o volume postgres_data (perde todos os clientes/orçamentos locais)
```

### B. Ambiente de produção (`compose.prod.yml`)

1. Crie `.env.prod` a partir do modelo `.env.prod.example`:

```sh
cp .env.prod.example .env.prod
```

Preencha obrigatoriamente com valores reais/seguros: `SECRET_KEY` forte, `DEBUG=False`, `ALLOWED_HOSTS` (domínio real / IP Tailscale), `CORS_ALLOWED_ORIGINS`, `CSRF_TRUSTED_ORIGINS`, `SECURE_SSL_REDIRECT` (conforme TLS do proxy reverso), `FRONTEND_URL`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` fortes, `POSTGRES_HOST=db`, `POSTGRES_PORT=5432`, `NEXT_PUBLIC_API_URL` (URL **pública** da API alcançável pelo navegador do cliente) e `COMPOSE_PROJECT_NAME`/`DJANGO_ENV` conforme modelo. O `.env.prod` local do autor aponta para hostnames de rede **Tailscale** (`.ts.net`), indicando que o alvo de produção é uma VPS acessível pela tailnet com proxy/HTTPS na frente.

2. Suba com **`--env-file .env.prod`**:

```sh
docker compose -f compose.prod.yml --env-file .env.prod up -d --build
```

> **Por que passar `--env-file .env.prod`?** O `env_file:` interno do `compose.prod.yml` usa `${ENV_FILE:-.env.prod}` (lê `.env.prod` dentro dos containers), **mas** a interpolação `${POSTGRES_DB}`, `${POSTGRES_USER}`, `${NEXT_PUBLIC_API_URL}` etc. do próprio YAML é resolvida pelo Compose a partir de `.env` ou da opção `--env-file`. Passar `--env-file .env.prod` garante as duas coisas de uma vez (alternativa suportada pelo YAML: `ENV_FILE=.env.prod` junto com `.env` presente).

3. Características de produção:
   - `backend` sobe com `gunicorn core.wsgi:application --bind 0.0.0.0:8000 --workers 3` após `migrate --noinput` e `collectstatic --noinput`.
   - `frontend` usa build de produção do Next (`Dockerfile.prod` multi-stage, `npm run start`) na porta `3000`.
   - `db` (PostgreSQL 16) **não publica porta no host** — só é acessível internamente pelos containers na rede do Compose.
   - `pgadmin` **não existe** em `compose.prod.yml`.
   - Portas expostas no host: **frontend `3000:3000`** e **backend `8000:8000`** — recomenda-se colocar Caddy/Nginx/Traefik com TLS à frente (ex.: API em `api.dominio.com.br` → `127.0.0.1:8000`, app em `app.dominio.com.br` → `127.0.0.1:3000`) e restringir `8000` a `127.0.0.1` caso só o proxy precise acessá-lo.
   - **Limitação atual**: com `DEBUG=False`, e-mails de redefinição de senha **não têm SMTP configurado** (ver Problemas conhecidos) — configure SMTP em `settings.py` antes de usar fluxo `/forgot` em produção.

Para parar produção:

```sh
docker compose -f compose.prod.yml --env-file .env.prod down        # preserva postgres_data
docker compose -f compose.prod.yml --env-file .env.prod down -v     # APAGA o banco de produção — nunca rodar sem backup!
```

### C. Executar sem Docker (nativo — opcional, apenas dev)

Exige PostgreSQL rodando localmente e bibliotecas nativas do WeasyPrint instaladas no SO (no macOS via Homebrew: `brew install pango cairo gdk-pixbuf libffi`; no Ubuntu: `libpango-1.0-0 libpangocairo-1.0-0 libcairo2 libgdk-pixbuf-2.0-0 libffi-dev shared-mime-info`).

```sh
# Backend (na raiz do repo):
python3.13 -m venv .venv
source .venv/bin/activate
pip install -r src/backend/requirements.txt
# Configure variáveis no shell ou em .env (POSTGRES_HOST=localhost etc.)
export DJANGO_SETTINGS_MODULE=core.settings
cd src/backend
python manage.py migrate
python manage.py runserver 0.0.0.0:8000

# Frontend (em OUTRO terminal, a partir da raiz do repo — o package.json fica em src/frontend/src/):
cd src/frontend/src
npm ci
npm run dev          # http://localhost:3000
```

> `pyenv_virtualenv_setup.sh` existe na raiz como helper para quem usa `pyenv` + `pyenv-virtualenv` (lê `.python-version` = `3.13.0`), mas criar `venv` padrão funciona igual. Lembre-se que sem Docker é preciso rodar `npm install`/`npm ci` em **`src/frontend/src/`** (onde estão `package.json` e `package-lock.json`), não direto em `src/frontend/`.

## Estrutura do repo

```text
7_gestor-servicos/                 # submódulo da mãe (remote budkee/gestor_servicos — PÚBLICO, GPL-3.0)
├── compose.yml                    # dev: frontend (:3000), backend (:8000), db (:${POSTGRES_PORT}), pgadmin (:8080)
├── compose.prod.yml               # prod: frontend (:3000, Next build), backend (:8000, Gunicorn), db (rede interna)
├── .env.example                   # modelo dev (FALTA PGADMIN_DEFAULT_EMAIL / PGADMIN_DEFAULT_PASSWORD)
├── .env.prod.example              # modelo produção (usa ENV_FILE no compose.prod.yml)
├── .gitignore                     # cobre .env, .env.prod, .venv, __pycache__ etc. (não cobre .env.local na raiz do front)
├── .github/
│   └── workflows/
│       └── deploy.yml             # build/push Docker Hub em push main/develop (0 runs até agora)
├── setup_docker.sh                # instalação Docker para Ubuntu (sudo/apt — não usar no macOS)
├── pyenv_virtualenv_setup.sh      # helper pyenv/virtualenv para Python 3.13.0
├── .python-version                # 3.13.0
├── LICENSE                        # GNU GPL v3
├── README.md
├── src/
│   ├── backend/                   # Django 6 + DRF (contexto Docker ./src/backend)
│   │   ├── Dockerfile             # dev (python:3.13-slim + libpango/cairo + requirements.txt)
│   │   ├── Dockerfile.prod        # prod (CMD gunicorn — compose.prod.yml também sobrescreve com migrate+collectstatic)
│   │   ├── requirements.txt
│   │   ├── manage.py
│   │   ├── core/                  # settings.py, urls.py, wsgi.py, asgi.py, auth_api.py (register/reset senha)
│   │   └── apps/
│   │       └── orcamentos/
│   │           ├── models.py      # Cliente, Orcamento, ItemOrcamento, Pagamento (FK usuario e numeração anual)
│   │           ├── services/      # calculos.py e atomicidade.py (transações, lock, recálculo)
│   │           ├── api/           # views.py, serializers.py, urls.py (CRUD, itens, simular, PDF)
│   │           ├── migrations/    # migrações do Django
│   │           ├── templates/orcamentos/   # orcamento_pdf.html, orcamento_detail.html, login.html, form
│   │           ├── static/orcamentos/      # css e img (logo SVG usado no PDF)
│   │           └── tests/         # test_services.py, test_auth_api.py, test_models.py, test_api.py
│   └── frontend/                  # contexto Docker ./src/frontend (Dockerfiles copiam ./src)
│       ├── Dockerfile             # dev (node:20-slim, npm ci em /app/src, roda npm run dev)
│       ├── Dockerfile.prod        # prod (multi-stage deps/builder/runner, next build + next start)
│       ├── .env.local             # versionado (apenas URLs localhost, sem segredos)
│       └── src/                   # AQUI fica a aplicação Next.js (package.json, package-lock.json, next.config.mjs)
│           ├── package.json
│           ├── next.config.mjs
│           └── src/               # App Router do Next 16: /login, /register, /forgot, /reset,
│                                  #   (app)/orcamentos (lista, [id], novo), route handlers /api/*,
│                                  #   componentes, lib e middleware de autenticação
└── (sem submódulos próprios)
```

## Pendências / próximos passos

1. **Corrigir o bug de persistência de `Pagamento` zerado** (`_sincronizar_pagamento` lendo `instance.subtotal` desatualizado após `recalcular_orcamento` não propagar para `instance` — usar o retorno de `recalcular_orcamento` ou `instance.refresh_from_db()` antes de criar/atualizar `Pagamento`) e adicionar um teste de regressão que verifique `Pagamento.total` no banco após `POST /orcamentos/api/` com itens.
2. **Atualizar `OrcamentoAPITest`** para criar `Cliente` e `Orcamento` com `usuario=self.user` (mantendo testes específicos separados para provar que cliente/orçamento de *outro* usuário retorna 400/404 corretamente), e alinhar a expectativa de "cliente padrão" com a regra de negócio atual. Rodar toda a suíte no CI via Docker (ou PostgreSQL service container + libs Pango).
3. **Completar `.env.example`** com `PGADMIN_DEFAULT_EMAIL` e `PGADMIN_DEFAULT_PASSWORD` de exemplo, alinhar `.env.prod.example` com variáveis usadas no código, e adicionar `.dockerignore` em `src/backend` e `src/frontend` (ignorando `.venv`, `__pycache__`, `node_modules`, `.next`).
4. **Configurar e-mail transacional real (SMTP via env)** para reset de senha em produção (`EMAIL_BACKEND`, `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USE_TLS`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD` via variáveis de ambiente) e remover duplicidade do `CorsMiddleware` em `MIDDLEWARE` / revisar `CORS_ALLOW_ALL_ORIGINS`.
5. **Destravar ou decidir sobre CI/CD Docker Hub**: verificar por que `deploy.yml` tem 0 execuções no GitHub Actions, confirmar namespace `budke` vs `budkee` no Docker Hub, definir tags por versão (`:${{ github.sha }}` / release) em vez de só `latest`, configurar `DOCKERHUB_USERNAME`/`DOCKERHUB_TOKEN` nos secrets do repo e alinhar `compose.prod.yml` para usar as imagens publicadas (ou assumir deploy por build local/pull na VPS e ajustar `deploy.yml`).
6. **Qualidade de frontend e DX**: trocar `npm install` inicial do container dev para não reinstalar a cada boot, remover `container_name` fixo se quiser rodar múltiplas cópias, adicionar lint/testes no frontend e revisar o fallback automático de `"Cliente padrão"` na criação via API (prefira exigir cliente explícito ou confirmação na UI).

## Links

- **Repositório GitHub (público, `budkee/gestor_servicos`)**: https://github.com/budkee/gestor_servicos
- **Actions (workflow `deploy.yml`)**: https://github.com/budkee/gestor_servicos/actions
- **README padrão gerado pelo create-next-app** (referência técnica do Next): [src/frontend/src/README.md](src/frontend/src/README.md)
- **Tecnologias / documentação oficial**:
  - Django 6: https://docs.djangoproject.com/en/6.0/ e Django REST Framework: https://www.django-rest-framework.org/
  - SimpleJWT: https://django-rest-framework-simplejwt.readthedocs.io/
  - WeasyPrint: https://doc.courtbouillon.org/weasyprint/stable/
  - Next.js 16: https://nextjs.org/docs e Tailwind CSS 4: https://tailwindcss.com/docs
  - PostgreSQL 16: https://www.postgresql.org/docs/16/ e pgAdmin 4: https://www.pgadmin.org/docs/
