# Workflow de engenharia com IA: documento de design

Este documento junta as ideias para um workflow próprio de engenharia com agentes, montado a partir do que funciona no pstack, nas skills do Matt Pocock e nas agent-skills do Addy Osmani. Ele é a entrada para o `wayfinder`: separa o que já está decidido, o que está em aberto e o que precisa de pesquisa. Nada aqui está implementado.

Rascunho de 2026-12-15, escrito a partir de uma conversa de entrevista e revisado item por item com o dono. Tudo que está em "Premissas" é hipótese, não fato. As notas de rodapé marcam onde a primeira versão transformou ressalva ou opinião do assistente em decisão.

**Pré-requisito do `wayfinder`:** ele cria o mapa como issues no issue tracker do repo e pede o `/setup-matt-pocock-skills` antes. Este repo ainda não tem isso configurado.

## Destino

Um conjunto de skills que se compõem, distribuível como skills soltas e como plugin do Claude Code. Ele precisa deixar o dono escolher, etapa por etapa, entre mandar só o objetivo e participar de perto. Os princípios valem em qualquer modo.

Dois requisitos ligados entre si:

- **Automático, sem ter que lembrar de comandos.** O dono não deveria precisar decorar qual skill chamar em cada momento.
- **Usável por outras pessoas, técnicas ou não.** O workflow começa feito para o dono, mas pessoas não técnicas também devem conseguir usá-lo, inclusive num modo totalmente autônomo que entregue qualidade altíssima e verificada. Isso muda o desenho.[^outras-pessoas]

O que é novo aqui é a composição com regulagem, não as peças. As peças já existem nos três workflows, e a ideia é pegar de cada um só o que funciona.

O trabalho do `wayfinder` termina quando cada pergunta em aberto abaixo tiver uma decisão e o conjunto de skills estiver definido o bastante para começar a escrever.

## O problema

O problema mais central é a **peça enterrada**: coisas que poderiam ser soltas e recombinadas vivem presas dentro de outras. O principal exemplo é o handoff do pstack, que só existe como os playbooks "Pause safely" e "Session pickup", dentro do `poteto-mode`.

Nenhum dos três workflows entrega o destino hoje:

- **pstack** é autônomo e tem as melhores ideias de verificação, protótipo e arquitetura. Mas enterra peças: os 22 playbooks são arquivos em `skills/poteto-mode/playbooks/` e só existem dentro do `poteto-mode`. Ele também é acoplado ao Cursor e ao GitHub (`gh` fixo, Bugbot, cloud agents), o TDD é opcional e não há entrevista para quando o objetivo não está claro.
- **Matt Pocock** separa muito bem as peças e as bordas, e as integrações vivem no repo, em `docs/agents/`. Mas toda etapa precisa ser invocada à mão, falta verificação com evidência e parece feito para modelos mais fracos que os de hoje. Na experiência do dono, o grilling cansa: são perguntas e configuração demais.[^grilling]
- **Addy Osmani** liga o TDD sempre e roteia as skills pela descrição. Mas exige spec e para em portões a cada fase, e o `/build auto` não roda sem spec. Ele não tem princípios soltos como o pstack: as regras moram em cada skill (seções "Common Rationalizations", "Red Flags" e "Verification"), e os checklists compartilhados ficam em `references/` e são copiados para as skills que os usam.

Nenhum benchmark compara esses fluxos. As comparações que existem são posts de quem usa.

## Norte

O workflow existe para recuperar coisas que se perderam com o uso de agentes:

- **Entendimento**: com IA a gente produz cada vez mais e entende cada vez menos o que constrói. O workflow precisa manter o dono presente no processo de engenharia e entendendo o que está sendo feito. Com o workflow do Matt, o dono entendia melhor o que acontecia.
- **Gut feeling**: o humano entra quando quer e quando se interessa, e fica de fora quando não quer.
- **Taste**: o julgamento humano dá a direção, principalmente na hora de evoluir o ambiente e escolher entre alternativas.

