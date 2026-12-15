# Workflow de engenharia com IA: documento de design

Este documento junta as ideias para um workflow próprio de engenharia com agentes, montado a partir do que funciona no pstack, nas skills do Matt Pocock e nas agent-skills do Addy Osmani. Ele é a entrada para o `wayfinder`: separa o que já está decidido, o que está em aberto e o que precisa de pesquisa. Nada aqui está implementado.

Rascunho de 2026-12-15, escrito a partir de uma conversa de entrevista. Tudo que está em "Premissas" é hipótese, não fato.

## Destino

Um conjunto de skills que se compõem, distribuível como skills soltas e como plugin do Claude Code. Ele precisa deixar o dono escolher, etapa por etapa, entre mandar só o objetivo e participar de perto. Os princípios de engenharia valem em qualquer modo.

O trabalho do `wayfinder` termina quando cada pergunta em aberto abaixo tiver uma decisão e o conjunto de skills estiver definido o bastante para começar a escrever.

## O problema

Nenhum dos três workflows entrega isso hoje:

- **pstack** é autônomo e tem as melhores ideias de verificação, protótipo e arquitetura. Mas enterra peças dentro de outras: os 22 playbooks são arquivos em `skills/poteto-mode/playbooks/` e só existem dentro do `poteto-mode`. Ele também é acoplado ao Cursor e ao GitHub (`gh` fixo, Bugbot, cloud agents), e o TDD é opcional.
- **Matt Pocock** separa muito bem as peças e as bordas, e as integrações vivem no repo, em `docs/agents/`. Mas o grilling não tem limite de perguntas (o repo recusa um limite em `.out-of-scope/question-limits.md`), toda etapa precisa ser invocada à mão, e falta verificação com evidência. Parece feito para modelos mais fracos que os de hoje.
- **Addy Osmani** liga o TDD sempre e roteia as skills pela descrição. Mas exige spec e para em portões a cada fase, o `/build auto` não roda sem spec, e os princípios de cada skill ficam presos nela (tabelas de "rationalizations" e "red flags").

## Norte

O workflow existe para recuperar duas coisas que se perderam com o uso de agentes:

- **Gut feeling**: o humano entra quando quer e quando se interessa, e fica de fora quando não quer.
- **Taste**: o julgamento humano dá a direção, principalmente na hora de evoluir o ambiente e escolher entre alternativas.

O objetivo é somar a intuição e o conhecimento humanos com a escala dos agentes (explorar, escrever código em volume, tocar partes grandes da base) sem perder validação, verificação e corte. A frase da Lauren Tan que resume isso: "build things that only you can build".

## Premissas

São hipóteses do dono do workflow, para o `wayfinder` testar e, se for o caso, derrubar.

1. **IA é engenharia de contexto somada a automação.** O ensaio do Rich Hickey sustenta a segunda metade: um LLM não é uma ferramenta que se empunha, e sim uma automação para a qual se entrega trabalho. O custo é perder o aprendizado que vem de fazer.
2. **Linguagem é o meio da automação.** Se o modelo é de linguagem, a escrita das skills, dos docs e dos artefatos precisa ser bem feita.
3. **Composição torna a escolha trivial.** Com as peças bem definidas, decidir quando e como usar cada uma fica fácil.
4. **A personalização mora na camada de linguagem.** Pessoas técnicas e não técnicas usam o mesmo workflow. Muda só o perfil no `CLAUDE.md` global e o output style, que ficam fora do workflow.
5. **Modelos de fronteira dispensam micromanagement.** O humano define o objetivo e o critério de pronto, e o modelo decide o como. Esse é o argumento do Guide Pt. 2 da Lauren Tan, "The art of supervising someone smarter than you".

## Decisões até aqui

### Escopo e distribuição

- O workflow é feito para o dono. Se outras pessoas usarem, é bônus, e isso não muda o desenho.
- O núcleo é só Markdown e não depende de harness. O Claude Code e o formato de plugin são camadas finas de adaptação. Nenhuma ferramenta específica entra no núcleo.
- Um instalador em forma de wizard ajuda a montar o workflow.

### Integrações são contratos do repo

Toda integração (issue tracker, VCS, CI, mensageria, observabilidade) é um contrato definido no próprio repo, no modelo do `docs/agents/` do Matt. As skills dizem "issue tracker", nunca "Jira" ou "GitHub". O workflow só costura o fluxo com esses contratos.

A mesma regra vale para a verificação: o jeito de rodar e dirigir o app (o equivalente ao `verify-<app>` do pstack) e o **feature map** são artefatos do repo. O workflow exige a prova, e o repo diz como produzi-la.

### Peças compostas, nada enterrado

- Cada workflow é uma skill própria, que se pode chamar direto ou que o modelo puxa pela descrição. Nada de playbooks guardados dentro de um modo.
- Pode existir algo parecido com o `poteto-mode`, mas ele só compõe skills soltas, e o humano pode entrar ou pular qualquer uma delas.

