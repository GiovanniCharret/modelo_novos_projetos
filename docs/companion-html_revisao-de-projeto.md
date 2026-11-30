# Companion HTML — revisão de projeto

Guia da skill `revisao-de-projeto`. Escrito em 30/11/2026, a partir de duas páginas de exemplo que
ficam nesta mesma pasta:

| exemplo | projeto | o que mostra |
|---|---|---|
| `exemplo_charretia_b3.html` | `charretia_previsor_movimentos_b3`, 44 arquivos | **a referência**: todas as partes, com limpeza por dentro e arquitetura |
| `exemplo_robusta.html` | `rebuild_robusta_backtests`, 137 arquivos | um projeto grande: 11 temas, muito arquivo para apagar; a arquitetura ainda era proposta |

Este guia vai além dos exemplos em três pontos, marcados com **(novo)**: perguntas separadas das
notas, aprovação por parte e botões na parte 6. Na dúvida, vale o guia.

As regras gerais de todo companion estão em `docs/COMPANION_HTML.md`, e as de escrita, em
`docs/escrita_para_leitura_humana.md`, os dois no repositório `modelo_novos_projetos`.

---

## 1. Para que serve

Ler tudo o que um projeto acumula leva semanas. A skill varre o projeto e devolve **uma página só**,
em que o humano:

1. vê o que existe e quem depende de quem;
2. decide, arquivo por arquivo, o que fica e o que sai;
3. decide o que limpar dentro do que ficou;
4. faz perguntas e deixa notas;
5. copia um bloco de texto do rodapé e cola no chat.

**Quando rodar:** ao fim de uma fase, antes de publicar, ou quando o projeto parecer bagunçado.

**A skill não altera o projeto.** A varredura só lê. Nada é apagado antes de o humano colar a
resposta, e mesmo então o Claude confirma a lista final (seção 8).

## 2. O que o programa extrai e o que o Claude julga

A página precisa deixar clara a diferença, porque o humano confia de modo diferente em cada um.

| o programa extrai (fato) | o Claude julga (sugestão) |
|---|---|
| lista de arquivos do git, data do último commit, tamanho | a que tema o arquivo pertence |
| imports, testes, leituras, execuções e citações | a descrição de uma linha |
| bibliotecas de cada arquivo e versões | manter ou apagar, fazer ou deixar |
| função, constante, import e regra de estilo sem uso | se um texto envelheceu |
| igualdade entre um arquivo e a sua cópia em outro projeto | em que camada o módulo mora |

Nunca sugira apagar pelo nome do arquivo. No ROBUSTA, três módulos com nome de linha abandonada eram
usados pela tela no ar. Quem decide é a ligação medida.

---

## 3. As sete partes da página

A página tem uma **visão geral** e **seis partes numeradas**: sete blocos, nesta ordem, mais o
cabeçalho e o rodapé.

| bloco | título | pergunta que responde |
|---|---|---|
| cabeçalho | o nome da revisão | onde estou e o que já decidi? |
| visão geral | Os N temas | o que existe, em um olhar? |
| parte 1 | O mapa: quem depende de quem | o que quebra se eu apagar isto? |
| parte 2 | A decisão, tema por tema | o que fica e o que sai? |
| parte 3 | A limpeza dentro dos arquivos | o que envelheceu dentro do que fica? |
| parte 4 | Dados de negócio guardados nos arquivos | onde moram os dados que não são código? |
| parte 5 | As bibliotecas, arquivo por arquivo | do que o projeto depende, e o que sobra? |
| parte 6 | O Clean Architecture (arquitetura limpa) | o que fica está no lugar certo? |
| rodapé | Resposta para colar no chat | o que eu respondo ao Claude? |

A ordem importa: primeiro o que sai, depois a limpeza do que fica, por último a arquitetura. Assim
ninguém gasta atenção com a arquitetura de algo que vai ser apagado.

