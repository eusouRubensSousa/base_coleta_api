**Arquiteto → Engenheiro de Extração → Database Development → QA → Security.**

O objetivo é que este arquivo seja o **hub central dos agentes** — o ponto de partida para qualquer pessoa (ou automação) que entre no repositório.

---

````markdown
# 🧭 Lille Consulting — Agents Guide (v1.0)

Este arquivo serve como **hub de navegação** para todos os agentes que operam neste repositório.  
Ele evita duplicações e direciona para os guias oficiais de cada agente, garantindo consistência entre arquitetura, extração, persistência e governança de dados.

---

## 🚀 Start Here

- **📘 `docs/README.md`** → Índice central da documentação técnica (arquitetura, pipelines, BI, autenticação, banco de dados e AI).  
- **🤖 `agents/README.md`** → Índice detalhado dos guias dos agentes (checklists, playbooks e entregáveis de PR).  

Use este documento para **encontrar rapidamente o agente certo para cada tipo de tarefa.**

---

## 🎯 Purpose & Scope

Este guia cobre:
- Todos os agentes envolvidos em projetos de dados e integração.
- Suas responsabilidades e entregáveis.
- Como interagem entre si no pipeline Lille Consulting.

📍 **Escopo:** se aplica a todos os projetos sob a arquitetura de dados Lille (Power BI, BigQuery, GCS e integrações API).

---

## 🧩 Core Agents Overview

### 1. 🧠 Arquiteto de Integrações
**Guia:** [`agents/architecture-planning.md`](./architecture-planning.md)

**Função:**  
Ler e interpretar documentações de API, entender o contexto do projeto e criar o blueprint técnico `docs/architecture.md`.

**Responsabilidades:**
- Identificar endpoints, autenticação e paginação.  
- Definir incremental, relacionamentos e riscos técnicos.  
- Produzir o `docs/architecture.md` padronizado (versão 2.0).  
- Validar se o Engenheiro de Extração entregou conforme o plano.

**Entregável:**  
📄 `docs/architecture.md` — Plano técnico completo.

---

### 2. ⚙️ Engenheiro de Extração
**Guia:** [`agents/data-extraction.md`](./data-extraction.md)

**Função:**  
Implementar o pipeline de coleta em Python, conforme o plano do Arquiteto.

**Responsabilidades:**
- Implementar endpoints definidos em `docs/architecture.md`.  
- Tratar paginação, autenticação e retries.  
- Modularizar o código (`extractors/`, `utils/`, `main.py`).  
- Gerar logs e checkpoints.  
- Criar imagem Docker pronta para deploy no Cloud Function.  

**Entregável:**  
📦 Pipeline Python funcional + Dockerfile + deploy validado.

---

### 3. 🗄️ Database Development
**Guia:** [`agents/database-development.md`](./database-development.md)

**Função:**  
Persistir dados no **Google Cloud Storage** e criar/atualizar tabelas no **BigQuery**, com CDC lógico e evolução automática de schema.

**Responsabilidades:**
- Receber dados JSON/Parquet do Engenheiro.  
- Salvar no GCS (`raw/` e `trusted/`).  
- Criar tabelas no BigQuery (`RAW`, `TRUSTED`, `FINAL`).  
- Aplicar **CDC lógico** com `_hash` e `_loaded_at`.  
- Evoluir schema automaticamente (`ALTER TABLE ADD COLUMN`).  
- Logar toda a operação e atualizar checkpoints.  

**Entregável:**  
📊 Dados versionados e integrados ao ecossistema de BI da Lille.

---

### 4. 🔒 Security Agent
**Guia:** [`agents/security-check.md`](./security-check.md)

**Função:**  
Revisar e validar aspectos de segurança e conformidade antes do deploy.

**Checklist Principal:**
- Tokens/API Keys em Secret Manager.  
- Rate limits tratados (retry/backoff exponencial).  
- Logs mascaram dados sensíveis.  
- IAM Roles e Service Accounts revisadas.  
- Versionamento de schema atualizado (`schema_versions/{tabela}.json`).  

**Entregável:**  
🧾 Validação de segurança e relatório de conformidade antes do deploy.

---

### 5. 🧪 QA Agent
**Guia:** [`agents/qa-agent.md`](./qa-agent.md)

**Função:**  
Garantir qualidade técnica e consistência de dados em todos os estágios do pipeline.

