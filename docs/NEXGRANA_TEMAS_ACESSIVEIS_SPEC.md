# NexGrana — especificação preliminar de temas acessíveis

**Estado:** ESPECIFICAÇÃO DRAFT. Não implementada nem aprovada visualmente.  
**Base analisada:** commit b3f95e376444e8c6417b521fcd8b6a681101cb9c.  
**Gate de implementação:** concluir QA tela a tela de Android e Windows, definir os tokens após revisão visual e provar isolamento por perfil antes de mudar o app.

## 1. Base atual observada

A fonte atual tem três estilos em ui/theme.py:

| Preset existente | Base | Superfície | Superfície secundária | Borda | Acento |
|---|---|---|---|---|---|
| Nex Original | Escuro marinho #080F21 | #101A31 | #17243F | #2B3C68 | Roxo Nex #7459FF |
| Claro Moderno | Claro #F4F6FC | #FFFFFF | #E9EDFA | #CDD5E9 | Roxo #6650DA |
| Grafite Tecnológico | Escuro #0C111D | #182235 | #21314A | #3A4B68 | Ciano #39BFE8 |

Os tokens visuais estão parcialmente centralizados em ui/design.py. Hoje a escolha do preset também define dark_mode, e as preferências autenticadas são salvas por usuário e domicílio, sem escopo pelo membro ativo. Portanto, não se deve reutilizar essa chave como se fosse individual por perfil.

A marca Nex e os três presets existentes devem continuar disponíveis. Não introduzir verde como acento, superfície ou identidade visual. Os tokens semânticos financeiros já existentes precisam permanecer fora da personalização do tema.

## 2. Matriz proposta de presets

Esta matriz é uma proposta de produto para revisão visual. Os três primeiros preservam os estilos existentes. Os outros são direções de design para validar; as superfícies novas não recebem valores hex finais até contraste, estados e identidade serem revisados.

| Preset proposto | Modo | Superfície e acento | Uso pretendido | Situação |
|---|---|---|---|---|
| Nex Original | Escuro | Marinho e roxo Nex atual | Padrão reconhecível da marca | Manter |
| Claro Moderno | Claro | Azul muito claro e roxo atual | Uso diário em ambientes iluminados | Manter |
| Grafite Tecnológico | Escuro | Grafite e ciano atual | Preferência de contraste frio | Manter |
| Alto Contraste | Claro ou escuro | Superfícies neutras, texto e controles com separação forte; acento Nex pareado com foreground aprovado | Baixa visão e leitura rápida | Novo; requer validação de contraste |
| Neutro Quente | Claro ou escuro | Superfícies neutras de temperatura quente; roxo Nex como acento controlado | Reduzir sensação fria sem alterar marca | Novo; valores dependem de revisão |
| Neutro Frio | Claro ou escuro | Superfícies de ardósia/azul dessaturadas; roxo ou azul aprovado | Interface discreta, sem paleta genérica | Novo; valores dependem de revisão |
| Lavanda Suave | Claro ou escuro | Roxo e azul com saturação de superfície reduzida; texto continua escuro/claro e legível | Preferência por aparência mais suave | Novo; validar que suavidade não reduza contraste |

O modo de cor deve ser uma opção independente do preset. “Sistema” acompanha a configuração claro/escuro do Android ou Windows quando a plataforma informar esse estado. “Automático” usa o modo do sistema e, se isso não for suportado, volta de forma previsível ao modo configurado no Nex. Nenhuma regra por horário ou localização será adicionada sem decisão de produto.

## 3. Opções ajustáveis

- **Acento:** seletor limitado às cores Nex aprovadas já existentes no código — roxo principal #7459FF, roxo secundário #A874FF e ciano #23D5F3/#39BFE8. Cada acento precisa de foreground e variantes de foco/hover aprovados por contraste. A escolha de acento não pode substituir cores financeiras semânticas.
- **Superfície:** família do preset escolhido (neutra fria, neutra quente ou marca atual). Ajustes ficam dentro de combinações previamente verificadas; não haverá seletor de qualquer cor em hexadecimal.
- **Densidade:** confortável como padrão; compacta para mostrar mais conteúdo; ampla para aumentar espaçamento. A densidade nunca reduz alvo de toque abaixo de 48 dp no Android, conforme o token TOUCH_TARGET atual.
- **Escala do texto:** 100%, 115%, 130% e 150%. Não reduzir abaixo do padrão do sistema. A escala do sistema deve continuar respeitada, sem cortar conteúdo ou esconder valores.
- **Modo:** claro, escuro ou sistema. “Restaurar padrão” retorna apenas a aparência do perfil atual ao Nex Original; não apaga configurações financeiras nem preferências de outros perfis.

## 4. Semântica financeira e estados

Tema controla a aparência da interface; não altera valores, classificações, saldos ou significado de dados. O catálogo de tokens semânticos (renda, despesa, sucesso, alerta, erro, seleção e foco) será inventariado antes da implementação.