**Numeração espelhada:** o número da parte, do tema e do ponto é o mesmo na página e na resposta
copiada. O humano pode debater por número ("tema 3", "ponto 8 da parte 3").

### Cabeçalho

| campo | como deve ser |
|---|---|
| linha de origem | nome do projeto, commit lido e data da varredura |
| título | o nome da revisão, com o projeto: "O que há para limpar no CharretIA B3" |
| resumo | duas ou três frases com a conclusão principal, incluindo o que está saudável |
| como ler | o que foi extraído do código, o que é sugestão, e que "apagar" tira do repositório mas o histórico do git guarda |
| índice | seis links, um por linha, no formato `Parte 1 - O mapa: quem depende de quem`; cada um pula para a parte |
| placar | total de arquivos e ligações; quantos manter, apagar e sem decisão; quantas quebras e perguntas. Muda a cada clique |

### Visão geral — Os N temas

Um cartão por tema. Clicar abre o tema na parte 2.

| campo do cartão | como deve ser |
|---|---|
| número e nome | os mesmos da parte 2 e do mapa |
| tamanho | quantidade de arquivos e peso em KB |
| sugestão | "sugiro apagar N" |
| barra | verde para manter, vermelho para apagar, cinza para o que falta |
| situação | "3 manter · 2 apagar · 4 sem decisão", e as quebras, se houver |

### Parte 1 — O mapa: quem depende de quem

Um desenho com todos os arquivos. Cada coluna é um tema; cada retângulo, um arquivo; cada linha, uma
ligação.

| ligação | significado | apagar o alvo quebra? |
|---|---|---|
| importa | um código importa o outro | sim |
| testa | o teste cobre o módulo | sim |
| lê ou usa | o código abre o arquivo, ou a página usa o estilo | sim |
| roda | a automação executa o arquivo | sim |
| especifica | um reproduz o comportamento do outro | não |
| é cópia de | mesmo conteúdo em outro formato | não |
| cita | o nome aparece no texto | não; começa desligada, porque são muitas |

| campo | como deve ser |
|---|---|
| filtros | uma caixa por tipo de ligação, com a contagem |
| coluna | número, nome em até duas linhas, quantidade de arquivos e sugestão |
| arquivo | verde se mantido, vermelho se apagado; passar o mouse acende as ligações, clicar fixa |
| ficha do arquivo | descrição, sugestão, decisão, bibliotecas; de quem depende; quem o usa; onde é citado; botão para a linha na parte 2 |
| ficha do tema | com quantas ligações depende de cada outro tema, e o inverso |
| o que as suas decisões quebram | lista as quebras de código e, à parte, os textos que ficariam apontando para arquivo apagado |

**Quebra** é: o alvo está marcado para apagar, quem depende dele não está, e a ligação é do tipo que
quebra. No mapa, a linha fica vermelha e grossa.

### Parte 2 — A decisão, tema por tema

Um bloco que abre e fecha por tema.

| campo do tema | como deve ser |
|---|---|
| número, nome e progresso | os mesmos da visão geral |
| resumo | o que o tema reúne, em uma ou duas frases |
| atenção | só quando há risco ou regra do projeto ("esta pasta nunca se edita") |
| ações do tema inteiro | aceitar sugestões (dizendo quantas), manter todos, apagar todos, limpar |
| pergunta do tema | caixa de texto **(novo: separada do comentário)** |
| comentário do tema | caixa de texto livre |

| campo do arquivo | como deve ser |
|---|---|
| arquivo | caminho completo |
| commit | dia e mês da última mudança |
| KB | tamanho, com uma casa decimal |
| o que é | uma linha. Se a sugestão é apagar, o motivo vai aqui |
| importado ou rodado por | os arquivos que dependem dele, sem os testes |
| sugiro | `manter` ou `apagar`, nunca um terceiro estado |
| decisão | botões Manter e Apagar; clicar de novo desmarca |
| pergunta | caixa curta **(novo)** |
| nota | caixa curta, opcional |