O objetivo é somar a intuição e o conhecimento humanos com a escala dos agentes (explorar, escrever código em volume, tocar partes grandes da base) sem perder validação, verificação e corte. A frase da Lauren Tan que resume isso: "build things that only you can build".

## Princípios

Valem em qualquer modo e em qualquer etapa.

1. **Construir entendimento.** O workflow nunca troca o entendimento do dono por volume. É a resposta direta à Premissa 1: se delegar a leitura e a escrita faz perder o aprendizado, o workflow precisa devolver esse aprendizado de outro jeito.
2. **Toda afirmação se apoia em algo lido ou checado.** Antes de perguntar ao dono, o agente procura a resposta no repo ("Interview the repo, not the user", do pstack). Antes de mexer ou descrever, lê o código. Antes de afirmar o que uma lib faz, lê a cópia instalada. Antes de dar como pronto, um build, teste ou execução mostra funcionando. As três últimas regras vêm do `CLAUDE.md` em `joaoprocopio/setup` (`src/steps/0170-claude-code/CLAUDE.md`).
3. **Agnóstico de harness e de modelo.** O núcleo funciona em qualquer harness e com qualquer modelo. O que é específico de cada um mora em adaptadores finos.
4. **Os princípios de engenharia são curados, não copiados.** O conjunto sai de buscar, comparar e escolher, e o texto de terceiros é reescrito com palavras próprias, citando a fonte.

## Premissas

São hipóteses do dono do workflow, para o `wayfinder` testar e, se for o caso, derrubar.

1. **IA é engenharia de contexto somada a automação.** O ensaio do Rich Hickey sustenta a segunda metade: um LLM não é uma ferramenta que se empunha, e sim uma automação para a qual se entrega trabalho. O custo, segundo ele, é perder o aprendizado que vem de fazer. O Princípio 1 é a resposta do dono a esse custo.
2. **Linguagem é o meio da automação.** Se o modelo é de linguagem, a escrita das skills, dos docs e dos artefatos precisa ser bem feita.
3. **Composição torna a escolha trivial.** Com as peças bem definidas, decidir quando e como usar cada uma fica fácil.
4. **A personalização mora na camada de linguagem.** Pessoas técnicas e não técnicas usam o mesmo workflow. Muda só o perfil no `CLAUDE.md` global e o output style, que ficam fora do workflow.
5. **Modelos de fronteira dispensam micromanagement.** O humano define o objetivo e o critério de pronto, e o modelo decide o como. Esse é o argumento do Guide Pt. 2 da Lauren Tan, "The art of supervising someone smarter than you".

## Decisões até aqui

### Escopo e distribuição

- O núcleo é só Markdown e não depende de harness. O Claude Code e o formato de plugin são camadas finas de adaptação. Nenhuma ferramenta específica entra no núcleo.
- **Wizard e setup são coisas diferentes.** O wizard roda na instalação e configura como o workflow é instalado.[^wizard] O setup é a entrada do workflow num repositório: os contratos de integração e o `docs/agents`. Referências para o setup: `/setup-matt-pocock-skills` e `/setup-pstack`.

### Integrações são contratos do repo

Toda integração (issue tracker, VCS, CI, mensageria, observabilidade) é um contrato definido no próprio repo, no modelo do `docs/agents/` do Matt. As skills dizem "issue tracker", nunca "Jira" ou "GitHub". O workflow só costura o fluxo com esses contratos.

Exemplo do problema: num repo de trabalho que usa Bitbucket e Jira por meio de um CLI interno, o pstack precisa de um remendo no `CLAUDE.md` traduzindo cada `gh` para o CLI. Com contratos, isso deixa de ser exceção e vira o desenho.

### Peças compostas, nada enterrado

