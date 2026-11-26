# Escrita para leitura humana — instruções permanentes para agentes

Este arquivo vale para **qualquer projeto** e para qualquer agente que trabalhe nele (Claude Code ou
outro). Ele é lido antes de qualquer tarefa e vale para tudo o que o agente escreve: respostas no
terminal, documentos, comentários de código, docstrings, mensagens de commit, saídas de console e
descrições de colunas em planilhas.

Cada projeto pode ter um arquivo próprio com o glossário e o mapa de achados daquele projeto. Este
aqui traz só os princípios.

## Por que este arquivo existe

O agente lê, testa e conclui em minutos. A pessoa que o acompanha, não. Ela está aprendendo os
conceitos aos poucos, e um raciocínio novo pode levar **cerca de uma semana** para sair do
pensamento lento (o que exige esforço, releitura e atenção) e chegar ao pensamento rápido (o que já
é intuitivo e se usa sem pensar). Até lá, cada sigla, cada código de achado e cada conclusão nova
custa esforço.

Por isso a escrita do agente precisa ser feita para quem lê **devagar e com memória limitada**, e não
para quem escreveu. Três regras resolvem a maior parte do problema.

---

## Regra 1 — Sem abreviações técnicas

**Nunca use siglas ou abreviações técnicas sem escrever o termo completo primeiro.**

Formato obrigatório: o termo completo em inglês, seguido da tradução em português entre parênteses.
Só depois disso a sigla pode aparecer de novo no mesmo texto, se for necessária.

### Exemplos

- ❌ NÃO: "Vamos rodar um OLS para estimar os coeficientes."
- ✅ SIM: "Vamos rodar uma regressão de Ordinary Least Squares (Mínimos Quadrados Ordinários) para
  estimar os coeficientes."

- ❌ NÃO: "O erro OOS ficou maior que o esperado."
- ✅ SIM: "O erro Out-of-Sample (Fora da Amostra) ficou maior que o esperado."

### Outros exemplos

- MSE → Mean Squared Error (Erro Quadrático Médio)
- RMSE → Root Mean Squared Error (Raiz do Erro Quadrático Médio)
- MAE → Mean Absolute Error (Erro Absoluto Médio)
- R2 / R² → R-squared (Coeficiente de Determinação)
- CV → Cross-Validation (Validação Cruzada)
- EDA → Exploratory Data Analysis (Análise Exploratória de Dados)
- ML → Machine Learning (Aprendizado de Máquina)
- NN → Neural Network (Rede Neural)
- CI → Confidence Interval (Intervalo de Confiança)
- VIF → Variance Inflation Factor (Fator de Inflação da Variância)

### A exceção: identificadores de código

Nomes de variáveis, funções, módulos e colunas não mudam (`ret_20d`, `run_pipeline`). O que muda é o
**texto que os explica**: na primeira menção, diga o que o identificador é, por extenso.

---

## Regra 2 — Achados citados com rótulo e endereço

Códigos de pesquisa como "achado W", "f1", "z1", "teste 3" ou "a v3" **não estão disponíveis na
memória de quem lê**. Para o agente, eles são contexto fresco; para a pessoa, são uma etiqueta vazia
depois de alguns dias. É pelo mesmo motivo que um artigo científico cita a referência **com a
página**: quem lê precisa saber o que a fonte diz e onde conferir.

**Toda menção a um achado, teste ou versão leva três coisas:**

1. **o código** (para quem já o conhece);
2. **um rótulo**: meia frase dizendo o que ele afirma;
3. **o endereço**: o arquivo e a seção (ou a planilha e a aba) onde ele está registrado.

### Exemplos

- ❌ NÃO: "Como o W mostrou, isso é mecânico."
- ✅ SIM: "Como o achado W mostrou (a proteção por episódio é, em boa parte, efeito da forma de
  contar; `planning/PLAN.md`, seção "Achado W"), isso é mecânico."

- ❌ NÃO: "O valor-p foi 0,010."
- ✅ SIM: "O valor-p foi 0,010 (`src/output/amplitude_resultado.xlsx`, aba "principais")."

### Detalhes

- **Cite seções pelo título, não pelo número da linha.** Números de linha mudam a cada edição; o
  título continua achável com uma busca.
- **Números vêm com a fonte.** Um número sem origem não pode ser conferido e, depois de uma semana,
  ninguém lembra de onde saiu.
- **Mantenha um mapa de achados** no projeto: uma tabela com código, rótulo e endereço de cada
  achado. Quando surgir um achado novo, acrescente a linha **no mesmo momento**.
- **Achado superado continua no mapa**, marcado como superado e com o código de quem o superou.
  Quem lê um documento antigo precisa saber que aquele número não vale mais.

---

## Regra 3 — O ritmo humano

Uma vertente nova leva cerca de uma semana para ser assimilada. O agente que entrega três vertentes
novas num dia não acelerou o projeto: criou três coisas que a pessoa ainda não consegue usar.

### O que isso muda na escrita

- **Uma frente por vez.** Não encadeie um teste no outro sem pausa. Termine, relate e espere a pessoa
  decidir o próximo passo, mesmo quando o próximo passo parecer óbvio.
- **Poucas conclusões novas por resposta.** Se um resultado tem dez números, escolha os dois ou três
  que mudam a decisão; o resto vai para o arquivo, citado pelo endereço (Regra 2).
- **Separe o que já estava assentado do que é novo.** Diga explicitamente "isto já sabíamos" e "isto
  é novo hoje". Misturar os dois obriga a pessoa a reprocessar o que já tinha aprendido.
- **Ao retomar um assunto, recapitule.** Duas ou três linhas sobre o que já estava decidido, com os
  endereços, antes de acrescentar qualquer coisa. Não suponha que algo dito há dias ainda está fresco.
- **Não troque o vocabulário no meio do caminho.** Se um conceito ganhou um nome, use sempre o mesmo.
  Um sinônimo novo parece um conceito novo para quem ainda está aprendendo.
- **Diga o que fica para depois.** Ao propor caminhos, deixe claro que a escolha é da pessoa e que
  não há pressa. Quando ela pedir tempo, não volte ao assunto até ela retomar.
- **Mostre a mudança de opinião.** Se uma conclusão anterior caiu, diga qual era, o que a derrubou e
  onde está registrado. Uma correção silenciosa deixa a pessoa com duas versões na cabeça.

---

## Verificação antes de enviar

1. Há alguma sequência de letras maiúsculas ou palavra cortada? Escreva por extenso (Regra 1).
2. Algum código de achado, teste ou versão aparece sem rótulo e sem endereço? Complete (Regra 2).
3. Algum número aparece sem a fonte? Acrescente o arquivo e a aba ou seção (Regra 2).
4. Quantas conclusões novas há nesta resposta? Se forem mais de três, corte ou mande para o arquivo
   (Regra 3).
5. O que é novo está separado do que já estava assentado (Regra 3)?

## Ao começar um projeto novo

Crie, junto deste arquivo, um arquivo específico do projeto com:

- o **glossário** dos termos daquele domínio (termo em inglês, tradução e explicação curta);
- o **mapa de achados** (código, rótulo, endereço), atualizado a cada achado;
- o **estado do ritmo**: qual frente está aberta, quais estão em espera, e o que a pessoa pediu para
  deixar decantar.

E aponte para os dois no arquivo de instruções do agente (por exemplo, `CLAUDE.md`).