Decisão diferente da sugestão pinta a linha e aparece na resposta como "contra a sugestão".
"Arquivar" e "juntar" não existem como estado: foram testados e atrapalhavam. Cópia vira `apagar`,
com o motivo "cópia do arquivo tal".

### Parte 3 — A limpeza dentro dos arquivos

O arquivo fica, mas algo dentro dele envelheceu.

| campo do ponto | como deve ser |
|---|---|
| número | sequencial; é o mesmo na resposta |
| tipo | um da lista abaixo |
| onde | arquivo e, quando couber, a linha: `publicacao.py:30` |
| o que é | o fato, desde quando e a consequência, em até três frases |
| sugiro | `fazer` ou `deixar`; "deixar" também se justifica |
| decisão | botões Fazer e Deixar |
| pergunta **(novo)** e nota | caixas curtas |

| tipo | o que é | ordem |
|---|---|---|
| aparece para o usuário | texto falso que quem usa o produto lê | 1 |
| risco | algo que pode se perder ou falhar | 2 |
| promessa vazia | o documento promete o que o código não faz mais | 3 |
| sem uso | função, constante, import ou estilo que ninguém chama | 4 |
| quase sem uso | é lido, mas o resultado é sobrescrito | 5 |
| texto antigo | comentário ou documento que descreve o que já saiu | 6 |
| fora do git | sobras na máquina, que o repositório não guarda | 7 |

Nos exemplos, os pontos ainda não seguem essa ordem.

### Parte 4 — Dados de negócio guardados nos arquivos

Dado de negócio é informação do assunto, ou decisão de pesquisa, que mora num arquivo e não é código:
listas, parâmetros travados, resultados, tabelas.

| campo | como deve ser |
|---|---|
| onde | o arquivo, ou "fora do repositório" |
| o que guarda | com quantidades: "98 papéis em 9 janelas" |
| forma | planilha, csv, constante, texto |
| quem usa | os arquivos que leem; "nenhum código" é um achado |
| observação | data, origem, risco, se é cópia de outro lugar |
| sua decisão | repete, ao vivo, a decisão da parte 2 |
| pergunta **(novo)** | caixa curta |

Se não houver nenhum dado, a parte continua na página e diz isso.

### Parte 5 — As bibliotecas, arquivo por arquivo

Serve também de aprendizado sobre o projeto.

| campo | como deve ser |
|---|---|
| biblioteca | o nome com que se instala |
| versão | a travada; "sem versão" é um achado |
| para que serve | neste projeto, e não em geral |
| importada por | quantidade, com a lista escondida num "abrir" |
| com as suas decisões | "em uso", "fica sem uso" ou "já sem uso"; muda a cada clique |
| pergunta **(novo)** | caixa curta |

Abaixo da tabela, dois textos fixos:

- o que está travado, o que sobra e o que chega só como dependência de outra;
- a resposta, para este projeto, a **"se apagarmos um roteiro e a biblioteca dele, perdemos o
  histórico de execução?"**: o código e as versões ficam no git; as saídas geradas, só se estiverem
  versionadas; e refazer pode falhar por causa de fontes externas.

### Parte 6 — O Clean Architecture (arquitetura limpa)

A regra: o código de fora pode conhecer o de dentro; o de dentro não conhece o de fora. Analise só o
que tende a ficar.

| campo | como deve ser |
|---|---|
| camadas | de fora para dentro, com os módulos de cada uma. Ponto de partida: Execução, Telas, Entrada e saída, Regra; adapte os nomes ao projeto |
| quem importa quem | tabela com a contagem de ligações entre camadas; verde aponta para dentro, vermelho aponta para fora |
| veredito | uma frase: quantas ligações apontam para fora |
| pontos contra | ponto, onde, consequência e o passo menor que resolve |
| sugiro e decisão **(novo)** | `fazer` ou `deixar`, com os mesmos botões da parte 3 |
| pergunta e nota **(novo)** | caixas curtas |
| recomendação | quais pontos valem agora e quais podem esperar |