Em particular, o tema não sobrescreve os tokens atuais success #36DFAE, warning #FFB020 e danger #FF6B6B. A proibição de verde vale para novos presets, acentos e superfícies. Uma cor semântica que já exista permanece somente no papel semântico aprovado e deve ser acompanhada por texto, ícone ou forma, sem depender apenas de matiz.

Estados de foco, seleção, erro, aviso, desabilitado e carregamento devem permanecer identificáveis em todos os presets. Seleção e foco usam forma/contorno além da cor. Erros nunca são indicados apenas por vermelho, e alertas nunca apenas por amarelo.

## 5. Critérios de contraste e acessibilidade

Usar WCAG 2.2 nível AA como piso para os pares que controlamos: contraste de texto de 4,5:1 para texto normal e 3:1 para texto grande; 3:1 para informação visual necessária a identificar componentes, gráficos e estados relevantes. Os valores são limites sem arredondamento. Referências W3C: [Contraste mínimo 1.4.3](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) e [Contraste não textual 1.4.11](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html).

Para cada preset e cada combinação de modo/acento/superfície, validar os pares efetivamente renderizados, incluindo texto primário/secundário, links, placeholders, borda de campo, foco, seleção, gráficos e cores semânticas. A liberação exige matriz automatizada de razões e inspeção visual em Android e Windows. Não declarar contraste validado só por olhar o hex.

Manter foco visível, ordem de teclado, rótulos acessíveis, seleção não dependente de cor, zoom/escala de texto sem corte e respeito à redução de movimento. A preferência de tema não pode desativar mensagens de erro ou estado de carregamento.

## 6. Preferência individual por perfil e sincronização

Cada preferência visual deve ser resolvida pelo escopo de conta + domicílio + membro ativo. Trocar de membro deve carregar a preferência daquele membro; inexistência de preferência usa Nex Original como fallback. Um perfil não pode herdar silenciosamente o último tema de outro integrante.

Persistência local deve usar o cofre criptografado existente. Se a sincronização for mantida, sincronizar apenas IDs de preset/tokens e escala/densidade, vinculados ao perfil autorizado por RLS; não misturar tema com orçamento ou lançamentos familiares. Antes de implementar, decidir e documentar:
- qual ID identifica o perfil individual e como é validado no servidor;
- como resolver perfil pessoal sem domicílio;
- como merge/offline e troca de dispositivo tratam preferências divergentes;
- o que acontece ao remover um membro;
- como provar isolamento entre duas contas e dois perfis do mesmo domicílio.

A prova mínima de isolamento usa dados sintéticos e verifica que alterar o tema do perfil A não muda o tema do perfil B em outro membro nem em outra conta.

## 7. Prévia e fluxo sugerido

1. A tela Aparência informa explicitamente “Preferência deste perfil” e nomeia o perfil ativo.
2. A galeria mostra cards do preset com miniatura de base, superfície, acento e exemplos sintéticos de renda, despesa, alerta, campo, foco e seleção.
3. O usuário ajusta acento, superfície, densidade, escala e modo; a prévia usa dados fixos sintéticos e não altera preferências salvas até “Aplicar”.
4. “Cancelar” descarta a prévia. “Aplicar” salva somente no perfil indicado. “Restaurar padrão” confirma e afeta somente esse perfil.
5. Se o perfil ativo mudar durante a prévia, cancelar a alteração e pedir que a pessoa reabra Aparência para evitar salvar no perfil errado.

## 8. Validação posterior obrigatória

**Não executada nesta especificação.** Após a etapa de QA em Android e Windows, validar a matriz em todas as telas: início, transações, aquisições, planejamento, mercado, Nex, análise, renda extra, investimentos, configurações, tutorial e autenticação.

Para cada tela, capturar combinações do preset claro/escuro e alto contraste, com escala 100%/150%, modo confortável/compacto, foco/seleção/erro e áreas vazias/loading. Em Android, validar teclado, rolagem, orientação, alvos de toque e fontes grandes. Em Windows, validar redimensionamento, teclado e foco. Usar conta e lançamentos sintéticos. A inspeção que originou esta especificação encontrou a preferência por usuário/domicílio, não pelo perfil ativo; a persistência por perfil ainda não está implementada nem testada.

## Decisão de etapa

- **PASS:** especificação preliminar e matriz de presets registradas, usando os tokens observados e preservando a identidade.
- **BLOCKED:** aprovação visual dos novos presets, teste de contraste das combinações finais e decisão de persistência/sincronização individual.
- **BLOCKED:** qualquer implementação no app até QA tela a tela Android/Windows identificar regressões e aceitar a base de tokens.
- **NOT RUN:** nenhum mock interativo, teste visual, tela real ou verificação em dispositivo foi executado nesta etapa.