- Cada workflow é uma skill própria, que se pode chamar direto ou que o modelo puxa pela descrição. Nada de playbooks guardados dentro de um modo.
- Pode existir algo parecido com o `poteto-mode`, mas ele só compõe skills soltas, e o humano pode entrar ou pular qualquer uma delas.

### Factoring e a Boy Scout Rule

Factoring é levar os princípios de refactoring para antes do código.[^factoring] O agente desenha antes de implementar (APIs, tipos, onde a mudança encaixa) e já escreve bem na primeira versão. Quando faz sentido, quando o dono deixa ou quando o dono pede, ele faz o prefactor da região que vai tocar. Ou seja, primeiro torna a mudança fácil e depois faz a mudança fácil.

A ideia vem de como o dono trabalhava quando escrevia código à mão: fazer um prefactor ou refactor antes de uma feature para manter a base boa como um todo. O nome para isso é a **Boy Scout Rule**: deixar o código mais limpo do que encontrou. Vale para o prefactor e para o refactor, e a ideia é sempre melhorar e evoluir a base.

Nenhum dos três workflows tem isso como passo. O `architect` do pstack esboça tipos e assinaturas antes do código, mas não decide se vale refatorar primeiro.

### Objetivo sempre

O objetivo e o critério de pronto, que precisa poder passar ou falhar, são sempre obrigatórios. Referência: o prompt de objetivo do pstack tem cinco partes (objetivo, critério de pronto, prova, o que você já sabe, restrições).

Nem sempre o objetivo, o critério de pronto ou a prova estão claros. Nesses casos, a entrevista do Matt (`grill-me`, `wayfinder`) funciona muito bem, e ela falta no pstack.

Entrevista e modo autônomo produzem o mesmo artefato: objetivo, critério de pronto, restrições e decisões. Na entrevista, o dono preenche. No modo autônomo, o modelo preenche e o dono revisa.

### Controle por etapa

O dono participa muito das etapas que valoriza e pula as outras, dentro do mesmo trabalho. O controle se escolhe por etapa, não por tarefa.

### Verificação com evidência

Testar e verificar tudo. Teste não basta. O trabalho só está pronto quando roda de verdade, foi exercitado como um usuário exercitaria e deixou evidência. Essa parte vem do pstack.

O **feature map** é um conceito fundamental. Ele é o mapa de funcionalidades que o dono tinha na cabeça quando escrevia código à mão, só que agora como um artefato em Markdown que os agentes leem e usam para dirigir o app.

### Contexto como pilar

A pergunta central é **quando** cada coisa entra no contexto. Trabalho lateral, como polir a escrita durante uma tarefa de código, não deve sujar o contexto de quem está codando. Pode ir para um subagente ou ficar para o fim da tarefa, na própria sessão. Subagentes customizados são uma peça a explorar.

Existem abordagens diferentes, para servir de referência:

- `ask-matt` do Matt: uma janela só, e o dono decide quando limpar ou compactar.
- `ea` do Matt (antes `chief-of-staff`, em `skills/in-progress/ea`): delega o trabalho a subagentes e mantém a própria janela limpa.
- `context-engineering` do Addy: ensina o que carregar e quando.

### Modelos certos para cada tarefa

Saber delegar cada tarefa ao modelo certo é parte do workflow, porque modelos diferentes têm capacidades diferentes. Hoje o dono usa o Opus como principal e quer usar mais o Fable, o Sonnet e o Haiku em tarefas específicas. Escolher o modelo é problema da camada de adaptação de cada harness, não do núcleo.

### Escrita

Haverá várias skills de escrita, uma por propósito, e elas se compõem:

- `writing` (deste repo): boa escrita em geral e os sinais de texto de IA. Já trouxe princípios do `technical-writing` do pstack, como o Diátaxis, e ainda pode melhorar bastante.
- `writing-for-agents` do Matt, copiada como ponto de partida: carga cognitiva, tokens e quando carregar cada coisa. É bem superior ao `technical-writing` do pstack.
- Skills para artefatos específicos, como o `pr` do Matt para corpos de PR.

