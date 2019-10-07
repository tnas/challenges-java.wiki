O código Morse é um método usado para transmitir mensagens de texto como uma série de pontos "." e traços "-". Por exemplo, a letra "A" é representada por ".-" e a letra "B" por "-...". Este código foi usado por vários anos no exército e em aplicações civis, mas você o usará para fazer contas. 

Com isso em mente, atribuímos valores a pontos e traços e, para economizar espaço, usamos dois caracteres adicionais. A tabela a seguir mostra os quatro caracteres permitidos e seus valores.

<table>
<tr><td>Caracter</td><td>Valor</td></tr>
<tr><td>.</td><td>1</td></tr>
<tr><td>-</td><td>5</td></tr>
<tr><td>:</td><td>2</td></tr>
<tr><td>=</td><td>10</td></tr>
</table>

Um número Morse é uma sequência que contém apenas os quatro caracteres acima; seu valor é a soma do
valores atribuídos a cada caractere individual. Como exemplo, o valor de "=.-.." é 10 + 1 + 5 + 1 + 1 = 18. Observe que cada número Morse representa um valor único, mas existem valores que podem ser representado com vários números Morse. Por exemplo, existem três números Morse com o valor 3: "... ", ".:" e ":.".

Bem, os números estão prontos. Para formar expressões, também precisamos de operadores. Consideramos dois operadores aritméticos: "+" representa adição, enquanto "*" representa multiplicação. Uma expressão Morse é uma sequência de strings que intercalam números e operadores Morse, que começam e terminam com um número Morse e contém pelo menos um operador. Expressões Morse podem ser avaliadas substituindo cada número Morse por seu valor e, em seguida, avaliando a expressão matemática obtida usando o operadores de precedência e associatividade comuns. Por exemplo, o valor da expressão Morse "=.-.. + ... * :." é 18 + 3 x 3 = 18 + (3 x 3) = 27. Dada uma expressão Morse, imprima seu valor.

**Entrada**

A primeira linha contém um número inteiro N (1 <= N <= 4) representando o número de operadores no expressão Morse. A segunda linha contém 2N + 1 strings não-vazias representando a expressão Morse. A linha intercala números e operadores Morse, sendo a primeira e a última string correspondente a números Morse. Cada número Morse tem no máximo 7 caracteres, onde cada caractere é ".", "-", ":" ou "=". Cada operador é "+" ou "*".

**Saída**

Retorne um número inteiro representando o valor da expressão Morse.

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/morse-samples.png)