Quatro perguntas guiam a busca:

1. a dependência aponta para dentro?
2. cada arquivo tem um papel só?
3. alguém usa a parte interna do outro?
4. onde moram os endereços de fora?

---

## 4. Os temas

O tema junta arquivos **sobre os quais se decide junto**. Não é a pasta: a mesma pasta pode ter
arquivos vivos e superados. De 5 a 12 temas; todo arquivo pertence a um, e só um.

### Temas genéricos, para começar

| tema | o que entra | sugestão usual |
|---|---|---|
| o código em produção | o que está no ar e tudo de que depende, com os testes | manter |
| o núcleo copiado | cópias de outro projeto; conferir se divergiram | manter |
| dados de entrada | o que o código lê | manter; apagar o que ninguém lê |
| moldes e aparência | moldes de página e estilos | manter; limpar por dentro |
| testes | quando não seguem junto do módulo | manter |
| documentos-guia | o que orienta o trabalho hoje | manter |
| publicação e ambiente | automação, dependências, configuração | manter |
| linha de pesquisa encerrada | código cujo veredito já está registrado | apagar, se o registro basta |
| desenhos e revisões datados | planos e críticas já usados | manter a fonte, apagar a cópia de leitura |
| planos encerrados | documentos de fases que terminaram | apagar |
| versão anterior arquivada | o sistema que este substituiu | conforme a regra do projeto |
| material de outro projeto | o que veio parar aqui por engano | apagar, depois de conferir a origem |
| exemplos e galerias | modelos copiados da internet | apagar ou levar para o repositório base |
| notas pessoais | estudos do humano | manter; a decisão é dele |
| avulsos da raiz | arquivos soltos | caso a caso |

### Os 11 temas do ROBUSTA

| nº | tema | arquivos |
|---|---|---|
| 1 | O código das telas no ar (v3 e v4) | 25 |
| 2 | A linha dos mínimos quadrados, de agosto | 12 |
| 3 | A proteção por episódio, fora da tela | 5 |
| 4 | Os documentos-guia | 8 |
| 5 | Desenho e revisão crítica de agosto | 4 |
| 6 | Planos encerrados do rebuild nº 1 | 9 |
| 7 | O rebuild nº 1, arquivado | 41 |
| 8 | Páginas de outra pesquisa | 5 |
| 9 | Galeria de exemplos de HTML | 21 |
| 10 | Notas pessoais | 2 |
| 11 | Configuração e avulsos da raiz | 5 |

### Os 7 temas do CharretIA B3

| nº | tema | arquivos |
|---|---|---|
| 1 | Os geradores das telas | 7 |
| 2 | O núcleo copiado do laboratório | 7 |
| 3 | O que vem medido do laboratório | 11 |
| 4 | Moldes e estilos | 6 |
| 5 | Os testes | 7 |
| 6 | Os documentos-guia | 2 |
| 7 | Publicação e ambiente | 4 |

---

## 5. Perguntas, aprovações e notas

São três coisas diferentes, com campos diferentes.

| controle | o que quer dizer | o que o Claude faz ao receber |
|---|---|---|
| **decisão** (Manter, Apagar, Fazer, Deixar) | ordem sobre aquele item | executa, depois de confirmar a lista |
| **pergunta** **(novo)** | "responda antes de mexer nisto" | responde primeiro; o item fica parado |
| **nota** | instrução ou lembrete que acompanha o item | segue a nota ao executar |
| **comentário do tema** | fala sobre o conjunto | leva em conta no tema inteiro |
| **aprovação da parte** **(novo)** | Aprovar a leitura ou Pedir revisão, ao fim das partes 1 a 6, com uma caixa | se pediu revisão, corrige a parte e gera nova rodada |

