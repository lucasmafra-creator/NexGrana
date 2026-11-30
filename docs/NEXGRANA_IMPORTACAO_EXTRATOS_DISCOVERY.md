# Descoberta — importação assistida de extratos

**Estado:** PARCIAL — descoberta e protótipo de revisão preparados; não aprovado para implementação.  
**Base analisada:** PR #1, commit b3f95e376444e8c6417b521fcd8b6a681101cb9.  
**Dados:** somente exemplos sintéticos. Nenhum extrato real, banco conectado, credencial ou serviço remoto foi usado.

## 1. Conferência do status anterior

O backlog anexado marca esta tarefa como concluída, mas não aponta evidência. No commit analisado, o documento operacional menciona genericamente importação com chave externa e deduplicação; não foi localizada a entrega com formatos aceitos, fluxo de revisão, protótipo, modelo, matriz de acesso, retenção e plano de testes que o aceite solicita.

A fonte atual de dependências lista Flet, Supabase e armazenamento seguro, mas nenhum parser bancário. O motor financeiro já trabalha com renda/despesa por membro, data, valor e parcelas. A tela de transações exige seleção de membro e a regra financeira não deve ser substituída pela importação. Portanto, este documento é uma proposta de descoberta, não confirmação de capacidade implementada.

## 2. Decisão recomendada sobre formatos

