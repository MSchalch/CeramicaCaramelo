# Caramelo Cerâmicas — E-commerce de Cerâmica Artesanal

Plataforma web B2C completa para venda de peças utilitárias e decorativas de cerâmica artesanal, desenvolvida para a disciplina de **Laboratório de Engenharia de Software (LES — FATEC)**.

O sistema contempla catálogo com ficha técnica, carrinho com bloqueio temporário, checkout com múltiplos cartões e cupons, gestão completa de estoque/pedidos/trocas pelo administrador, **Dashboard de Análise de Vendas por Categoria (Recharts + Exportação CSV)**, **Chatbot de Recomendação com IA Generativa (OpenAI GPT-4o-mini + Motor Supervisionado de Pesos + Fine-Tuning JSONL)** e **41 testes E2E automatizados com Cypress**.

---

## 1. Versões das Ferramentas e Requisitos de Ambiente

Certifique-se de ter instalado no ambiente:

| Camada / Ferramenta | Versão Utilizada / Mínima |
| :--- | :--- |
| **Java (JDK)** | JDK 21+ *(compatível com JDK 21 e 24)* |
| **Spring Boot** | `4.1.1` *(com Maven Wrapper `mvnw` / `mvnw.cmd`)* |
| **Node.js & npm** | Node.js `20+` *(testado em `v24.14.0`)* |
| **React + TypeScript** | React `19.2.8`, TypeScript `6.0.2`, Vite `8.2.0` |
| **UI & Gráficos** | Bootstrap `5.3.8`, Recharts `3.10.1`, Axios `1.19.0` |
| **Banco de Dados** | PostgreSQL `16+` *(testado em `17.5`)* + Flyway *(migrations `V1` a `V15`)* |
| **Testes E2E** | Cypress `16.1.0` |
| **Docker (opcional)** | Docker & Docker Compose *(para subir o PostgreSQL rapidamente)* |

---

## 2. Estrutura do Projeto

```text
CeramicaCaramelo/
├── back-end/                         # API REST Spring Boot (Porta 8080)
│   ├── docker-compose.yml            # Contêiner PostgreSQL pronto para uso
│   └── src/main/
│       ├── java/.../backend/
│       │   ├── config/               # Segurança (Spring Security) e CORS
│       │   ├── controllers/          # Endpoints REST (CtrlCliente, CtrlPeca, CtrlPedido, CtrlCupom, CtrlDashboard, CtrlChatIA, CtrlAutenticacao)
│       │   ├── dao/                  # Persistência JPA/EntityManager (IDAO e implementações)
│       │   ├── domain/               # Entidades JPA (Cliente, Peca, Pedido, ItemPedido, PagamentoPedido, Cupom, Usuario, ChatFeedback, IaPesoModelo, IaCicloTreinamento)
│       │   ├── dto/                  # DTOs de requisição/resposta e paginação
│       │   ├── facade/               # Padrão Facade (IFachada / Fachada)
│       │   ├── services/             # ServiceChatIA (GPT-4o-mini + Motor Supervisionado + JSONL)
│       │   └── strategy/             # Padrão Strategy (validações, pagamentos, estoque, trocas, SHA-256)
│       └── resources/
│           ├── application.yml       # Configurações do Spring, PostgreSQL, Flyway e OpenAI
│           └── db/migration/         # Scripts SQL Flyway (V1 a V15 — criação de tabelas + carga completa)
├── front-end/                        # SPA React + Vite (Porta 5173)
│   ├── cypress/e2e/                  # 7 suítes de testes automatizados (41 cenários)
│   └── src/
│       ├── components/               # Navbar, ProductCard, ChatbotCard, modais
│       ├── contexts/                 # AuthContext
│       ├── pages/                    # Home, Cart, Checkout, Profile, Orders, Dashboard, Admin*
│       ├── services/                 # Comunicação Axios com a API REST e ViaCEP
│       └── types/                    # Tipagens TypeScript
├── .env.example                      # Exemplo de variáveis de ambiente (sem chaves reais)
├── DVP.md                            # Documento de Visão de Projeto atualizado
├── Especificacao_Caso_de_Uso.md      # Casos de Uso (template UC_FATEC)
├── Entrega_Plano_de_Testes_Word.md   # Casos de Teste com rastreabilidade de requisitos
└── estimativa_prazos_final.csv       # Estimativa do projeto
```

---

## 3. Passo a Passo para Subir o Ambiente de Desenvolvimento

### Passo 1 — Clonar o repositório
Se estiver clonando o repositório raiz com submódulos:
```bash
git clone --recurse-submodules https://github.com/MSchalch/CeramicaCaramelo.git
cd CeramicaCaramelo
```
*(Caso já tenha clonado sem `--recurse-submodules`, rode `git submodule update --init --recursive`.)*

### Passo 2 — Criar e subir o Banco de Dados PostgreSQL
Você pode usar **Docker Compose** (recomendado) ou uma instalação local do PostgreSQL:

**Opção A — Via Docker Compose (na pasta `back-end`):**
```bash
cd back-end
docker compose up -d
```

**Opção B — PostgreSQL instalado localmente:**
Crie um banco chamado `ceramica_caramelo` com usuário `postgres` e senha `postgres` (ou ajuste as variáveis de ambiente `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` conforme `.env.example`):
```sql
CREATE DATABASE ceramica_caramelo;
```

