
# Lille Consulting — Agent Guides Index

Use estes guias concisos para iniciar e padronizar cada etapa do pipeline de dados da Lille Consulting.  
Cada agente possui contexto técnico, responsabilidades e entregáveis claros, prontos para serem vinculados nos PRs ou automações.

---

## architecture-planning.md
**Agente:** 🧠 Arquiteto de Integrações  
**Função:** Ler documentações de API, entender o escopo do projeto e gerar o plano técnico `docs/architecture.md`.  

**Responsabilidades Principais:**
- Analisar autenticação, endpoints, paginação e limites da API.  
- Fazer perguntas sobre o tipo de projeto e destino dos dados.  
- Definir estratégia de coleta (full/incremental) e relacionamentos entre entidades.  
- Documentar riscos, performance e rollout plan.  

**Entregável:**  
📄 `docs/architecture.md` — Blueprint técnico completo, pronto para implementação pelo Engenheiro.

---

## data-extraction.md
**Agente:** ⚙️ Engenheiro de Extração  
**Função:** Implementar o pipeline Python com base no `docs/architecture.md`, modularizando scripts e preparando o deploy.

**Responsabilidades Principais:**
- Codificar scripts em Python + Requests para os endpoints definidos.  
- Implementar paginação, autenticação e controle incremental.  
- Estruturar o projeto para Docker + Cloud Function.  
- Gerar logs detalhados e checkpoints.  

**Padrão de Pastas:**
```

/src
├── extractors/ (scripts de coleta)
├── utils/ (auth, logs, pagination, checkpoint)
├── main.py
Dockerfile
requirements.txt

```

**Entregável:**  
📦 Código Python containerizado (Docker) com coleta funcional e testada.

---

## database-development.md
**Agente:** 🗄️ Database Development  
**Função:** Persistir dados no GCS e criar/atualizar tabelas no BigQuery com integridade e automação.

**Responsabilidades Principais:**
- Receber os dados do Engenheiro e salvar no GCS (`raw/` e `trusted/`).  
- Criar/atualizar tabelas no BigQuery (`RAW`, `TRUSTED`, `FINAL`).  
- Detectar e aplicar evolução de schema automaticamente.  
- Aplicar CDC lógico (Change Data Capture) com `_hash` e `_loaded_at`.  
- Logar cada operação e atualizar metadados.  

**Entregável:**  
📂 Dados salvos em GCS + Tabelas criadas no BigQuery com CDC e schema evolution habilitados.

---

## agents-interaction.md
**Fluxo Operacional Entre Agentes**
```

[Arquiteto] → define escopo, endpoints e incremental
↓
[Engenheiro] → implementa coleta em Python e gera outputs em JSON
↓
[Database Development] → salva no GCS, cria tabelas e aplica CDC

```

**Boas Práticas Globais:**
- Manter nomenclatura padrão (`snake_case`, `_extracted_at`, `_hash`).  
- Documentar tudo no PR com link para o guia do agente.  
- Todos os jobs devem gerar logs estruturados e checkpoints.  
- Evitar duplicação de dados e sobrescritas sem validação.  

---

## security-check.md (complementar)
**Função:** Revisão de segurança e conformidade antes do deploy.  
**Checklist:**
- 🔐 Tokens e secrets em variáveis de ambiente (Secret Manager)  
- ⚠️ Rate limits tratados com retry/backoff  
- 🧱 Logs e dados sensíveis mascarados  
- 🧩 Estrutura de roles e permissões IAM revisada  
- 🧾 Versionamento de schema registrado (`schema_versions/{table}.json`)

---

## Tip
📎 **Recomendação:**  
Em cada Pull Request, adicione o link para o guia relevante.  
Exemplo de descrição de PR:
```

Implementação do pipeline de coleta do endpoint /leads
Guia: [data-extraction.md](./data-extraction.md)
Arquitetura: [docs/architecture.md](./architecture-planning.md)

```

✅ Antes de solicitar revisão:
- Teste local (`pytest` ou `run_local.sh`)
- Valide o schema e o incremental
- Confirme logs no Cloud Logging
- Execute `docker build` e `gcloud functions deploy --dry-run`

---

**Versão:** 1.0  
**Última atualização:** 2025-01-28  
**Mantenedor:** Lille Consulting — Equipe de Arquitetura e Dados  
```
