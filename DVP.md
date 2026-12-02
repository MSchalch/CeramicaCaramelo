# Documento de Visão do Projeto (DVP) — Caramelo Cerâmicas (v2.0 — Entrega Final)

## 1. Introdução
O projeto consiste na plataforma de comércio eletrônico B2C (**Caramelo Cerâmicas**) focada na venda de peças utilitárias e decorativas de cerâmica artesanal. O objetivo é criar um ambiente digital completo que valorize o trabalho manual, oferecendo experiência fluida de compra, gestão administrativa integrada, análise gerencial de vendas e recomendação personalizada via Inteligência Artificial Generativa.

## 2. Estado Atual e Tecnologias Utilizadas
A aplicação encontra-se **100% implementada e validada** com front-end, back-end, banco de dados versionado por migrations e **41 testes automatizados E2E (Cypress)**.

| Camada | Planejado no Início | Utilizado de Fato | Observação / Motivo |
| :--- | :--- | :--- | :--- |
| **Front-end** | React + Bootstrap 5 + Axios | React `19.2.8` + TypeScript `6.0` + Vite `8.2` + Bootstrap `5.3.8` + Axios `1.19` | Mantido e aprimorado com TypeScript e Vite para build rápido |
| **Back-end** | Java 21 + Spring Boot 3.x | Java `21` + Spring Boot `4.1.1` + JPA/Hibernate + Spring Security + Flyway + Lombok | Atualizado para Spring Boot 4.1.1 mantendo Java 21 |
| **Banco de Dados** | PostgreSQL + Docker | PostgreSQL `17.5` + Docker Compose + Flyway (`V1` a `V15`) | Migrations garantem reprodutibilidade e carga automática |
| **Gráfico de Análise** | Biblioteca de gráficos React | Recharts `3.10.1` + exportação CSV nativa (UTF-8 BOM) | Leve, responsivo, suporta linhas suavizadas (`monotone`) e tooltips customizados |
| **IA de Recomendação** | Google AI Studio API (Gemini) | **OpenAI GPT-4o-mini** + Motor Supervisionado de Pesos (`ia_pesos_modelo`) + Dataset Fine-Tuning `.jsonl` | Migrado para GPT-4o-mini pelo suporte padronizado ao formato `.jsonl` de Fine-Tuning, baixa latência e integração REST direta via `HttpClient` nativo Java |
| **Testes** | Cypress | Cypress `16.1.0` (7 suítes / 41 cenários E2E) | Cobertura ponta a ponta de clientes, peças, compras, trocas, dashboard e chatbot |
| **Integrações Externas** | ViaCEP API | ViaCEP API (front-end) + OpenAI Chat Completions API (back-end) | Preenchimento automático de endereço por CEP e conversação natural no chat |

## 3. Arquitetura e Visão de Implementação
A solução adota arquitetura **Cliente-Servidor REST** separada em dois módulos (`front-end/` e `back-end/`), aplicando no back-end os padrões **MVC**, **Facade** (`IFachada` / `Fachada`), **Strategy** (`IStrategy` e validadores de negócio) e **DAO** (`IDAO` e implementações com `EntityManager`):

- **Estrutura real do Back-End (`back-end/src/main/java/br/com/ceramicacaramelo/backend/`):**
  - `controllers/` — `CtrlAutenticacao`, `CtrlCliente`, `CtrlPeca`, `CtrlPedido`, `CtrlCupom`, `CtrlDashboard`, `CtrlChatIA`
  - `facade/` — `IFachada`, `Fachada` (orquestração de regras de negócio, persistência e log de transação)
  - `strategy/` — regras de cadastro de cliente, criptografia `SHA-256`, validação/precificação/SKU de peças, validação de estoque, processamento de pagamentos (múltiplos cartões e cupons), baixa de estoque e ciclo de trocas
  - `dao/` — `ClienteDAO`, `PecaDAO`, `PedidoDAO`, `CupomDAO`, `LogTransacaoDAO`, `UsuarioDAO`
  - `domain/` — entidades JPA (`Cliente`, `Endereco`, `CartaoCredito`, `Peca`, `Pedido`, `ItemPedido`, `PagamentoPedido`, `Cupom`, `Usuario`, `LogTransacao`, `ChatFeedback`, `IaPesoModelo`, `IaCicloTreinamento`)
  - `services/` — `ServiceChatIA` (arquitetura híbrida em 2 estágios: Motor Supervisionado + abertura conversacional GPT-4o-mini + classificação dinâmica de porte + geração de `.jsonl`)
  - `dto/` e `config/` — DTOs de transferência, `SecurityConfig` e `WebConfig` (CORS)

## 4. Visão de Dados (PostgreSQL + Flyway `V1`–`V15`)
O banco relacional é criado e populado automaticamente via Flyway (`back-end/src/main/resources/db/migration/`), contemplando as tabelas:
- **Núcleo E-commerce:** `clientes`, `enderecos`, `cartoes_credito`, `usuarios`, `pecas`, `peca_categorias`, `cupons`, `pedidos`, `pedido_itens`, `pedido_pagamentos`, `logs_transacao`.
- **Inteligência Artificial e Aprendizado Contínuo:** `chat_feedbacks`, `ia_pesos_modelo` e `ia_ciclos_treinamento`.

## 5. Principais Funcionalidades Entregues
1. **Gestão de Clientes:** cadastro com validações de CPF/senha forte (`SHA-256`), múltiplos endereços (ViaCEP) e cartões, busca com filtros, inativação/reativação e consulta de transações.
2. **Gestão de Peças e Estoque:** cadastro completo com geração automática de SKU, cálculo de preço por grupo de precificação, validação de margem (autorização gerencial), entrada em estoque, ativação/inativação com justificativa e baixa/reentrada automática.
3. **Fluxo de Venda e Trocas:** carrinho com bloqueio temporário de estoque e expiração simulável, cálculo de frete, checkout com múltiplos cartões (mínimo R\$ 10,00 por cartão, com exceção residual via cupom), cupons promocionais e de troca (incluindo geração automática de cupom de troco), gestão de status (`EM PROCESSAMENTO` → `APROVADA`/`REPROVADA` → `EM TRANSPORTE` → `ENTREGUE` → `EM TROCA` → `TROCA AUTORIZADA`/`TROCA RECUSADA` → `TROCADO`) com troca parcial por item e reentrada opcional no estoque.
4. **Análise de Vendas (Dashboard):** gráfico de linhas por categoria (`Recharts`) filtrado por período e categorias (somente pedidos `ENTREGUE`), 5 cards de totais por categoria + 1 card de total geral do período, medição de tempo de resposta (`RNF0011 <= 1s`) e exportação em CSV (UTF-8 BOM).
5. **Chatbot de Recomendação IA (Caramelo Bot):** arquitetura híbrida em 2 estágios (Motor Supervisionado de pesos no PostgreSQL + abertura conversacional em linguagem natural via `GPT-4o-mini`), obtenção híbrida de preferências (explícita via botão *Preferências* + implícita via histórico de compras e feedbacks `👍 Útil` / `👎 Não útil`), classificação dinâmica de porte (`Pequena`/`Média`/`Grande`), modal de ficha técnica direto no chat, guardrails contra pedidos absurdos/fora de contexto e geração de dataset `.jsonl`.

## 6. Status das Fases do Projeto
Todas as fases planejadas (Levantamento, Protótipo, DVP, Modelagem/Migrations, CRUDs, Fluxo E-commerce/Trocas, Dashboard de Análise, Chatbot IA, 41 Testes E2E Cypress, Documentação e Build/Deploy) estão **concluídas**.