**MVP recomendado: CSV exportado pelo próprio usuário, com mapeamento explícito de colunas e prévia antes de qualquer gravação.** CSV é simples de obter e não requer credenciais bancárias, mas sua pontuação e representação variam entre emissores. RFC 4180 descreve convenções comuns e é informativo; exige tratamento cuidadoso de cabeçalho, aspas, quebras de linha e codificação. Referências: [RFC 4180 no RFC Editor](https://www.rfc-editor.org/info/rfc4180/) e [RFC 7111, atualização relacionada](https://www.rfc-editor.org/info/rfc7111/).

**OFX: candidato à segunda etapa**, depois de confirmar biblioteca mantida e compatível com Windows/Android, versões exportadas por bancos escolhidos e tratamento de datas, identificadores e sinais. O grupo OFX da Financial Data Exchange publica a especificação bancária, atualmente identificada como versão 2.3: [FDX — OFX Work Group](https://financialdataexchange.org/about-fdx/ofx-work-group/). Não há parser OFX no conjunto de dependências do commit analisado.

**Fora do MVP:** PDFs, imagens/OCR, arquivos de planilha além de CSV, QFX e qualquer conexão direta com banco. Não solicitar login, senha, token, credencial de Open Finance ou scraping. A lista de instituições e formatos concretos precisa ser decidida com o responsável antes de prometer compatibilidade. Nenhum banco será declarado suportado sem fixture sintética que represente seu formato exportado e aprovação de QA.

## 3. Fluxo proposto sem escrita automática

1. **Escolher arquivo:** aceitar somente a extensão/formato habilitado, mostrar limite de tamanho e explicar que o arquivo contém dados financeiros. Não fazer upload do arquivo original.
2. **Detectar e mapear colunas:** sugerir data, descrição e valor; pedir confirmação explícita de coluna, separador, codificação, separador decimal, formato de data, conta e membro. Não adivinhar valores ambíguos.
3. **Prévia e validação:** mostrar todas as linhas válidas, erros e possíveis duplicatas. Sinalizar linhas futuras, moeda desconhecida, campos ausentes, valores zero/ambíguos e data fora do período. Nenhum lançamento é criado nesta etapa.
4. **Revisar e classificar:** permitir excluir linha da importação, escolher renda/despesa e atribuir cada linha a um perfil autorizado. Não inferir categoria ou parcelamento. Despesa parcelada na fatura não prova o total de parcelas da compra.
5. **Confirmar:** exibir contagem, soma de entradas/saídas, período, conta e perfil. A única ação que cria lançamentos é uma confirmação explícita do usuário sobre a lista revisada.
6. **Resultado e desfazer:** mostrar IDs e resumo de itens gravados. Desfazer remove ou cancela somente os lançamentos identificados por este lote, com confirmação e sem alterar lançamentos preexistentes. Se um item já foi editado ou consumido por regra posterior, bloquear desfazer automático e oferecer revisão manual.

O parser deve produzir uma fila de rascunhos sem efeito contábil. O fechamento mensal, saldos de abertura/fechamento e totais calculados continuam sendo responsabilidade do motor existente; jamais copiar o saldo final do arquivo para substituir o saldo calculado no app.

## 4. Modelo de dados proposto para descoberta

Este é um contrato conceitual, não uma migração.

**Lote de importação:** id; usuário proprietário; domicílio; membro-alvo; conta selecionada; formato e versão do parser; SHA-256 do arquivo para detectar reenvio; intervalo informado; status (rascunho, revisado, aplicado, cancelado, falha); contagens por estado; timestamps de criação e expiração. Não persistir o nome do banco se não for necessário.

**Linha de revisão:** índice original da linha; hash estável de conteúdo normalizado; data original e data normalizada; descrição original e descrição apresentada; valor decimal original/normalizado; direção escolhida pelo usuário; membro; possível chave externa do emissor; código de validação; candidato a duplicata; status de revisão. Dados brutos permanecem somente no dispositivo e não entram em logs.

**Lançamento aplicado:** usar os modelos e serviços financeiros existentes depois da confirmação. Armazenar apenas a referência mínima ao lote/linha para idempotência e eventual desfazer. Não gravar arquivo de extrato, não atualizar saldo inicial, saldo de fechamento ou resumo financeiro.

Para CSV, não existe um identificador de transação universal. Usar hash de arquivo + conta + período para identificar um reenvio exato e comparar linha normalizada como indicação de possível duplicata. Nunca excluir automaticamente uma transação só porque data e valor coincidem: compras legítimas podem repetir o mesmo valor no mesmo dia. OFX pode fornecer identificador do emissor, sujeito a validação por versão e banco.

## 5. Regras financeiras que não podem ser perdidas

- Converter valores para Decimal/centavos; não usar ponto flutuante para decidir igualdade ou somas.
- Não alterar um lançamento existente durante importação. Duplicatas candidatas ficam visíveis para decisão humana.
- Preservar a data da transação como fornecida; não deslocar mês ou competência para caber na tela selecionada.
- Datas futuras ficam em revisão com confirmação explícita; datas inválidas não são aplicadas.
- Não inferir parcela atual/total, recorrência, categoria, conta ou membro a partir da descrição.
- Se a importação incluir uma despesa e o modelo exigir vencimento, mostrar a diferença entre data da transação e vencimento; não tratar as duas como equivalentes sem decisão explícita.
- Lançamentos retroativos em mês fechado mantêm a data verdadeira e usam o recálculo existente; não reescrever saldo transportado manualmente.
- Reimportar o mesmo arquivo não duplica lote silenciosamente; mostrar quais linhas foram reconhecidas e permitir revisão.
- Não fazer gravação parcial se houver erro de validação em um item após confirmação; usar lote atômico ou um plano explícito de recuperação.

## 6. Matriz de acesso e isolamento

| Situação | Ver arquivo/rascunho | Atribuir membro | Aplicar/desfazer |
|---|---|---|---|
| Usuário individual autenticado | Somente os próprios lotes | Somente perfil pessoal | Somente lançamentos próprios |
| Membro autorizado do domicílio | Somente lote criado no domicílio ativo | Membros ativos daquele domicílio | Conforme permissão de escrita já existente |
| Outro membro do mesmo domicílio sem permissão de escrita | Não acessar lote privado alheio | Não | Não |
| Conta de outro domicílio/usuário | Negado por RLS e filtro local | Não | Não |

A implementação deve revalidar usuário, domicílio, membro e permissão no servidor em cada escrita. Não confiar em identificador de membro vindo do arquivo ou do cliente. Testar com duas contas sintéticas e dois membros no mesmo domicílio; tentativa de ler, aplicar ou desfazer lote cruzado deve falhar sem revelar descrição ou valor.

## 7. Privacidade, segurança e retenção

- Importação local no dispositivo, por padrão. O arquivo original não é enviado ao Supabase, ao gateway de IA, a analytics ou a logs.
- Se rascunho persistente for indispensável, guardar somente no cofre criptografado, ligado ao usuário/domicílio/membro; definir expiração curta e apagar ao cancelar, aplicar ou sair da conta. Proposta: apagar o rascunho bruto após aplicar/cancelar e nunca guardar uma segunda cópia do arquivo.
- Limitar tamanho e quantidade de linhas; validar tipo pelo conteúdo além da extensão; rejeitar binários, fórmulas inesperadas e registros malformados; escapar texto ao renderizar.
- Logs contêm apenas código do erro, contagens e ID aleatório do lote. Nunca incluir nome, conta, descrição, valor, arquivo ou linha bruta.
- Não usar extrato real em testes. Não pedir credenciais bancárias.
- Antes de produção, revisão de privacidade/jurídica deve avaliar finalidade, base legal, transparência, retenção, direitos do titular, subprocessadores e necessidade de RIPD. Este documento não é parecer jurídico nem aprovação LGPD.

## 8. Plano de testes — pendente de implementação

Usar somente fixtures sintéticas criadas para QA:

- valores com sinal, centavos, milhares, separador decimal vírgula/ponto e linhas de renda/despesa;
- valores zero/negativos/ambíguos e arredondamento em centavos;
- parcelas: garantir que o sistema não invente número ou total de parcelas;
- duplicata dentro do mesmo arquivo, arquivo idêntico reimportado e transações legítimas iguais em data/valor;
- datas BR/ISO válidas, bissextas, inválidas, ausentes e futuras;
- linha de mês anterior fechado: manter data e recalcular pelo motor, sem substituir saldo;
- troca de domicílio/perfil durante revisão, membro removido e tentativa entre duas contas;
- cancelamento antes de aplicar e desfazer lote aplicado sem tocar em lançamentos antigos;
- CSV vazio, sem cabeçalho, delimitador inesperado, aspas/quebras de linha, UTF-8/BOM, excesso de colunas, conteúdo truncado, arquivo muito grande e conteúdo que não é CSV;
- falha de rede após confirmação: idempotência e recuperação sem duplicar ou perder lote;
- leitor de tela, teclado, escala do texto, rolagem e viewport móvel/desktop no fluxo completo.

## 9. Protótipo e estado

- [Protótipo responsivo estático](prototypes/importacao_extratos_demo.html): somente visual, com dados TESTE, sem JavaScript, parser, upload, persistência ou rede.
- Fluxo, campos, modelo conceitual, acesso, riscos e testes planejados estão documentados neste arquivo.
- **PASS:** evidência de descoberta e fluxo de revisão preparados nesta branch.
- **BLOCKED:** validar formatos concretos com fixtures sintéticas e decidir política de suporte/conta antes da implementação.
- **NOT RUN:** nenhum parser, teste de app, teste hospedado, teste com conta real, parecer jurídico ou QA em Android/Windows foi executado.
- **Não aprovado para produção.** Manter a tarefa em PARTIAL até revisão de UX/Segurança e evidências de teste.

## Referências

- [RFC 4180 — CSV](https://www.rfc-editor.org/info/rfc4180/)
- [RFC 7111 — atualização relacionada ao tipo text/csv](https://www.rfc-editor.org/info/rfc7111/)
- [FDX — grupo de trabalho e especificação OFX](https://financialdataexchange.org/about-fdx/ofx-work-group/)
- [Motor financeiro no SHA auditado](https://github.com/lucasmafra-creator/NexGrana/blob/b3f95e376444e8c6417b521fcd8b6a681101cb9/NexGrana/src/services/finance_engine.py)
- [Tela de transações no SHA auditado](https://github.com/lucasmafra-creator/NexGrana/blob/b3f95e376444e8c6417b521fcd8b6a681101cb9/NexGrana/src/screens/movements.py)