> **Carga automática do banco (Flyway):** Você **não precisa executar scripts SQL manualmente**. Ao iniciar o back-end Spring Boot, o Flyway executa automaticamente todas as migrations `V1` a `V15` localizadas em `back-end/src/main/resources/db/migration/`, criando todas as tabelas e populando:
> - **20 peças de cerâmica artesanal** nas 5 categorias (`Bowls`, `Pratos`, `Travessas`, `Vasos`, `Xícaras`);
> - **6 clientes** com históricos distintos + **1 conta Administrador**;
> - **Cupons promocionais e de troca** (`BEMVINDO10`, `CARAMELO20`, `ATELIE15`, `CERAMICA30`, `TROCA-ENTREGA-50`, `TROCA-100`, etc.);
> - **Pedidos históricos distribuídos entre `10/11/2025` e `15/03/2026`** (período exigido na demonstração do gráfico) e entre `05/2026` e `10/2026`;
> - **Feedbacks iniciais e pesos de IA** (`chat_feedbacks`, `ia_pesos_modelo`, `ia_ciclos_treinamento`).

### Passo 3 — Configurar Variáveis de Ambiente e Chave da API de IA (Opcional)
Consulte o arquivo [`.env.example`](.env.example). **Nunca coloque chaves reais dentro do código ou do `application.yml`.**

Para ativar o **1º parágrafo conversacional em tempo real via OpenAI GPT-4o-mini**, exporte a chave no terminal antes de subir o back-end:

- **Linux / macOS:**
  ```bash
  export OPENAI_API_KEY="sk-sua-chave-aqui"
  ```
- **Windows (PowerShell):**
  ```powershell
  $env:OPENAI_API_KEY="sk-sua-chave-aqui"
  ```

*(Caso `OPENAI_API_KEY` não seja informada, a aplicação continua funcionando normalmente utilizando o Motor Supervisionado Local como fallback determinístico.)*

### Passo 4 — Subir o Back-End (Porta `8080`)
Em um terminal na pasta `back-end`:

- **Linux / macOS:**
  ```bash
  cd back-end
  chmod +x mvnw
  ./mvnw spring-boot:run
  ```
- **Windows (PowerShell):**
  ```powershell
  cd back-end
  .\mvnw.cmd spring-boot:run
  ```

Aguarde aparecer `Started BackendApplication` no console. A API estará disponível em `http://localhost:8080/api`.

### Passo 5 — Instalar Dependências e Subir o Front-End (Porta `5173`)
Em um **segundo terminal**, na pasta `front-end`:
```bash
cd front-end
npm install
npm run dev
```

Acesse a aplicação no navegador em: **http://localhost:5173**

---

## 4. Contas e Cupons Prontos para Teste

| Perfil | Login | Senha | Destaque para Demonstração |
| :--- | :--- | :---: | :--- |
| **Administrador** | `Admin` | `Admin` | Painel de Produtos, Pedidos/Trocas e Dashboard de Vendas (`/dashboard`) |
| **Marina Lima Silva** | `marina.silva@email.com` | `123456` | Histórico focado em **Bowls** e **Xícaras** (Chatbot sugere *Bowls*) |
| **Lucas Mendes Oliveira** | `lucas.mendes@email.com` | `123456` | Histórico focado em **Vasos** e **Pratos** (Chatbot sugere *Vasos*) |
| **Rafael Almeida Souza** | `rafael.souza@email.com` | `123456` | Histórico em **Travessas** e **Pratos** (Chatbot sugere *Pratos*; possui 2 cartões salvos) |
| **Beatriz Costa Rocha** | `beatriz.rocha@email.com` | `123456` | Mesa Posta, pedidos `ENTREGUE` e `TROCADO`, cupom `TROCA-BEATRIZ-88` |
| **Gabriela Duarte** | `gabriela.duarte@email.com` | `123456` | Café & Chá, 3 pedidos `ENTREGUE`, cupom `TROCA-GABRIELA-35` |
| **Helena Martins Pereira** | `helena.pereira@email.com` | `123456` | Decoração Botânica, pedidos em `EM TROCA` e `TROCA AUTORIZADA` |

- **Cupons de Troca livres (funcionam para cliente recém-cadastrado):** `TROCA-ENTREGA-50` (R\$ 50,00), `TROCA-100` (R\$ 100,00).
- **Cupons Promocionais:** `BEMVINDO10` (R\$ 10,00), `ATELIE15` (R\$ 15,00), `CARAMELO20` (R\$ 20,00), `CERAMICA30` (R\$ 30,00).

---

## 5. Execução dos Testes Automatizados (Cypress)

Com o **back-end (`:8080`)** e o **front-end (`:5173`)** rodando, abra um terceiro terminal na pasta `front-end`:

- **Modo visual (navegador visível — ideal para gravação/apresentação):**
  ```bash
  cd front-end
  npx cypress open
  ```
- **Modo completo no terminal (executa todas as 7 suítes / 41 cenários):**
  ```bash
  cd front-end
  npx cypress run
  ```

---

## 6. Build e Publicação (Deploy em Produção)

### 6.1. Empacotamento e Execução do Back-End (`.jar`)
```bash
cd back-end
./mvnw clean package -DskipTests
```
O artefato executável será gerado em `back-end/target/backend-0.0.1-SNAPSHOT.jar`. Para publicar em servidor Linux/Cloud com variáveis de ambiente configuradas:
```bash
export DB_HOST=seu-host-postgres
export DB_PORT=5432
export DB_USER=seu-usuario
export DB_PASSWORD=sua-senha
export OPENAI_API_KEY="sk-sua-chave-producao"

java -jar target/backend-0.0.1-SNAPSHOT.jar
```

### 6.2. Build Estático do Front-End (`dist/`)
```bash
cd front-end
npm install
npm run build
```
Os arquivos estáticos otimizados serão gerados na pasta `front-end/dist/`, prontos para publicação em **Nginx**, **Vercel**, **Netlify** ou qualquer servidor web estático (ou pré-visualização local com `npm run preview`).
