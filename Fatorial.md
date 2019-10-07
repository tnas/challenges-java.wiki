O fatorial de um núumero inteiro positivo N, denotado por N!, é definido como o produto dos inteiros positivos menores do que ou iguais a N. Por exemplo 4! = 4 x 3 x 2 x 1 = 24.

Dado um inteiro positivo N, você deve escrever um programa para determinar o menor número k tal que N = a1! + a2! + ... + ak!, onde cada ai, para 1 <= i <= k, é um núumero inteiro positivo.

Por exemplo, para N = 10 a resposta é 3, pois é possível escrever N como a soma de três núumeros fatoriais: 10 = 3! + 2! + 2!. Para N = 25 a resposta é 2, pois é possível escrever N como a soma de dois núumeros fatoriais: 25 = 4! + 1!.

### Entrada
A entrada consiste de uma única linha que contém um inteiro N (1 <= N = 100000).

### Saída
Seu programa deve retornar um inteiro representando a menor quantidade de núumeros fatoriais cuja soma é igual ao valor de N.

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/fatorial-samples.png)