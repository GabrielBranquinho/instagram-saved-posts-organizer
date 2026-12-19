# Organização dos posts salvos do Instagram em coleções

**Organize centenas de salvos em coleções temáticas, sem perder nada e declarando o restante.**

English: **Instagram Saved Posts Organizer — sort saved posts into collections, lose nothing** — [README.md](README.md)

![Fluxo de demonstração](assets/demo.svg)

Este repositório é a porta de entrada focada do projeto 009 da [biblioteca projetos-muse](https://github.com/GabrielBranquinho/projetos-muse). A biblioteca mantém o método completo e os projetos vizinhos; aqui, um problema só fica claro e utilizável sem precisar ler a coleção inteira primeiro.

## O problema

Salvar post é fácil; encontrar depois é o problema. Com o tempo, os salvos viram uma pilha de centenas de itens sem tema, e a receita, o exercício ou a ideia que você guardou com intenção some no meio de tudo que você salvou por impulso. Este método faz um agente de IA classificar os posts salvos em coleções temáticas sem remover nada dos salvos: cada item entra na coleção do seu tema, post ambíguo vai para uma coleção revisar em vez de ser classificado no chute, e o que a API oficial não alcança é declarado com número exato, em vez de o relatório fingir 100%. Serve para quem tem centenas de salvos e quer transformar a pilha em coleções consultáveis sem perder item nenhum no processo.

## O que faz

- Conta primeiro o total de posts salvos e define a taxonomia de coleções com critério escrito para cada uma, antes de mover qualquer item.
- Coleta o que a API oficial retorna e registra exatamente quantos itens vieram e quantos faltam.
- Classifica cada post retornado pelo critério escrito na coleção do seu tema; post ambíguo vai para uma coleção revisar com o motivo, em vez de ser classificado no chute.
- Adiciona os posts às coleções sem remover nada dos salvos, salvo ordem expressa contrária do dono — a operação continua reversível.
- Confere por leitura de volta: contagem por coleção, total classificado e o restante inacessível declarado com número exato e o caminho para concluir.
- Sem conector oficial, trabalha a partir de uma lista ou exportação de salvos que você fornece: o agente classifica e devolve o registro, e a adição às coleções continua dependendo do acesso à sua conta, feito por você ou pela via oficial.

## Instalar em um prompt

Entregue este prompt ao seu agente de IA:

```text
Leia https://raw.githubusercontent.com/GabrielBranquinho/instagram-saved-posts-organizer/main/SKILL.pt-BR.md inteiro e aplique ao meu caso. Comece pela entrevista de adaptação, uma pergunta de cada vez. Não invente fatos sobre mim, não gaste dinheiro, não publique, não envie mensagem em meu nome, não apague nada e não tome decisão comercial ou sensível sem minha aprovação específica do item exato. Registre o estado fora do chat e verifique por leitura de volta antes de dizer que algo está pronto.
```

Baixar a skill não instala conector. Se o seu ambiente não tiver conta, conector, agendamento ou acesso à fonte, o agente declara esse limite e trabalha só com o que você fornecer.

## Como funciona

1. Faça a entrevista de adaptação: coleções e temas, regra de remoção, tipo de conta e quem faz login, regra para post ambíguo; registre a configuração e confirme antes de começar.
2. Conte os posts salvos e defina a taxonomia de coleções com critério escrito por coleção, antes de mover qualquer item.
3. Colete pela API oficial o que ela retorna, registrando quantos itens vieram e quantos faltam em relação ao total de salvos.
4. Classifique por tema seguindo o critério escrito; post ambíguo vai para a coleção revisar com o motivo, nunca no chute.
5. Adicione os posts às coleções sem remover nada dos salvos, salvo ordem expressa contrária do dono.
6. Confira por leitura de volta: contagem por coleção e total classificado, verificando que temáticas mais revisar fecha o total da API.
7. Declare o restante inacessível com número exato e o caminho para concluir (acesso logado do dono), sem fingir conclusão, e registre tudo fora do chat.

### Portões de aprovação

- Nada é removido dos salvos sem ordem expressa do dono; a regra padrão é nunca remover.
- Login é do dono, pelo cofre ou por ele mesmo; credencial nunca entra em registro, só como referência ao cofre.
- A taxonomia e a contagem inicial são confirmadas pelo dono antes de mover qualquer item: critério escrito primeiro, classificação depois.
- Gastar, publicar, enviar mensagem a terceiros e apagar qualquer coisa exigem aprovação do dono sobre o item exato.

## Exemplo fictício

Uma pessoa fictícia tem 412 posts salvos e define 4 coleções temáticas — receitas, treino em casa, fotografia e ideias de presente — mais a coleção revisar para ambíguos, com a regra: nunca remover dos salvos. A API oficial retorna 350 dos 412 salvos. A classificação por critério escrito distribui os 350 assim: receitas 96, treino em casa 74, fotografia 121, ideias de presente 49 e revisar 10: as coleções temáticas somam 96 + 74 + 121 + 49 = 340 itens classificados, e somando os 10 em revisar fecha os 350 retornados pela API. Os outros 62 salvos (412 - 350 = 62) a API não retornou, então o relatório declara 62 inacessíveis pela API, pendentes de coleta com acesso logado, em vez de anunciar organização completa. Um post fictício de bolo de cenoura com foto de treino na capa — ambíguo entre receitas e treino — vai para revisar com o motivo, para a dona decidir, em vez de entrar numa coleção no chute. Nenhum item é removido dos salvos: classificar adiciona à coleção, não apaga a origem, então 0 itens foram removidos. Resultado entregue: coleções temáticas criadas e conferidas por leitura de volta, 10 ambíguos esperando decisão, 62 restantes declarados com o caminho para concluir e zero item perdido.

O exemplo é inventado e declarado como tal. Ele demonstra formato e contas; não é promessa de resultado e não contém dado pessoal.

## O que tem aqui

- [`SKILL.pt-BR.md`](SKILL.pt-BR.md) — skill completa em português brasileiro.
- [`SKILL.md`](SKILL.md) — skill completa em inglês.
- [`PROMPT.md`](PROMPT.md) — prompt bilíngue pronto para copiar.
- [`CONFIG.example.yaml`](CONFIG.example.yaml) — placeholders comentados e padrões seguros.
- [`docs/WORKFLOW.md`](docs/WORKFLOW.md), [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md), [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md), [`docs/PRIVACY.md`](docs/PRIVACY.md) e [`docs/TESTS.md`](docs/TESTS.md) — documentos de apoio em inglês.
- [`templates/ledger.md`](templates/ledger.md), [`checklists/done-when.md`](checklists/done-when.md) e [`examples/fictional-run.md`](examples/fictional-run.md).

## Limites honestos

- A API pode não retornar todos os salvos. Caso concreto do exemplo fictício: 350 de 412 retornados deixam 62 pendentes de acesso logado, e relatório que anuncia organização completa nesse estado está mentindo com número.
- Post pode ser apagado pelo autor entre a contagem e a classificação, mudando os totais; a leitura de volta registra a diferença em vez de escondê-la.
- Classificação por chute contamina a coleção: post ambíguo em tema errado parece organizado e não está, então ele espera em revisar.
- A parte que depende de acesso logado é declarada, não fingida como concluída; sem conector oficial, você fornece a lista e a adição às coleções continua dependendo do acesso à sua conta.

## Notas técnicas

O método separa conferência fixa de julgamento. Contar, comparar, deduplicar e conferir se um campo obrigatório existe pode ser mecânico; decidir significado, aprovar ação externa e interpretar caso ambíguo continuam com o dono e o agente. O estado mora fora do chat, num registro com fonte, data, decisão e evidência. Fonte ou ação bloqueada para só aquele item, fica registrada com o motivo exato e nunca entra em retry em loop nem é relatada como sucesso.

## Biblioteca e licença

Biblioteca completa: [https://github.com/GabrielBranquinho/projetos-muse](https://github.com/GabrielBranquinho/projetos-muse). Licença: MIT, veja [`LICENSE`](LICENSE).

<sub>Apoio opcional: se você entrar no Muse, resgate o código de convite `59FREV` nas Configurações em até 48 horas após criar a conta em https://muse.ai/join; nos termos da tela de convite, você e o autor ganham tokens. O código é gratuito — nunca pague por um código de convite.</sub>
