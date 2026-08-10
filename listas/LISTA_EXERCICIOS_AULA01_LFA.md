**#** **Lista de Exercícios — Aula 01**
**##** **Linguagens Formais e Autômatos**
****Tema:**** sintaxe, semântica e análise de código
****Professor:**** Murillo Edson de Carvalho Souza
****Aluno(a):**** Filipe de Campos Duarte
****Turma:**** ENGCDM3B-MDC078-20262 ****Data:**** 09/08/2026
---
**##** **Objetivos**
Ao concluir esta lista, você deverá ser capaz de:
**-** diferenciar sintaxe e semântica;
**-** reconhecer problemas de escrita, concordância e ordenação;
**-** classificar erros básicos em trechos de código;
**-** explicar como o contexto altera o significado;
**-** distinguir um erro detectado pelo compilador de um erro lógico;
**-** ordenar as etapas iniciais do processamento realizado por um compilador.
**##** **Orientações**
**1.** Leia cada enunciado com atenção.
**2.** Não apresente apenas a classificação: escreva uma justificativa curta.
**3.** Nos exemplos de programação, considere a seguinte pseudolinguagem:
**-** `inteiro`, `real` e `lógico` representam tipos;
**-** `:=` é o operador de atribuição;
**-** variáveis precisam ser declaradas antes do uso;
**-** a forma condicional é `se condição então comando`.
**4.** Quando mais de uma classificação for defensável, indique o critério utilizado.
*>* ****Nota conceitual:**** *na língua natural, um problema como “vou corre” é mais precisamente um erro gramatical ou de forma verbal. Na análise de compiladores,* ****erro léxico**** *possui um sentido técnico: ocorre quando uma sequência de caracteres não pode ser reconhecida como um token válido.*
---
**##** **Exercício 1 — Classificação em linguagem natural**
Classifique cada sentença utilizando uma das categorias:
**-** ****A — Adequada:**** construção sintaticamente adequada no português usual;
**-** ****B — Problema sintático:**** problema de ordem, concordância ou estrutura;
**-** ****C — Problema de formação/escrita:**** palavra escrita ou flexionada de forma inadequada para o contexto.
| Item | Sentença | Classificação | Justificativa |
|---:|---|:---:|---|
| 1 | “As flores são belas.” | A | A frase possui concordância e estrutura adequadas. |
| 2 | “As flores é bela.” | B | Há problema de concordância entre o sujeito no plural e o verbo e adjetivo no singular. |
| 3 | “Vou corre hoje no parque.” | C | O verbo está flexionado inadequadamente; o correto é “vou correr”. |
| 4 | “Água bebeu José.” | B | A ordem dos elementos é incomum no português usual. |
| 5 | “O aluno acabou a prova.” | A | A frase possui estrutura e concordância adequadas. |
**###** **Questões complementares**
**1.** A sentença do item 4 é impossível em português ou apenas incomum na ordem mais frequente? Explique.
****Resposta:****
A sentença não é impossível em português, mas apresenta uma ordem incomum. Ela pode ocorrer em contextos estilísticos ou literários, porém a ordem mais frequente no português usual seria “José bebeu água”.
**2.** Reescreva todas as sentenças problemáticas de maneira adequada ao português usual.
****Resposta:****
“As flores são belas.”; “Vou correr hoje no parque.”; “José bebeu água.”
---
**##** **Exercício 2 — Sintaxe e semântica na programação**
Analise os trechos abaixo. Classifique o problema predominante como:
**-** ****S — Sintático:**** a estrutura não segue a gramática da pseudolinguagem;
**-** ****M — Semântico:**** a estrutura pode ser reconhecida, mas seus elementos não são válidos ou compatíveis;
**-** ****V — Válido:**** não há erro considerando apenas as regras fornecidas.
*> Alguns compiladores podem classificar determinadas situações em fases diferentes. Considere as regras da pseudolinguagem apresentadas no início da lista.*
**###** **Item 1**
```text
45 := a;
```
Classificação: S
Justificativa:
A atribuição exige uma variável como destino, mas `45` é um valor literal e não pode receber uma atribuição.
**###** **Item 2**
```text
então (a < 10) se;
```
Classificação: S
Justificativa:
A estrutura não segue a forma condicional definida pela pseudolinguagem, que deve ser `se condição então comando`.
**###** **Item 3**
```text
inteiro soma;
soma := 4.5;
```
Classificação: M
Justificativa:
A variável `soma` foi declarada como inteira, mas está recebendo o valor real `4.5`, causando incompatibilidade de tipos.
**###** **Item 4**
```text
media := 10.0;
```
Considere que `media` não foi declarada anteriormente.
Classificação: M
Justificativa:
A estrutura da atribuição é válida, porém a variável `media` não foi declarada antes do uso, contrariando as regras da pseudolinguagem.
**###** **Item 5**
```text
real media;
media := 10.0;
```
Classificação: V
Justificativa:
A variável `media` foi declarada como real antes do uso e recebe um valor compatível com seu tipo.
**###** **Item 6**
```text
se a < 10 então
a := a + 1;
```
Considere que `a` foi declarada como inteira.
Classificação: V
Justificativa:
A condição segue a estrutura definida e a variável `a` foi declarada como inteira, sendo utilizada de forma compatível com seu tipo.
---
**##** **Exercício 3 — Ambiguidade e contexto**
Explique a classe gramatical e o significado da palavra destacada em cada frase.
**###** **Caso A — “caminho”**
**1.** “Eu ****caminho**** todos os dias.”
**2.** “O ****caminho**** é longo.”
****Explicação:****
Na primeira frase, “caminho” é um verbo, sendo a forma do verbo “caminhar” na primeira pessoa do presente. Na segunda frase, “caminho” é um substantivo e representa uma via, trajeto ou percurso. O contexto permite determinar seu significado.
**###** **Caso B — “colher”**
**1.** “Vou ****colher**** flores.”
**2.** “A ****colher**** caiu no chão.”
****Explicação:****
Na primeira frase, “colher” é um verbo e significa apanhar ou retirar flores. Na segunda frase, “colher” é um substantivo e representa um utensílio. O contexto permite identificar a classe gramatical e o significado correto.
**###** **Caso C — programação**
Observe os trechos:
```text
inteiro soma;
soma := 10;
```
```text
função soma(inteiro a, inteiro b)
retorne a + b;
fim
```
**1.** O que o nome `soma` representa em cada trecho?
**2.** Que informações o compilador precisa consultar para interpretar corretamente esse nome?
****Resposta:****
No primeiro trecho, `soma` representa uma variável do tipo inteiro. No segundo trecho, `soma` representa o nome de uma função que recebe dois parâmetros inteiros. Para interpretar corretamente o identificador, o compilador precisa consultar informações como sua declaração, tipo, categoria e escopo, normalmente armazenadas na tabela de símbolos.
**###** **Debate**
Por que um compilador precisa considerar declarações, tipos e escopos para decidir se um código está correto?
****Anotações:****
Porque apenas reconhecer a estrutura do código não é suficiente. O compilador precisa verificar se os identificadores foram declarados, se estão sendo utilizados no escopo correto e se os tipos utilizados nas operações são compatíveis.
---
**##** **Exercício 4 — Validade e erros lógicos**
Um aluno desenvolveu um programa para conceder ****10% de aumento**** ao salário de um funcionário. O código deveria multiplicar o salário por `1.1`, mas foi escrito assim:
```text
real salario;
real novoSalario;
novoSalario := salario * 11;
```
O programa é aceito pelo compilador e executado normalmente.
Responda:
**1.** O trecho está sintaticamente correto? Justifique.
****Resposta:****
Sim. As declarações e a atribuição seguem uma estrutura sintaticamente válida da pseudolinguagem.
**2.** Há incompatibilidade de tipos ou uso de variável não declarada no trecho apresentado?
****Resposta:****
Não. As variáveis `salario` e `novoSalario` foram declaradas como reais, e a operação utiliza valores compatíveis com esse tipo.
**3.** O programa realiza o objetivo proposto? Justifique.
****Resposta:****
Não. O objetivo é aumentar o salário em 10%, porém multiplicar o salário por `11` resulta em onze vezes o valor original. O correto seria multiplicá-lo por `1.1`.
**4.** Classifique o problema como erro sintático, erro semântico estático ou erro lógico.
****Resposta:****
Erro lógico, pois o código é válido e executa normalmente, mas o cálculo realizado não corresponde ao objetivo pretendido.
**5.** Corrija a linha responsável pelo problema.
```text
novoSalario := salario * 1.1;
```
---
**##** **Exercício 5 — Ordem de processamento**
Organize as etapas abaixo na ordem didática mais comum de um compilador:
**-** análise semântica;
**-** análise léxica (*scanner*);
**-** análise sintática (*parser*).
**###** **Parte A — Lista numerada**
**1.** Análise léxica (*scanner*)
**2.** Análise sintática (*parser*)
**3.** Análise semântica
**###** **Parte B — O que cada etapa recebe e produz?**
| Etapa | O que analisa? | Exemplo de problema detectado |
|---|---|---|
| Análise léxica | Os caracteres do código-fonte, agrupando-os em tokens. | Sequência de caracteres que não forma um token válido. |
| Análise sintática | A sequência de tokens e sua organização de acordo com a gramática. | Tokens organizados em uma estrutura inválida. |
| Análise semântica | A estrutura sintática, considerando declarações, tipos e escopos. | Variável não declarada ou incompatibilidade de tipos. |
**###** **Parte C — Fluxograma**
Desenhe um fluxo contendo os seguintes elementos:
```text
Código-fonte → análise léxica → tokens → análise sintática → estrutura sintática
→ análise semântica → código validado para as próximas etapas
```
**###** **Questão de reflexão**
Por que a análise semântica normalmente depende dos resultados das análises léxica e sintática?
****Resposta:****
Porque a análise semântica precisa trabalhar sobre elementos já identificados e organizados. A análise léxica transforma os caracteres em tokens, enquanto a análise sintática organiza esses tokens em uma estrutura. Somente depois disso é possível verificar corretamente tipos, declarações, escopos e outras regras semânticas.
---
**##** **Desafio opcional — Crie seus próprios exemplos**
Crie três pequenos exemplos:
**1.** uma frase ou código com problema de escrita/tokenização;
**2.** uma construção com erro sintático;
**3.** um programa sintaticamente válido, mas com erro lógico.
Para cada exemplo, apresente a classificação e a justificativa.

