# Auditoria técnica do NexGrana — 2026-11-30

## Resultado executivo

**Release 0.24.0: BLOQUEADO para homologação final e distribuição.** O código de continuidade mensal revisado passou nos testes unitários existentes e em cinco verificações determinísticas com dados sintéticos. A execução de CI observada passou nos jobs de teste e compilação, mas os ZIPs/APK expiraram ou não estão disponíveis para download. Não houve teste em aparelho real, validação de RLS em Supabase hospedado, configuração de credenciais, solicitação ao provedor de IA ou validação visual final.

Esta auditoria foi feita contra o head exato **b3f95e376444e8c6417b521fcd8b6a681101cb9c**, da branch da PR #1. Nenhuma alteração de código do aplicativo foi feita.

## Referências verificadas

- [PR #1 — NexGrana 0.24.0](https://github.com/lucasmafra-creator/NexGrana/pull/1), aberta e não merged no momento da revisão.
- [GitHub Actions — run #11](https://github.com/lucasmafra-creator/NexGrana/actions/runs/38653187261), execução concluída com os jobs de validação, SQL, SIM Labs e builds Windows/Android em sucesso.
- [Fonte mensal no SHA auditado](https://github.com/lucasmafra-creator/NexGrana/blob/b3f95e376444e8c6417b521fcd8b6a681101cb9c/NexGrana/src/services/monthly_ledger.py).
- [Fechamento mensal na tela inicial](https://github.com/lucasmafra-creator/NexGrana/blob/b3f95e376444e8c6417b521fcd8b6a681101cb9c/NexGrana/src/screens/home.py).
- [Gateway FastAPI](https://github.com/lucasmafra-creator/NexGrana/blob/b3f95e376444e8c6417b521fcd8b6a681101cb9c/NexGrana/gateway/app.py).
- O workflow testado é [nexgrana-build.yml](https://github.com/lucasmafra-creator/NexGrana/blob/b3f95e376444e8c6417b521fcd8b6a681101cb9c/.github/workflows/nexgrana-build.yml).

A PR aponta como base 7238c6034ed50dbaf51af83f4708dbb2324915f5. O estado de main observado nesta revisão é f4ae9704822173c2c39ab1b361257ccebbbbddd1; antes de uma nova validação de release, compare e sincronize a base com main de forma deliberada.

## Verificações

| Área | Estado | Evidência e limite |
|---|---|---|
| Continuidade mensal | PASS no escopo unitário | Os 5 testes existentes em test_monthly_ledger.py passaram ao executar contra arquivos obtidos no SHA auditado. |
| Casos sintéticos adicionais | PASS | 5 verificações: normalização/virada de ano e data bissexta; saldo de abertura recalculado; mês vazio intermediário; duplicatas e cancelamentos; rejeição de mês inválido. |
| CI e compilação | PASS para o run #11 | Os jobs reportaram sucesso no SHA b3f95e3. Isso não prova instalação nem execução em aparelho. |
| Download e verificação de binários | BLOCKED | A listagem de artefatos do run não retornou artefatos e tentativas de download pelos IDs de Android e Windows responderam 404. |
| Android e Windows em dispositivo | NOT RUN | Não houve instalação e smoke test em aparelho Android ou Windows real nesta sessão. |
| Migrações e RLS hospedados | BLOCKED | Não foi aplicado staging nem realizado teste com duas contas distintas no Supabase hospedado. |
| Gateway e provedor externo | BLOCKED | Não houve configuração de secrets nem chamada ao provedor. O repositório usa gateway FastAPI próprio; não foi encontrada função Supabase Edge no snapshot auditado. |
| Revisão visual e acessibilidade manual | NOT RUN | A inspeção de fonte e layouts não substitui validação com leitor de tela, escala de fonte, teclado, rotação e toque nas plataformas alvo. |
| Alterações de produto | NONE | Nenhum código de app, migração, configuração de secret ou release foi alterado/criado nesta auditoria. |

Os logs do run #11 registraram estes valores, sem binários disponíveis para rehash independente:

- APK Android 0.24.0: SHA-256 7e8807b82af23448c69d655536dc4549725c3b00208ac1bc6e5d8a7db64dcf8b.
- ZIP Windows 0.24.0: SHA-256 4C287BC0F84F0F5B9C191EDCB20D8AD453BB1489EFD72C3C1A5F221C8AC246E5.

A PR ainda exibe hashes de uma execução anterior (#7). O manifesto de release e o BUILD_STATUS no snapshot também não vinculam os hashes do run #11 ao head auditado. Atualizar esses registros exige um binário recuperável e evidência atrelada ao mesmo commit.

## Achados e ações

### A1 — Divulgação de privacidade contradiz o fluxo de IA externa

**Prioridade: bloqueia ativação de IA externa.** O texto POLICY_TEXT afirma que a conversa local não é enviada a provedor externo nesta versão. Ao mesmo tempo, há consentimento de IA externa na interface e um caminho de gateway. O diálogo explica que pergunta e contexto recente são enviados, mas a política longa está desatualizada em relação ao fluxo. Não ative o recurso até alinhar texto, versão da política, comportamento e consentimento com a pessoa responsável pela privacidade.

### A2 — Preferências de consentimento podem parecer salvas sem confirmação do servidor

**Prioridade: alta antes de depender da revogação entre dispositivos.** O fluxo local permite registrar preferências pendentes quando offline e a tela de configurações informa que as preferências foram atualizadas mesmo se a persistência remota falhar. O gateway consulta a autorização no servidor e falha fechado se ela estiver ausente ou revogada, mas a interface pode sugerir uma confirmação que ainda não ocorreu; uma revogação offline também pode não alcançar imediatamente outro dispositivo. O estado de consentimento precisa mostrar claramente pendência/erro e a confirmação remota antes de tratar a alteração como efetiva em todos os lugares.

### A3 — Configuração descrita para IA não corresponde ao servidor presente no repositório

**Prioridade: decisão operacional necessária.** O material de tarefa anexado descreve secrets em Supabase Edge Functions e afirma que NEX_LOG_SALT não seria necessário. No commit auditado, não foi encontrada Edge Function; o gateway Python em gateway/app.py exige SUPABASE_URL, OPENAI_API_KEY, NEX_LOG_SALT e SUPABASE_ANON_KEY no servidor e usa o salt para fingerprint de logs. Nenhum secret foi configurado. O responsável deve escolher o modelo de hospedagem e provisionar as variáveis no serviço correto, ou autorizar uma mudança de arquitetura. Não coloque chaves no cliente nem em conversa, PR ou relatório.

### A4 — Contexto financeiro redundante enviado ao gateway

**Prioridade: média, privacidade/minimização.** Após o consentimento, o cliente inclui financial_context na requisição; o gateway o desconsidera e usa somente os dados confiáveis que consulta no servidor. Remover o campo desnecessário reduziria a superfície de exposição, após confirmação de que nenhum consumidor autorizado depende dele.

### A5 — Prova de isolamento hospedado pendente

**Prioridade: bloqueia homologação de segurança.** Os testes SQL/PGlite do CI são locais e não comprovam a política RLS do projeto hospedado. A migração de fechamento mensal chega à cadeia 0.25, enquanto o app avaliado é 0.24.0; os próprios comentários descrevem o staging como necessário antes de homologar. Uma pessoa autorizada deve aplicar a sequência em staging e comprovar leitura/escrita isolada com duas contas sintéticas antes de qualquer release.

### A6 — QA de Android/Windows, tema e acessibilidade por perfil pendentes

**Especificação permitida concluída nesta rodada:** [Matriz preliminar de temas acessíveis](NEXGRANA_TEMAS_ACESSIVEIS_SPEC.md) em estado DRAFT; não altera o aplicativo e não substitui mock interativo ou revisão visual. A implementação permanece bloqueada até QA tela a tela.

**Prioridade: bloqueia aceite funcional/visual.** A tela de transações não foi exercitada em telefone Android. A fonte tem três presets de aparência, sem configuração de tema vinculada ao perfil ativo; a persistência observada é por usuário/domicílio. Isso não satisfaz um requisito que exija preferência individual por perfil. A revisão visual deve confirmar contraste, escala, leitor de tela, teclado, rotação e navegação por toque. A especificação do tema pode avançar; a implementação permanece dependente do gate de QA indicado na solicitação.

## Próximas ações para o responsável e para o próximo Codex

1. Recuperar ou gerar novos artefatos a partir de um SHA revisado; registrar hashes que possam ser verificados por download.
2. Atualizar o manifesto, o BUILD_STATUS e o texto da PR para apontarem a mesma execução, commit e artefatos.
3. Resolver A1–A3: decidir a hospedagem do gateway, corrigir a divulgação de privacidade e tornar explícito o estado de gravação/revogação do consentimento; reduzir o contexto enviado.
4. Aplicar as migrações somente em staging autorizado e executar prova de isolamento RLS com duas contas sintéticas.
5. Instalar e testar a mesma build em aparelho Android e Windows; guardar checklist e evidência de transações, acessibilidade e tema.
6. Comparar a base da PR com main e só então iniciar outra rodada completa de CI, homologação e decisão de release.

**Estado final: NO-GO para release.** O teste unitário da continuidade mensal passou; os bloqueios acima continuam abertos e nenhum deles foi mascarado como concluído.


### A7 — Descoberta de importação de extratos sem evidência compatível com o status concluído

**Estado: PARTIAL, pendente de revisão.** O prompt de backlog marca a descoberta como concluída sem link de evidência. No snapshot, encontrei uma menção genérica a importação/deduplicação, mas não o pacote de aceite (formatos, fluxo, protótipo, modelo, acesso por perfil, retenção e testes). A tarefa agora tem [documento de descoberta](NEXGRANA_IMPORTACAO_EXTRATOS_DISCOVERY.md) e [protótipo responsivo estático](prototypes/importacao_extratos_demo.html), ambos com dados sintéticos. CSV-first é recomendação provisória; OFX fica para etapa posterior após verificar parser compatível com Android/Windows. Nenhum parser, teste de aplicativo, fixture real, migração ou armazenamento foi implementado. Revisão UX/Segurança, validação com fixtures sintéticas e parecer de privacidade/jurídico continuam pendentes antes de produção.