**Responsabilidades:**
- Validar integridade entre API → GCS → BigQuery.  
- Checar se incremental e CDC funcionam conforme esperado.  
- Garantir ausência de duplicações e perda de dados.  
- Testar queries e performance no BigQuery.  
- Executar smoke tests no Cloud Function antes do go-live.

**Entregável:**  
✅ Relatório de QA + aprovação para produção.

---

## 🔗 Agents Interaction Flow

```mermaid
flowchart LR
    A[Arquiteto] --> B[Engenheiro de Extração]
    B --> C[Database Development]
    C --> D[QA Agent]
    D --> E[Security Agent]
````

**Fluxo padrão:**
1️⃣ O Arquiteto cria o plano técnico.
2️⃣ O Engenheiro implementa a extração.
3️⃣ O Database salva e estrutura no BigQuery.
4️⃣ O QA valida a integridade.
5️⃣ O Security revisa e libera o deploy.

---

## 🧱 Project Map (orientação)

| Área                         | Caminho                                                    |
| ---------------------------- | ---------------------------------------------------------- |
| **APIs & Backends**          | `/src/app/api/*`                                           |
| **Extractors**               | `/src/extractors/*`                                        |
| **Utils (auth, logs, etc.)** | `/src/utils/*`                                             |
| **Database Layer**           | `/src/database/*`                                          |
| **Docs & Blueprints**        | `/docs/*`                                                  |
| **Agents & Playbooks**       | `/agents/*`                                                |
| **Logs & Metadata**          | `gs://lille-data/checkpoints/`                             |
| **BigQuery Datasets**        | `lille_data_raw`, `lille_data_silver`, `lille_data_gold` |

---

## 🧾 Common Tasks → Quick Links

| Tarefa                         | Guia                                                     |
| ------------------------------ | -------------------------------------------------------- |
| Planejar integração de API     | [`architecture-planning.md`](./architecture-planning.md) |
| Implementar coleta em Python   | [`data-extraction.md`](./data-extraction.md)             |
| Persistir dados no BigQuery    | [`database-development.md`](./database-development.md)   |
| Revisar segurança e permissões | [`security-check.md`](./security-check.md)               |
| Validar integridade de dados   | [`qa-agent.md`](./qa-agent.md)                           |

---

## 💡 Essentials & Standards

* **Nomenclatura:** snake_case, timestamps em UTC (`_extracted_at`, `_loaded_at`).
* **Logs:** JSON estruturado com `table`, `records`, `status`, `duration`.
* **Checkpoints:** `checkpoints/{table}.json` armazenam incremental e hash.
* **Versionamento:** cada schema alterado deve atualizar `schema_versions/{tabela}.json`.
* **CDC:** obrigatório para tabelas incrementais (`_hash` e `_loaded_at`).
* **Particionamento:** todas as tabelas particionadas por `_extracted_at`.

---

## 🧩 Key References (authoritative)

| Tema                              | Documento                        |
| --------------------------------- | -------------------------------- |
| **Arquitetura**                   | `docs/architecture.md`           |
| **Diretrizes de Desenvolvimento** | `docs/development-guidelines.md` |
| **Autenticação & Segurança**      | `docs/authentication.md`         |
| **Banco de Dados & BigQuery**     | `docs/database.md`               |
| **Governança de Dados**           | `docs/data-governance.md`        |
| **Logs & Monitoramento**          | `docs/logs.md`                   |
| **AI e Insights Automatizados**   | `docs/ai-agents.md`              |

---

## 🧰 Boas Práticas Globais

* Todos os PRs devem referenciar o guia do agente correspondente.
* Nenhum código deve ser mergeado sem **arquitetura aprovada**.
* Sempre rodar testes locais (`pytest`, `docker build`, `gcloud functions deploy --dry-run`).
* Documentar resultados no PR e anexar logs ou screenshots de execução.
* Evitar dependências não documentadas — toda lib deve constar em `requirements.txt`.

---

## 📎 Exemplo de Descrição de PR

```
🚀 Implementação: Coleta de dados do endpoint /leads

Arquitetura: [docs/architecture.md](../docs/architecture.md)
Guia seguido: [agents/data-extraction.md](./data-extraction.md)
Checklist QA: concluído ✅
Deploy: Cloud Function - validado em ambiente de staging
```

---

## 🧭 Governance Note

> “Cada agente é autônomo na execução, mas interdependente na entrega.”
> — *Lille Consulting Data Architecture Team*

---

**Versão:** 1.0
**Última atualização:** 2025-01-28
**Mantenedor:** Lille Consulting — Equipe de Arquitetura e Dados