As duas primeiras juntas dão o melhor resultado, porque a segunda faz a documentação se compor. A voz com que o agente fala com o dono fica fora do workflow, no output style e no perfil do dono.

### Handoff

O handoff é uma primitiva solta, que se usa a qualquer momento: passar um pedaço adiante, abrir trabalho em paralelo sem sujar a sessão atual, reproduzir um bug em outra sessão. Ponto de partida: `skills/productivity/handoff` do Matt.

### Evoluir o ambiente

"Code is memory", como diz a Lauren Tan na talk "All code is slop except mine" (print na [issue 2](https://github.com/joaoprocopio/skills/issues/2)). O código, a documentação no código e o ferramental dos agentes são memória e ambiente, e precisam evoluir sempre. Os dois artigos do guia do pstack também falam disso: verificação e ambiente que melhora com o uso.

O workflow precisa de um jeito contínuo de fazer isso: compartilhar conhecimento refinado entre agentes, corrigir convenções quebradas e melhorar a verificação. As fontes desse conhecimento são as integrações do próprio repo, e quem dá a direção é o taste do dono.

Referências a avaliar: `/automate-me`, `/correct`, `/no-prose` e o playbook de Eval do pstack.

### Evals

As evals garantem que o workflow funciona e é integrado. Não servem para competir em métrica com o pstack nem com ninguém.

## Perguntas em aberto

1. **Fork do Matt ou do zero.** O dono tende a começar pelo fork do Matt, que é o que mais gosta e o que usou nos últimos seis meses.
2. **TDD sempre?** No pstack é opcional e precisa ser pedido. O Matt obriga TDD durante a implementação, o que deu outputs muito bons e faz falta hoje. Tendência do dono: sempre.
3. **Spec ainda é necessária?**[^opiniao] Uma hipótese é que o artefato escrito cresce com a distância do leitor: objetivo no prompt para mudança pequena na mesma sessão, entrevista para intenção ambígua, protótipo ou esboço de tipos para design incerto, e spec só para trabalho que atravessa sessões, subagentes ou tickets. Evidências: o card do issue tracker guarda o que importa depois do merge, e a `ea` do Matt só gera spec para trabalho grande.
4. **De quem é o jeito de verificar?**[^opiniao] Uma hipótese é que o jeito de rodar e dirigir o app (o equivalente ao `verify-<app>` do pstack) e o feature map sejam contratos do repo, como as integrações, e o workflow só exija a prova.
5. **Padrão de autonomia.** Quando o dono não diz nada, o agente escolhe sozinho o nível de design e avisa, ou pergunta antes? Decidir sozinho é mais rápido e o erro aparece mais tarde. Perguntar é mais seguro e interrompe mais. Inspirações: o bloco de premissas do Addy, em que o agente lista o que assume e diz "corrija agora ou eu sigo", e o `/build` (uma tarefa e para) e o `/build auto` (uma aprovação e roda tudo) do Addy.
6. **Onde o agente para e chama o dono.** Hipótese do dono: isso emerge da composição. Candidatos: ação irreversível, trade-off de produto, mudança no que o usuário vê.
7. **Níveis de envolvimento no design.** O que conservar: fazer design antes de implementar, pular o design, fazer em níveis diferentes (só implementar, desenhar, explorar com protótipos ou arena), deixar o agente desenhar e só confiar, ou revisar o desenho. Uma ideia é o modelo sugerir o nível pelo tamanho e pelo risco, e o dono sobrescrever com uma palavra.
8. **Entrevista leve.** Como perguntar só o que o modelo não consegue decidir, sempre com uma resposta recomendada? Sem limite numérico de perguntas: regras numéricas rígidas funcionam mal com agentes, como ensina o `writing-for-agents`.
9. **Aprender revisando as decisões do agente.** Um registro de decisões, ligado desde o começo do trabalho, ajudaria o Princípio 1? O dono não revisaria sempre. Referências: `show-me-your-work` do pstack (log em TSV, uma linha por decisão com o quê, por quê, evidência e resultado) e `/teach`, que faz o agente explicar por que implementou de um jeito e não de outro.
10. **Automático sem playbooks.** Skills soltas que se compõem bem dispensam playbook: no Matt, o agente usa a skill `pr` sozinho, só pelo contexto. Talvez baste uma dica de composição numa entrada como `/go`.
11. **Entrada e roteamento.** Um comando único (um `/go <objetivo>`) ou nenhum, com o modelo puxando as skills pela descrição? Roteadores são um ótimo jeito de fazer workflows autônomos: `ask-matt` do Matt e `using-agent-skills` do Addy. O Addy avisa que dois roteadores ao mesmo tempo dão problema. Também falta decidir quais skills o usuário chama e quais o modelo puxa sozinho.
12. **Nomes das etapas.** Um palpite seria objetivo, design, implementação, verificação e entrega. Ainda não está definido.
13. **Vários modelos sem depender de harness.** A arena e o cross-judge do pstack usam modelos de famílias diferentes. Em alguns harnesses o modelo só se escolhe no frontmatter da skill, não na prosa. Referências de adaptação: o doc de harness do pstack (`docs/harness/claude-code.md`) e os adaptadores do Addy (`.claude/commands`, `.gemini/commands`, `.codex-plugin`).
14. **Como saber que funciona.** Plugin evals do Claude, evals de roteamento ou outra coisa?
15. **Memória e evolução do ambiente.** Como juntar o que a `ea` (wiki datada), o `retro`, o `/recall` e o `/reflect` resolvem, usando só integrações que o repo declara?
16. **Ferramentas determinísticas.** Hooks, scripts e CLIs entram no workflow, ou ficam no repo? O pstack chama isso de "Build the Lever".
17. **Princípios compartilhados sem enterrar.** Como cada skill acessa os princípios? Referência: o Addy guarda checklists em `references/` e um script (`scripts/sync-shared-references.js`) copia o texto para cada skill que usa, com o CI conferindo se as cópias batem.
18. **O que o workflow não é.** Falta listar os não-objetivos, no formato do `.out-of-scope/` do Matt: um arquivo por ideia recusada, com o motivo.

## Pesquisa

A pesquisa é uma etapa do design, e o agente também deve trazer fontes ao dono. Ela tem quatro frentes:

- **Literatura científica**: o que já está estabelecido e o que funciona no trabalho com IA.
- **Outras empresas e pessoas**: como trabalham com agentes na prática.
- **Benchmarks**: o que existe para comparar abordagens.
- **Pessoas de referência**: a opinião de quem é significativo na área, como o Rich Hickey.

### Pistas

- **Princípios**: comparar os 24 `principle-*` do pstack, as regras embutidas nas skills do Addy (`constraint-driven-development`, `doubt-driven-development`, `code-simplification`), o catálogo de code smells e técnicas do Refactoring Guru e o Obey the Testing Goat. Escolher, fundir e cortar.
- **Factoring**: existe literatura ou prática sobre aplicar refactoring antes da primeira versão? Pontos de partida: "make the change easy, then make the easy change", do Kent Beck, e a Boy Scout Rule.
- **Roteamento por descrição**: como o Addy escreve as descrições e as evals de "não deve disparar" em `evals/`.
- **Plugin evals do Claude Code**: o que existe hoje e se serve para testar um workflow inteiro. Não verificado.
- **Delegação entre modelos**: como cada harness (Claude Code, Cursor, Codex) deixa escolher o modelo de um subagente ou skill.
- **Feature map e skill de verificação**: o `create-verification-skill` do pstack e o exemplo em `poteto/verification-skill-example`.
- **Engenharia de contexto**: estudos e práticas sobre quando carregar o quê e sobre o custo do contexto sujo.
- **Automação e aprendizado**: pesquisa que confirme ou derrube a premissa do Hickey de que delegar a leitura e a escrita impede o aprendizado.
- **Técnicas da Lauren Tan**, para pensar, sem uso definido: o prompt indireto (pedir ao agente que reformule o problema com as palavras dele), `/in-your-own-words`, `/sharpen`, `/reframe`, não aceitar o primeiro design, não revisar plano abstrato e o README-driven development.
- **Grafos e máquinas de estados para validar**: quebrar o sistema em grafo ou máquina de estados e validar todas as possibilidades, como teste quase formal. Fontes: [100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill), [Pure UI in the Agentic Era](https://mattrothenberg.com/notes/pure-ui-agentic-era/) e [CodeGraph](https://github.com/codegraph-ai/CodeGraph).
- **Automação de browser para verificar**: agent-browser, playwright-cli e o [CLI do Chrome DevTools para agentes](https://developer.chrome.com/docs/devtools/agents/cli).
- **Fontes de contexto**: [context7](https://github.com/upstash/context7), MCP que busca a documentação atual das libs.
- **Outras talks**: procurar talks como a da Lauren Tan em ai.engineer.
- **Outros workflows**: Superpowers, GitHub Spec Kit, BMAD, GSD e OpenSpec, procurando peças que valha trazer.
- **Fontes do dono**: links guardados localmente, a revisar e incluir.

## De onde vem cada peça

| Peça | Origem | Onde |
| --- | --- | --- |
| Integrações como contrato do repo | Matt | `skills/engineering/setup-matt-pocock-skills`, `docs/agents/` |
| Escrita para agentes | Matt | `skills/productivity/writing-for-agents` |
| Escrita em geral | este repo | `skills/writing` |
| Corpo de PR | Matt | `skills/engineering/pr` |
| Handoff | Matt | `skills/productivity/handoff` |
| Entrevista | Matt e Addy | `skills/productivity/grill-me`, `skills/interview-me` |
| Refinar uma ideia | Addy | `skills/idea-refine` |
| TDD | Matt e Addy | `skills/engineering/tdd`, `skills/test-driven-development` |
| Deep modules | Matt | `skills/engineering/codebase-design` |
| Interface antes da implementação | Addy | `skills/api-and-interface-design` |
| Entrega em fatias pequenas | Addy | `skills/incremental-implementation` |
| Protótipo | Matt e pstack | `skills/engineering/prototype`, playbook de Prototype |
| Arquitetura antes do código | pstack | `skills/architect` |
| Vários candidatos | pstack | `skills/arena`, `skills/swarm` |
| Princípios soltos | pstack | `skills/principle-*` |
| Checklists compartilhados | Addy | `references/`, `scripts/sync-shared-references.js` |
| Verificação e feature map | pstack | `skills/create-verification-skill`, `skills/maintain-verification-skill` |
| Registro de decisões | pstack | `skills/show-me-your-work` |
| Entender o código e a história | pstack | `/teach`, `/how`, `/why`, `/recall` |
| Padrão de qualidade escrito | Addy | `skills/constraint-driven-development` |
| Engenharia de contexto | Addy | `skills/context-engineering` |
| Roteamento e evals | Addy e Matt | `skills/using-agent-skills`, `evals/`, `skills/engineering/ask-matt` |
| Regulagem de autonomia | Addy | `/build`, `/build auto` |
| Mapear trabalho grande | Matt | `skills/engineering/wayfinder` |
| Retro e memória | Matt | `skills/engineering/retro`, `skills/in-progress/ea` |
| Auto-evolução | pstack | `/automate-me`, `/correct`, `/no-prose`, `/reflect` |
| Não-objetivos | Matt | `.out-of-scope/` |

Os caminhos do pstack são relativos a `pstack/` em `cursor/plugins`, versão 0.15.51. Os do Matt são relativos a `mattpocock/skills`, e os do Addy a `addyosmani/agent-skills`. Os três repos usam licença MIT.

## Riscos conhecidos

- **Roteamento depende das descrições.** Se o modelo puxa as skills pela descrição, uma descrição ruim faz a skill errada disparar ou a certa não disparar. Sem evals, isso não aparece.
- **Manutenção.** Um workflow próprio para de receber as atualizações dos outros três, e o pstack lança versões com frequência.
- **Direitos autorais.** Princípios tirados de sites e livros precisam ser reescritos, não copiados.
- **Compliance.** Nada de um repo de trabalho (nomes, ferramentas internas, código) entra neste repo, que é público. Exemplos de trabalho entram só de forma genérica.

## Limites desta pesquisa

O assistente leu os READMEs, os roteadores e as skills principais dos três repos, e os dois primeiros artigos do guia do pstack. Não leu o corpo de várias skills citadas na tabela (`architect`, `codebase-design`, a maioria das do Addy) nem as imagens da issue 2. Nesses casos, conferiu só que os caminhos existem.

## Nota sobre como este documento foi escrito

A primeira versão transformou em decisão coisas que o dono disse com ressalva ("talvez", "idealmente") e opiniões do assistente que o dono não confirmou. As notas de rodapé marcam cada caso.

Esse comportamento importa para o próprio workflow: a IA tende a perder a semântica e o prazo de validade do que recebe, e uma hipótese vira fato no resumo seguinte. É um dos motivos pelos quais o dono não usa memória automática.

## Fontes

- pstack: [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack) e [o guia](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/README.md).
- Lauren Tan: [The Complete Guide to pstack Pt. 1](https://x.com/poteto/article/2094457600259842065), sobre verificação.
- Lauren Tan: [The Complete Guide to pstack Pt. 2](https://x.com/poteto/article/2097732320606507506), sobre pesquisa, protótipo e arquitetura.
- Lauren Tan: ["build things that only you can build"](https://x.com/poteto/status/2132239697800048735).
- Lauren Tan: [All code is slop except mine](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine), talk em ai.engineer.
- Matt Pocock: [mattpocock/skills](https://github.com/mattpocock/skills).
- Addy Osmani: [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills).
- Rich Hickey: ["'AI' is Not a Tool"](https://gist.github.com/richhickey/a2e19ef3f6f69ca0cca617a8a0da2268).
- Ideias anotadas pelo dono: [joaoprocopio/skills#2](https://github.com/joaoprocopio/skills/issues/2).
- [Refactoring Guru](https://refactoring.guru/).
- [Obey the Testing Goat](https://www.obeythetestinggoat.com/).
- Comparações entre frameworks: [Spec Kit vs Superpowers](https://dev.to/truongpx396/spec-kit-vs-superpowers-a-comprehensive-comparison-practical-guide-to-combining-both-52jj), [Spec Kit vs BMAD vs OpenSpec](https://dev.to/willtorber/spec-kit-vs-bmad-vs-openspec-choosing-an-sdd-framework-in-2026-d3j) e [um mapa de mais de 30 frameworks](https://medium.com/@visrow/spec-driven-development-is-eating-software-engineering-a-map-of-30-agentic-coding-frameworks-6ac0b5e2b484).

[^outras-pessoas]: A primeira versão dizia que o uso por outras pessoas "não muda o desenho". O dono pediu que pessoas técnicas e não técnicas possam usar, então é requisito.
[^grilling]: É um detalhe da experiência do dono, não um princípio. O cansaço é problema de linguagem e de formato, e quem resolve é a camada de linguagem de cada pessoa, não a skill.
[^wizard]: O dono disse "talvez" sobre o wizard. A primeira versão registrou como decisão.
[^factoring]: O dono propôs o factoring como ideia nova, com "talvez". A primeira versão registrou como decisão.
[^opiniao]: Na primeira versão isto aparecia como decisão, mas era opinião do assistente que o dono não confirmou.
