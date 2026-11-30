# Design system e responsividade

Contrato institucional baseado na [especificação inicial](../src/imports/pasted_text/invest-rs-app-spec.md) e na leitura de [src/index.css](../src/index.css).

## Tokens observados

| Token | Valor | Semântica |
|---|---|---|
| carbon | #3C3C3B | Texto e estrutura |
| green | #009C63 | Sucesso, presença, ação primária |
| magenta | #E60456 | Erro e bloqueio |
| yellow | #F8B51E | Atenção e processamento |
| neutral | #F4F4F1 | Fundo |
| light-green | #E8F4EF | Fundo de sucesso |
| light-magenta | #FCE7EF | Fundo de erro |
| light-yellow | #FFF4D6 | Fundo de atenção |
| carbon-60 / carbon-20 | #7A7A78 / #E2E2DF | Texto secundário e bordas |

Fonte observada: Montserrat via CSS. Gotham e Sixsound foram referências da especificação inicial, não presumir instalação. Status deve usar texto ou ícone junto da cor; foco visível, campos legíveis e ações acessíveis por teclado/toque. Preservar identidade institucional, evitar dashboard genérico.

## Responsividade

Tablet landscape é prioridade da recepção; testar também portrait, desktop, notebook e smartphone. A referência original de dispositivo é Redmi Pad SE 11", 16:10; resolução física não é viewport CSS. Alvos de toque de aproximadamente 48 CSS px são requisito de QA, não medida confirmada. Não depender de hover nem fixar resolução. CSS observado possui ajustes de tabelas roláveis, ações empilhadas, campos 16px em mobile e layouts compactados para recepção.

## QA visual

Conferir busca e check-in com teclado Android aberto, nome/empresa longos, dados ausentes, conexão lenta e listas extensas. Exibir evento, ocupação, busca e início da lista na primeira dobra quando possível. Testar contraste, foco, scroll interno intencional, layout sem corte, mensagens de estado e confirmação de erros. Não declarar conformidade visual apenas por presença dos tokens; nenhum teste visual novo foi executado nesta revisão.
