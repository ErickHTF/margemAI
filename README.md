# Margem.AI — Gestão Inteligente para Microempreendedores Individuais (MEI)

Plataforma de precificação, controle de custos e fluxo de caixa simplificado para MEIs brasileiros, baseada nas recomendações do SEBRAE.

O Margem.AI ajuda o microempreendedor sem formação financeira a responder, antes de fechar uma venda, quanto realmente sobra depois de custos, taxas da maquininha e impostos. É uma aplicação web (API REST em Spring Boot + interface em React) desenvolvida como Projeto Integrador do curso de Análise e Desenvolvimento de Sistemas do IFSP, Campus Salto.

> **Versão v1 (consolidada):** este repositório reúne as entregas do MVP e da Onda 1 (PI1/PPS). A evolução contínua do projeto — incluindo a assistente conversacional **Margô** (IA), hardening de segurança/sessão e melhorias mobile/PWA — segue em [ErickHTF/margemAI-v2](https://github.com/ErickHTF/margemAI-v2).

---

## Navegação Rápida e Documentação

* [**Guia de CI, Releases e Deploy**](DEPLOY.md)
* [**Padrões de código, UI e fluxo de trabalho (cards, branches, commits e PRs)**](AGENTS.md)
* [**Contrato da API (OpenAPI 3)**](backend/src/main/resources/openapi.yaml)
* [**Quadro Kanban no GitHub Projects**](https://github.com/users/ErickHTF/projects/2/views/2)

---

## Funcionalidades

Todas as funcionalidades abaixo estão implementadas no backend (endpoints em `/v1/...`) e possuem tela no frontend.

| Módulo (menu) | O que o MEI faz | Card |
|---|---|---|
| **Conta › Meu Perfil** | Cadastro e login com JWT (access + refresh token); perfil com segmento de atuação (Comércio, Serviços, Indústria, Alimentação...) e teto anual de faturamento. | `feature/auth` |
| **Cadastros › Catálogo** | Catálogo de produtos e serviços com custo base manual ou calculado a partir dos custos variáveis vinculados. | US-06 |
| **Financeiro › Contas Empresariais** | Contas da empresa com saldo inicial e movimentos por titular (aporte, retirada, pró-labore e transferência entre contas). Vendas e despesas não lançam movimentos nessas contas automaticamente. | US-19 |
| **Financeiro › Contas a Receber** | Recebíveis parcelados com baixa e estorno de parcelas e totais a receber, recebidos e vencidos. | US-20 |
| **Financeiro › Contas a Pagar** | Contas pontuais e recorrentes com pagamento (total ou parcial), estorno e geração das recorrentes do mês. | US-21 |
| **Financeiro › Reserva Financeira** | Meta de reserva por valor fixo ou por meses de custos, com depósitos e retiradas e acompanhamento do progresso. | US-23 |
| **Financeiro › Vendas** | Registro rápido de vendas com várias formas de pagamento (dinheiro, Pix, débito, crédito à vista e parcelado), prévia do valor líquido após a taxa configurada e resumo do período. | US-10 |
| **Financeiro › Fluxo de Caixa** | Histórico e evolução mensal de receita, custos fixos e variáveis, taxas de pagamento e saldo, com os custos preservados no momento de cada venda e competência. | US-12, TECH-02 |
| **Financeiro › Dívidas e Quitação** | Dívidas com juros mensais, tarifas e parcelas; cronograma, pagamento de parcelas e simulação de quitação antecipada. | US-24 |
| **Financeiro › Custos** | Gestão de custos fixos (com rateio) e custos variáveis por produto/serviço, com filtros por categoria. | US-04, US-05 |
| **Financeiro › Calculadora Markup** | Precificação por markup no método SEBRAE, simulador de descontos e cálculo de ponto de equilíbrio (break-even); opção de incluir a taxa de pagamento configurada nas despesas variáveis. | US-07, US-09 |
| **Financeiro › Obrigações MEI** | Agenda do DAS mensal e da DASN-SIMEI anual, com status (pendente, pago/declarado), lembrete configurável (1 a 30 dias) e links para os portais oficiais. | US-25 |
| **Configurações › Padrões de Preço** | Categorias com parâmetros de precificação (margem de lucro alvo, alíquota de impostos, percentual de despesas variáveis e desconto máximo) reutilizados pela calculadora, com revalidação dos preços dos produtos da categoria. | — |
| **Configurações › Taxas de Pagamento** | Matriz global de taxas (MDR + tarifa fixa) e prazos de liquidação por forma de pagamento e número de parcelas (1x a 12x), comparada ao padrão recomendado. | US-17 |
| **Alerta de teto MEI** | Monitoramento do faturamento anual em relação ao teto do MEI (R$ 81.000,00 por padrão), proporcional aos meses de atividade no ano de abertura, com modo de simulação. | US-13 |
| **Pílulas educativas SEBRAE** | Dicas contextuais de educação financeira em cada tela (botão "?"), dica educativa na calculadora quando o ajuste de preço evita perda de margem e orientações por segmento do MEI em Custos e Reserva Financeira. | US-14, US-29, US-31 |

Também fazem parte do projeto: suporte a Progressive Web App (PWA, TECH-07) para instalação na tela inicial com App Shell estático seguro, health check via Spring Boot Actuator (`/actuator/health`, INFRA-05), conteinerização com Docker Compose (INFRA-04) e uma suíte de testes de precisão financeira com `BigDecimal` (TECH-01).

> Apesar do nome, a versão atual **não** integra nenhum modelo de IA/LLM: os cálculos e recomendações são regras determinísticas baseadas no método SEBRAE.

### Instalação PWA e Política de Segurança Offline

O Margem.AI é instalável como Progressive Web App (PWA) em dispositivos móveis e desktop:
* **App Shell Instalável:** A casca estática da interface (`index.html`, manifesto, ícones e assets versionados) é gerenciada pelo Service Worker (`NetworkFirst` para HTML e `StaleWhileRevalidate` para assets), garantindo carregamento rápido e acesso à casca da aplicação.
* **Proteção Estrita de Dados Financeiros:** Requisições para a API (`/v1/*`), rotas de monitoramento (`/actuator/*`), requisições autenticadas com `Authorization` e métodos de mutação (`POST`, `PUT`, `DELETE`) **nunca** são armazenadas em Cache Storage (`NetworkOnly`), garantindo que dados confidenciais de vendas, custos ou saldo do MEI não fiquem persistidos desprotegidos em disco.

---

## Limites da versão atual

O Fluxo de Caixa apresenta receitas pela data da venda e despesas pelos custos registrados. O custo de cada venda é gravado no registro (custos variáveis vinculados ao produto ou, na falta deles, o custo base; em vendas avulsas, o custo informado) e os custos fixos de meses passados ficam preservados por competência. Vendas anteriores a essa mudança têm custo estimado. O saldo exibido é uma estimativa dos registros do sistema, não uma confirmação de dinheiro recebido, lucro contábil ou saldo bancário.

Contas a receber, contas a pagar, dívidas e reserva são controles separados: não alimentam o Fluxo de Caixa nem as Contas Empresariais automaticamente. Não há projeção de caixa com alerta de falta de capital de giro (US-22), controle de estoque (US-26) nem planejamento de compras e investimentos (US-27). A agenda de obrigações acompanha prazos e status; o DAS é emitido e a DASN-SIMEI é entregue nos portais oficiais. O alerta de teto MEI acompanha faturamento; não comprova regularidade fiscal.

Os cálculos dependem de custos e parâmetros completos e corretos. Não há descoberta automática de todos os custos, assistente conversacional ou integração com IA/LLM. A aplicação é acessível pelo navegador; instalação como PWA e funcionamento offline não foram validados nesta revisão. A redução de 50% no tempo de fechamento é uma meta do projeto, ainda sem resultado medido apresentado.

- [Cards propostos para requisitos (com o status atual de cada um)](docs/cards-requisitos.md).
- [Problemas financeiros de MEIs e cobertura atual](docs/mei-problemas-financeiros-margemai.md).
- [Revisão da documentação originalmente presente na main](docs/margemai-docs-main-desatualizadas.md).
- [Relatório acadêmico e atualização do estado de implementação](backend/margem.md).

---

## Stack Tecnológica

* **Backend:** Java 21, Spring Boot 3.4.2 (Web, Validation, Data JPA, Security, Actuator), JJWT 0.12.6, Lombok, Maven Wrapper.
* **Banco de dados:** PostgreSQL (16 no `docker-compose.yml` da raiz; 13 no `backend/docker-compose.yml` de desenvolvimento) — H2 em memória apenas nos testes.
* **Frontend:** React 19, Vite, Tailwind CSS v4, PWA (App Shell e Service Worker), lucide-react, Axios, Vitest, ESLint.
* **Infra:** Docker multi-stage (JRE 21 Alpine e Nginx Alpine com proxy reverso para `/v1` e `/actuator`).
* **CI/CD:** GitHub Actions — testes do backend (H2 e PostgreSQL), lint, testes e build do frontend em todo PR; prévia de integração dos PRs abertos e Release de produção a cada merge na `main` (ver [DEPLOY.md](DEPLOY.md)).

---

## Como executar

### Pré-requisitos

* Docker com Docker Compose (opção 1), ou
* JDK 21, Node.js 22.13+ (linha 22) ou 24+ e Docker apenas para o banco (opção 2).

### Opção 1 — tudo com Docker Compose

Na raiz do repositório:

```bash
docker compose up -d --build
```

| Serviço | Endereço |
|---|---|
| Frontend (Nginx) | http://localhost:3000 |
| API | http://localhost:8080/v1 |
| Health check | http://localhost:8080/actuator/health |
| PostgreSQL 16 | `localhost:5432` (banco/usuário `margemai`) |

A senha do banco pode ser definida pela variável `POSTGRES_PASSWORD` (há um valor padrão de desenvolvimento). Para parar: `docker compose down` (acrescente `-v` para apagar os dados).

### Opção 2 — desenvolvimento local

1. **Banco** (PostgreSQL na porta `5435`, já esperada pelo perfil padrão do backend):

   ```bash
   cd backend
   docker compose up -d
   ```

2. **Backend** (http://localhost:8080):

   ```bash
   cd backend
   ./mvnw spring-boot:run
   ```

   Variáveis úteis: `SERVER_PORT`, `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `JWT_SECRET` (obrigatório trocar fora do ambiente de desenvolvimento) e `CORS_ALLOWED_ORIGINS`.
   O perfil `local` (`SPRING_PROFILES_ACTIVE=local`) aponta para `localhost:5432`, ou seja, para o banco do `docker-compose.yml` da raiz (`docker compose up -d db`).

3. **Frontend** (http://localhost:3000):

   ```bash
   cd frontend
   npm ci
   npm run dev
   ```

   A URL da API pode ser alterada com `VITE_API_URL` (padrão: `http://localhost:8080/v1`).

### Testes e verificações locais

```bash
scripts/setup.sh   # uma vez por clone: ativa os hooks do git e instala as dependências do frontend
scripts/check.sh   # ou: scripts/check.sh backend | scripts/check.sh frontend
```

---

`scripts/check.sh` roda a mesma validação do CI (testes do backend, lint, Vitest e build do frontend) e imprime as contagens.

## API

O contrato completo está em [`backend/src/main/resources/openapi.yaml`](backend/src/main/resources/openapi.yaml) (OpenAPI 3). Ele pode ser visualizado colando o arquivo no [Swagger Editor](https://editor.swagger.io/).

Recursos principais (todos sob `/v1`; exceto `auth`, `segments` e `/actuator/health`, exigem `Authorization: Bearer <token>`):

`/auth` · `/me` · `/profile` · `/segments` · `/products` · `/categories` · `/costs/fixed` · `/costs/variable` · `/pricing` · `/sales` · `/accounts` · `/receivables` · `/payables` · `/reserves` · `/debts` · `/obligations` · `/dashboard/monthly-flow` · `/alerts/mei-cap` · `/settings/financial/payment-methods` · `/settings/operational`

---

## Estrutura do projeto

```
.
├── backend/                      # API REST Spring Boot
│   ├── src/main/java/com/example/margemAI/
│   │   ├── config/               # Carga inicial de dados (segmentos)
│   │   ├── controller/           # Endpoints REST
│   │   ├── dto/{request,response}/
│   │   ├── event/                # Eventos de domínio (recalcular custos/preços)
│   │   ├── exception/            # Exceções e tratador global
│   │   ├── model/                # Entidades JPA e enums
│   │   ├── repository/           # Spring Data JPA
│   │   ├── security/             # JWT, filtro e configuração do Spring Security
│   │   └── service/              # Regras de negócio e cálculos financeiros
│   ├── src/main/resources/       # application*.properties e openapi.yaml
│   ├── src/test/                 # Testes de controller (MockMvc) e de serviço (Mockito)
│   ├── docker-compose.yml        # PostgreSQL para desenvolvimento
│   └── margem.md                 # Relatório científico do projeto (conversão do PDF)
├── frontend/                     # SPA React + Vite
│   ├── src/{components,hooks,services,utils,constants,data,security}/
│   └── nginx.conf                # Servidor e proxy reverso usados na imagem Docker
├── docs/                         # Requisitos (cards-requisitos.md), cobertura MEI e revisão documental
├── .github/workflows/            # CI, prévia de integração e release de produção
├── scripts/                      # check.sh, setup.sh e card (fluxo de cards, branches e commits)
├── shared/fixtures/              # Casos de teste compartilhados entre backend e frontend
├── docker-compose.yml            # Stack completa: db + backend + frontend
├── AGENTS.md                     # Fluxo de trabalho e padrões de código/UI
└── DEPLOY.md
```

---

## Fluxo de trabalho

A branch principal é a `main`: cada card do quadro gera uma branch (`feature/us-xx-...`, `fix/...`, `test/...`) e um Pull Request para a `main` (cada merge gera uma release de produção), com commits no padrão Conventional Commits em português. Use `scripts/card` para criar cards, branches e PRs no padrão; detalhes em [AGENTS.md](AGENTS.md).

---

## Contexto acadêmico

Projeto desenvolvido nas disciplinas **Projeto Integrador 1 (PI1)** e **Projeto Integrador 2 (PI2)** do curso de **Análise e Desenvolvimento de Sistemas** do **Instituto Federal de Educação, Ciência e Tecnologia de São Paulo (IFSP) — Campus Salto**, 2026.

### Equipe

* Mario Henrique Martins Alves Pedrao
* Adriano Camocardi Junior
* Erick Henrique Toaliari Fortunato

### Orientadores

* Prof. Me. Francisco Diego Garrido da Silva
* Prof. Dr. Paulo Sérgio Prampero