### Princípios sempre valem

- Os princípios valem em qualquer modo e em qualquer etapa.
- O conjunto sai de buscar, comparar e curar: os 24 `principle-*` do pstack, as regras embutidas nas skills do Addy, o Refactoring Guru, o Obey the Testing Goat e outras fontes. Não é a união de tudo.
- Conteúdo de terceiros, como o Refactoring Guru, é reescrito com palavras próprias e cita a fonte.

### Factoring

Factoring é levar os princípios de refactoring para antes do código. O agente desenha antes de implementar (APIs, tipos, onde a mudança encaixa) e já escreve bem na primeira versão. Quando faz sentido, quando o dono deixa ou quando o dono pede, ele faz o prefactor da região que vai tocar. Ou seja, primeiro torna a mudança fácil e depois faz a mudança fácil.

Nenhum dos três workflows tem isso como passo. O `architect` do pstack esboça tipos e assinaturas antes do código, mas não decide se vale refatorar primeiro.

### Design antes de implementar, quando valer a pena

O nível de design é escolhido a cada trabalho:

- **Só implementa**: faz o que foi pedido.
- **Desenha**: lê o terreno, decide sobre o prefactor e esboça a forma, usando o `architect` do pstack e o vocabulário de deep modules do `codebase-design` do Matt.
- **Explora**: protótipos ou arena com vários candidatos, e o dono escolhe.

### Objetivo sempre, spec só quando o leitor está longe

O objetivo e o critério de pronto, que precisa poder passar ou falhar, são sempre obrigatórios. A spec não é um portão de qualidade, e sim uma mensagem para quem não está nesta janela de contexto. O tamanho do artefato escrito cresce com essa distância:

- **Mesma sessão, mudança pequena**: objetivo e critério de pronto no prompt.
- **Intenção ambígua**: entrevista, que produz o objetivo e as decisões, não um PRD.
- **Design incerto**: protótipo ou esboço de tipos no lugar de prosa.
- **Trabalho que atravessa sessões, subagentes ou tickets**: spec gerada a partir do que já existe e descartada depois do merge.

Entrevista e modo autônomo produzem o mesmo artefato: objetivo, critério de pronto, restrições e decisões. Na entrevista, o dono preenche. No modo autônomo, o modelo preenche e o dono revisa.

### Controle por etapa

O dono participa muito das etapas que valoriza e pula as outras, dentro do mesmo trabalho. O controle se escolhe por etapa, não por tarefa.

### Testes e verificação

- **TDD sempre.** O objetivo é travar regressão, e o teste também serve para desenhar pela assinatura.
- **Teste não basta.** O trabalho só está pronto quando roda de verdade, foi exercitado como um usuário exercitaria e deixou evidência. Essa parte vem do pstack.

### Contexto como pilar

A pergunta central é **quando** cada coisa entra no contexto. Trabalho lateral, como polir a escrita durante uma tarefa de código, não deve sujar o contexto de quem está codando. Pode ir para um subagente ou ficar para o fim da tarefa, na própria sessão. Subagentes customizados são uma peça a explorar.

### Escrita

Haverá várias skills de escrita, uma por propósito:

- `writing` (deste repo): boa escrita em geral e os sinais de texto de IA.
- `writing-for-agents` do Matt, copiada como ponto de partida: carga cognitiva, tokens e quando carregar cada coisa.
- Skills para artefatos específicos, como o `pr` do Matt para corpos de PR.

A voz com que o agente fala com o dono fica fora do workflow, no output style e no perfil do dono.

### Handoff

O handoff é uma primitiva solta, que se usa a qualquer momento: passar um pedaço adiante, abrir trabalho em paralelo sem sujar a sessão atual, reproduzir um bug em outra sessão. Ponto de partida: `skills/productivity/handoff` do Matt.

### Evoluir o ambiente

O workflow precisa de um jeito contínuo de melhorar o ambiente em que os agentes trabalham: compartilhar conhecimento refinado entre agentes, corrigir convenções quebradas e melhorar a verificação. As fontes desse conhecimento são as integrações do próprio repo, e quem dá a direção é o taste do dono.

### Evals

As evals garantem que o workflow funciona e é integrado. Não servem para competir em métrica com o pstack nem com ninguém.

## Perguntas em aberto

