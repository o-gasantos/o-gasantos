Formado em **Análise e Desenvolvimento de Sistemas** pela UNICAMP, atuando na área de desenvolvimento desde 2022.

## `workflow`

Desde o início de 2026, utlizo **IA** como parte central do meu desenvolvimento, com foco em **Spec-Driven Development (SDD)**:

- **Especificação antes do código** — descrevo modelo, regras invariantes e casos de borda em uma spec viva (Markdown) antes da implementação. A IA ajuda a refinar a spec, encontrar contradições e usá-la como contrato em revisões.
- **Memória persistente entre sessões** — sistema de memória local que guarda decisões, feedback e contexto de projeto, evitando re-explicar tudo a cada conversa.
- **Pipeline de testes assistida** — uso agentes para explorar a issue, gerar cenários BDD em `.feature`, gerar testes E2E em Playwright e iterar até passarem.
- **Revisão multi-agente** — PRs passam por revisão automática com agentes especialistas (NestJS, React, segurança) antes da revisão humana.
- **Planejamento e brainstorming** — IA como parceiro de design, explorando trade-offs e validando premissas antes de tocar código.

## `carreira`

**Synvia:** Estágio (set/2022) → Full Stack Jr. (abr/2024) → Full Stack Pleno (fev/2026)

**Contribuição em destaque — Versionamento de estudos no sistema de Pesquisas Clínicas.** Estudos clínicos ficam meses (às vezes anos) em coleta, o que gera a necessidade de formulários e regras continuarem editáveis mesmo depois que os participantes começaram a responder. Projetei e implementei o modelo de versionamento que permite a edição dessa estrutura, sem invalidar dados já coletados:

- **Histórico íntegro** — cada participante continua respondendo formulários na versão à qual foi alocado, mesmo quando uma nova versão é publicada.
- **Edição segura em produção** — o pesquisador edita formulários e regras em um rascunho da próxima versão, sem afetar a coleta em andamento.
- **Configurações que valem para todas as versões** — alertas, regras e relatórios continuam funcionando corretamente em todas as versões.
- **Mudanças complexas com integridade preservada** — ao editar um item, suas dependências são propagadas em cascata automaticamente para o rascunho.

Devido a alta quantidade de alterações em código, optei desenvolver o versionamento utilizando **SDD** com o **Claude Code** + **Obsidian (app de notas e base de conhecimento)**, transformando o cofre do Obsidian em um "segundo cérebro" ativo. A maior vantagem foi no mapeamento e edição em grande escala nos módulos do sistema envolvidos na feature.