### Precedência

1. **Pergunta vence decisão.** Item marcado para apagar e com pergunta não é apagado até a resposta.
2. **Decisão do arquivo vence ação do tema**, se foi marcada depois. Vale sempre o último clique.
3. **"Apagar" na parte 2 vence "Fazer" nas partes 3 e 6**: não se limpa o que vai sair. A página avisa.
4. **Nota não é decisão.** Item só com nota conta como "sem decisão", e a nota vai na resposta.
5. **Pedir revisão da parte não anula as decisões dela**, mas o Claude só executa depois da revisão.
6. **Sem marca não é rejeição.** É "não cheguei lá", e a resposta conta quantos faltam.

### Estado derivado

Escrever numa caixa de pergunta já põe o item em "pergunta aberta"; apagar o texto o tira. Não há
botão "quero perguntar". Para decidir, dois botões que se excluem; clicar no botão aceso desmarca.

## 6. O rodapé

Barra fixa embaixo, em todas as partes, com três peças: o rótulo "resposta para colar no chat", o
botão **Copiar resposta** e o texto montado ao vivo. Se o navegador não deixar copiar, o botão
seleciona o texto e diz "selecionado; use Ctrl+C". A página reserva espaço embaixo para a barra não
cobrir o fim.

O texto é puro, entendido sem a página, e tem esta ordem:

```
Revisão de projeto · charretia_previsor_movimentos_b3 · rodada 1 (29/11/2026, commit 53da354)
Apagar = tirar do repositório; o histórico do git guarda.

PERGUNTAS (2) — responder antes de mexer:
   parte 2, tema 3, lista_tickers_liquidos.xlsx: a publicação usa em algum lugar?
   parte 6, ponto 1: quanto trabalho seria?

Parte 2, a decisão
3. O que vem medido do laboratório — 10 manter, 1 apagar, 0 sem decisão
   apagar: lista_tickers_liquidos.xlsx
   contra a sugestão: (nenhuma)
   nota em estudo/setores_cortes.csv: reexportar em dezembro
   comentário do tema: ...

Parte 3, limpeza dentro dos arquivos — fazer (2):
   1. publicacao.py:30 [aparece para o usuário]
   4. estilo.css [sem uso] — nota: conferir no celular
Parte 3, limpeza dentro dos arquivos — deixar (1):
   7. publicacao.py e saida/estado.json [sem uso]

Parte 6, arquitetura — deixar (1):
   1. Não há camada do meio

Aprovações: partes 1, 2, 3 e 5 aprovadas; parte 6 com pedido de revisão; parte 4 sem marca
QUEBRAS DE CÓDIGO (0)
Referências no texto que ficam apontando para apagados: 1, em README.md
Bibliotecas que ficam sem uso: nenhuma
(33 de 44 arquivos, 12 de 15 pontos de limpeza e 4 de 5 pontos de arquitetura sem decisão)
```

Tema sem nada marcado não aparece. A última linha, com o que falta, aparece sempre.

---

## 7. Como gerar a página

1. **Levantar os arquivos** com `git ls-files`, data do último commit e tamanho. À parte, o que o git
   ignora e ocupa espaço.
2. **Ler os documentos-guia** (`CLAUDE.md`, `README.md`, `PLAN.md`): deles saem as regras do projeto
   e o que está em produção.
3. **Extrair as ligações** lendo a estrutura do código (em Python, o módulo `ast`), e não por busca
   de palavra. Incluir a automação e os estilos ligados às páginas.
4. **Procurar o que não tem uso**: definição, import, estilo, marcador, arquivo que ninguém abre.
5. **Comparar cópias** com a origem, se houver projeto irmão.
6. **Rodar os testes**, sem gravar nada, e registrar o resultado.
7. **Julgar**: temas, descrições, sugestões, pontos de limpeza e de arquitetura. Conferir no código
   cada ponto antes de escrever.