**1. Problema de escrita/tokenização:**
```text
inteiro valor;
valor := 10 @ 2;
```
**Classificação:** problema léxico.
**Justificativa:** considerando que `@` não seja um símbolo reconhecido pela pseudolinguagem, ele não pode ser identificado como um token válido.

**2. Erro sintático:**
```text
se então x < 10
x := x + 1;
```
**Classificação:** erro sintático.
**Justificativa:** os elementos estão organizados de maneira incompatível com a estrutura `se condição então comando`.

**3. Erro lógico:**
```text
real preco;
real precoComDesconto;
precoComDesconto := preco * 1.20;
```
**Classificação:** erro lógico.
**Justificativa:** considerando que o objetivo seja aplicar 20% de desconto, o código aumenta o valor em 20%. O correto seria multiplicar o preço por `0.80`.
---
**##** **Síntese**
Complete:
**-** ****Léxico**** está relacionado ao reconhecimento dos caracteres e à formação de tokens válidos.
**-** ****Sintaxe**** está relacionada à organização dos tokens de acordo com as regras gramaticais da linguagem.
**-** ****Semântica**** está relacionada ao significado e à validade das construções, considerando tipos, declarações e escopos.
**-** ****Erro lógico**** ocorre quando o programa é válido e executa normalmente, mas produz um resultado diferente daquele pretendido.