1. **Padrão de autonomia.** Quando o dono não diz nada, o agente escolhe sozinho o nível de design e avisa, ou pergunta antes? Decidir sozinho é mais rápido e o erro aparece mais tarde. Perguntar é mais seguro e interrompe mais.
2. **Pontos de parada no modo controle.** Em que momentos o dono é chamado? Hipótese do dono: isso emerge da composição, e não precisa ser fixado antes.
3. **Entrada.** Um comando único (um `/go <objetivo>`) ou nenhum, com o modelo puxando as skills pela descrição? O Addy roteia pela descrição e testa o roteamento com evals.
4. **Nomes das etapas.** Um palpite seria objetivo, design, implementação, verificação e entrega. Ainda não está definido.
5. **Vários modelos sem depender de harness.** A arena e o cross-judge do pstack usam modelos de famílias diferentes. Em alguns harnesses o modelo só se escolhe no frontmatter da skill, não na prosa, então como delegar entre modelos sem acoplar?
6. **Como saber que funciona.** Plugin evals do Claude, evals de roteamento ou outra coisa?
7. **Memória e evolução do ambiente.** Como juntar o que o `chief-of-staff` (wiki datada), o `retro`, o `/recall` e o `/reflect` resolvem, usando só integrações que o repo declara?
8. **Ferramentas determinísticas.** Hooks, scripts e CLIs entram no workflow, ou ficam no repo? O pstack chama isso de "Build the Lever".
9. **O que o workflow não é.** Falta listar os não-objetivos, no formato do `.out-of-scope/` do Matt: um arquivo por ideia recusada, com o motivo.

## Pistas de pesquisa

- **Princípios**: comparar os 24 `principle-*` do pstack, as regras embutidas nas skills do Addy (`constraint-driven-development`, `doubt-driven-development`, `code-simplification`), o catálogo de code smells e técnicas do Refactoring Guru e o Obey the Testing Goat. Escolher, fundir e cortar.
- **Factoring**: existe literatura ou prática sobre aplicar refactoring antes da primeira versão? Ponto de partida: "make the change easy, then make the easy change", do Kent Beck.
- **Roteamento por descrição**: como o Addy escreve as descrições e as evals de "não deve disparar" em `evals/`.
- **Plugin evals do Claude Code**: o que existe hoje e se serve para testar um workflow inteiro. Não verificado.
- **Delegação entre modelos**: como cada harness (Claude Code, Cursor, Codex) deixa escolher o modelo de um subagente ou skill.
- **Feature map e skill de verificação**: o `create-verification-skill` do pstack e o exemplo em `poteto/verification-skill-example`.
- **Engenharia de contexto**: estudos e práticas sobre quando carregar o quê e sobre o custo do contexto sujo.
- **Automação e aprendizado**: pesquisa que confirme ou derrube a premissa do Hickey de que delegar a leitura e a escrita impede o aprendizado.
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
| TDD | Matt e Addy | `skills/engineering/tdd`, `skills/test-driven-development` |
| Deep modules | Matt | `skills/engineering/codebase-design` |
| Protótipo | Matt e pstack | `skills/engineering/prototype`, playbook de Prototype |
| Arquitetura antes do código | pstack | `skills/architect` |
| Vários candidatos | pstack | `skills/arena`, `skills/swarm` |
| Princípios soltos | pstack | `skills/principle-*` |
| Verificação e feature map | pstack | `skills/create-verification-skill`, `skills/maintain-verification-skill` |
| Entender o código e a história | pstack | `/teach`, `/how`, `/why`, `/recall` |
| Padrão de qualidade escrito | Addy | `skills/constraint-driven-development` |
| Roteamento e evals | Addy | `skills/using-agent-skills`, `evals/` |
| Mapear trabalho grande | Matt | `skills/engineering/wayfinder` |
| Retro e memória | Matt | `skills/engineering/retro`, `skills/in-progress/chief-of-staff` |
| Não-objetivos | Matt | `.out-of-scope/` |

Os caminhos do pstack são relativos a `pstack/` em `cursor/plugins`, versão 0.15.51. Os do Matt são relativos a `mattpocock/skills`, e os do Addy a `addyosmani/agent-skills`. Os três repos usam licença MIT.

## Riscos conhecidos

- **Roteamento depende das descrições.** Se o modelo puxa as skills pela descrição, uma descrição ruim faz a skill errada disparar ou a certa não disparar. Sem evals, isso não aparece.
- **Manutenção.** Um workflow próprio para de receber as atualizações dos outros três, e o pstack lança versões com frequência.
- **Direitos autorais.** Princípios tirados de sites e livros precisam ser reescritos, não copiados.

## Fontes

- pstack: [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack) e [o guia](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/README.md).
- Lauren Tan: [The Complete Guide to pstack Pt. 1](https://x.com/poteto/article/2094457600259842065), sobre verificação.
- Lauren Tan: [The Complete Guide to pstack Pt. 2](https://x.com/poteto/article/2097732320606507506), sobre pesquisa, protótipo e arquitetura.
- Lauren Tan: ["build things that only you can build"](https://x.com/poteto/status/2132239697800048735).
- Matt Pocock: [mattpocock/skills](https://github.com/mattpocock/skills).
- Addy Osmani: [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills).
- Rich Hickey: ["'AI' is Not a Tool"](https://gist.github.com/richhickey/a2e19ef3f6f69ca0cca617a8a0da2268).
- [Refactoring Guru](https://refactoring.guru/).
- [Obey the Testing Goat](https://www.obeythetestinggoat.com/).