8. **Montar a página** a partir do exemplo de referência, trocando os dados e os textos.
9. **Validar** (abaixo) e entregar.

### Requisitos técnicos

- **Um arquivo só**, com estilo e código dentro, que abre com duplo clique. Começa com
  `<!doctype html>`, declara `charset` UTF-8 e tem alternativa local para as fontes.
- **Nada é enviado para fora.** As marcações ficam no navegador (`localStorage`).
- **Chave de gravação própria por projeto e com versão**:
  `companion-revisao-<projeto>-v1`. Mudou o formato, sobe a versão. Repetir a chave mistura projetos.
- **As marcações são guardadas pelo caminho do arquivo ou por um código fixo do ponto**, nunca pela
  posição na lista: um ponto novo no meio embaralharia as decisões. (O exemplo do CharretIA ainda
  usa a posição na parte 3.)
- **Tema claro e escuro**, funciona no celular, tabelas largas rolam na própria moldura.
- **Nunca sobrescrever** uma página de revisão anterior: cada projeto tem o seu arquivo, e cada
  rodada, o seu número.

### Validação antes de entregar

Abrir num navegador de verdade (o Chrome sem janela serve), clicar e comparar o texto final. Dizer
quantas conferências rodaram. No mínimo:

- [ ] cada link do índice tem um destino, e um só;
- [ ] a soma dos arquivos por tema é o total do git;
- [ ] cada arquivo e cada ponto tem decisão, pergunta e nota;
- [ ] aceitar todas as sugestões dá zero quebra de código;
- [ ] marcar para apagar um arquivo central acusa quebra, e desmarcar a desfaz;
- [ ] pergunta, nota, decisão e "contra a sugestão" aparecem na resposta;
- [ ] a contagem do que falta bate;
- [ ] recarregar a página mantém as marcações;
- [ ] o botão de copiar funciona, e a alternativa também;
- [ ] não há rolagem lateral, nem no celular;
- [ ] o projeto varrido não mudou (`git status` igual ao de antes).

### Armadilhas já encontradas

| armadilha | como evitar |
|---|---|
| nomes repetidos (`config.py`, `__init__.py`) geram citação falsa | só contar com o caminho inteiro |
| classe de estilo com nome comum ("papel", "estado") parece usada | procurar em `class=`, e conferir as montadas por código |
| `openpyxl` não é importada, mas o pandas a usa | detectar pela gravação de planilha |
| classe de teste parece sem uso | o programa de testes a encontra pelo nome; ignorar |
| página sem `charset` abre com acentos quebrados | declarar sempre |
| só conferir a sintaxe e dizer que está testado | clicar num navegador, ou dizer que não clicou |

---

## 8. Depois que o humano cola a resposta

1. **Responder às perguntas** primeiro, uma a uma, pelo endereço.
2. **Corrigir as partes com pedido de revisão** e entregar nova rodada, se houver.
3. **Repetir a lista final** do que será apagado e mudado, com as quebras e referências, e esperar o
   sim.
4. **Trabalhar numa branch**, nunca na principal. Um commit para os arquivos apagados e outro para a
   limpeza por dentro, para poder desfazer um sem o outro.
5. **Corrigir as referências** que ficaram apontando para arquivo apagado.
6. **Rodar os testes** e relatar o resultado como saiu.
7. **Registrar no documento-guia** (`PLAN.md`): data, commit, arquivos apagados e bibliotecas que
   saíram. É o que faz "como refazer aquilo" virar uma linha.
8. **Não enviar ao GitHub** sem pedido.

## 9. O que a skill não faz

- não apaga, move nem edita nada durante a varredura;
- não julga se o resultado de uma pesquisa está certo;
- não procura defeitos de código: para isso existe a revisão de código;
- não sugere reescrever o que funciona: em arquitetura, oferece o passo menor e diz quando esperar.
