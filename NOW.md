# NOW — NexGrana

**Atualizado:** 2026-11-30 (America/Sao_Paulo)  
**Versão em revisão:** 0.24.0  
**Estado:** BLOQUEADO para homologação final e distribuição.

## Revisão atual

- Fonte avaliada: commit b3f95e376444e8c6417b521fcd8b6a681101cb9c, branch codex/nexgrana-rc8-source-ci-2026-10-12, PR #1 aberta e não merged.
- CI run #11: jobs observados em sucesso para testes/SQL e builds Windows/Android.
- Continuidade mensal: 5 testes existentes e 5 verificações sintéticas passaram; não foi identificado defeito que justificasse alterar o cálculo.
- Artefatos do run #11: download pelos IDs de Android e Windows retorna 404. Os hashes impressos nos logs não puderam ser conferidos contra os arquivos.
- Não executado: instalação em aparelhos reais, smoke test Android/Windows, migrações/RLS em Supabase hospedado, chamada ao provedor de IA, revisão manual de acessibilidade.

## Bloqueios para resolver

1. Corrigir a divergência entre a política de privacidade e o caminho de IA externa; esclarecer persistência e revogação de consentimento.
2. Definir hospedagem do gateway: o repositório contém FastAPI e exige SUPABASE_URL, OPENAI_API_KEY, NEX_LOG_SALT e SUPABASE_ANON_KEY no servidor. Não há Edge Function neste snapshot.
3. Validar migrações e isolamento RLS com duas contas sintéticas em staging autorizado.
4. Obter novos binários ligados ao SHA revisado e concluir QA em Windows e Android.
5. Atualizar o manifesto e os registros de build com evidência verificável; comparar a base da PR com main.
6. Após os gates de QA, revisar requisito de preferência visual por perfil e completar a inspeção de acessibilidade.

## Handoff

O relatório detalhado está em [docs/NEXGRANA_AUDIT_2026-11-30.md](docs/NEXGRANA_AUDIT_2026-11-30.md). O procedimento reutilizável está em [.agents/skills/nexgrana-review/SKILL.md](.agents/skills/nexgrana-review/SKILL.md).

Este arquivo foi criado porque NOW.md não existia na branch avaliada. Os documentos históricos existentes foram preservados. Os três arquivos foram registrados em uma branch de auditoria baseada no SHA auditado, sem atualizar a PR #1 e sem solicitar uma nova execução de build.


## Temas acessíveis — etapa de especificação

- **ESPECIFICAÇÃO: PASS (DRAFT).** Matriz de presets, opções de aparência, regras de semântica/contraste e proposta de persistência por perfil registradas em [docs/NEXGRANA_TEMAS_ACESSIVEIS_SPEC.md](docs/NEXGRANA_TEMAS_ACESSIVEIS_SPEC.md).
- **IMPLEMENTAÇÃO: BLOCKED.** Não alterar UI antes de concluir QA tela a tela Android/Windows e validar tokens, acessibilidade e isolamento entre perfis.
- **EVIDÊNCIA VISUAL: NOT RUN.** Não houve mock interativo, inspeção de cada tela ou validação em dispositivo.


## Importação assistida de extratos — avanço parcial

- A tarefa constava como concluída no backlog anexado, mas a fonte não apresentou evidência que cobrisse o aceite inteiro.
- **PARTIAL:** [documento de descoberta](docs/NEXGRANA_IMPORTACAO_EXTRATOS_DISCOVERY.md) cobre formatos recomendados, fluxo sem escrita automática, modelo conceitual, acesso por perfil, privacidade, retenção e plano de testes.
- **PROTÓTIPO:** [HTML responsivo estático](docs/prototypes/importacao_extratos_demo.html), com dados sintéticos; não lê arquivos, não executa parser e não grava dados.
- **BLOCKED:** validar formato e parser com fixtures sintéticas e compatibilidade Android/Windows; revisão UX/Segurança e parecer jurídico/privacidade ainda necessários.
- **NOT RUN:** testes de aplicação, RLS, fixtures de banco, QA Android/Windows e qualquer migração.
