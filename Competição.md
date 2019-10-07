Bob e Alice estão participando de um concurso de programação em equipe. O concurso tem N problemas que deve ser resolvido em ordem. Naturalmente, existem alguns problemas que eles não podem resolver, nesse caso
eles podem pular o problema. Também pode haver problemas que somente Bob ou Alice podem resolver.

Eles querem resolver todos os problemas possíveis trocando o mínimo de tempo possível quem está no
computador programando a solução.

Dado o número de problemas e os problemas que Bob e Alice são capazes de resolver, calcule o menor número de trocas
entre o uso do computador. Qualquer um (tanto Bob como Alice) pode ser o primeiro a usar o computador.

**Entrada**

A primeira linha contém três números inteiros N (1 <= N <= 10^9), A (1 <= A <= min (N; 5 * 10^4)) e B
(1 <= B <= min (N; 5 10^4)). A próxima linha contém números inteiros únicos que indicam os problemas que Alice pode
resolver. A linha a seguir contém B inteiros únicos, indicando os problemas que Bob pode resolver. O primeiro
problema é indicado pelo número 1, o segundo pelo número 2, o N-ésimo por N e assim por diante.


**Saída**

O programa deve retornar um número inteiro representando o número mínimo de trocas de uso do computador.

![](https://github.com/tnas/challenges-java/blob/master/wiki/images/competicao-samples.png)