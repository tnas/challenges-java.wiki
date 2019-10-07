A Internet Computer Parts Company (ICPC) é uma loja on-line que vende peças de computadores. Pares de conectores elétricos estão entre as partes mais populares que a ICPC vende. No entanto, são também uma das peças que são devolvidas com maior frequência por clientes insatisfeitos, pois devido a erros na embalagem, conectores incompatíveis são enviados para os clientes. Um conector é composto por cinco pontos de conexão, rotulados de 1 a 5. 

Cada ponto de conexão de um conector pode ser um plugue ou uma tomada. Dizemos que dois conectores são compatíveis se, para cada rótulo, um ponto de conexão é um plugue e o outro ponto de conexão é uma tomada (em outras palavras, dois conectores são compatíveis se, para cada ponto de conexão com a mesma etiqueta, um plugue e uma tomada se encaixam).

A figura abaixo mostra exemplos de dois conectores compatíveis e dois conectores que não são compatíveis.

![](https://github.com/tnas/challenges-java/blob/master/wiki-images/automated-machine-problem.png)

ICPC está introduzindo uma Máquina de Verificação Automatizada (ACM) de última geração, com um verificador óptico, que verificará se os dois conectores empacotados para um cliente são de fato compatíveis. O hardware complexo e dispendioso do ACM está pronto, mas eles precisam de sua ajuda para concluir o software. Dadas as descrições de um par de conectores, sua tarefa é determinar se os conectores são compatíveis.

### Entrada
A primeira linha contém cinco inteiros Xi (0 ≤ Xi ≤ 1 para i = 1,2, ..., 5), representando os pontos de conexão do primeiro conector. A segunda linha contém cinco inteiros Yi (0 ≤ Yi ≤ 1 para i = 1,2, ..., 5), representando os pontos de conexão do segundo conector. Na entrada, um 0 representa uma saída e um 1 representa um plugue

### Saída
Retorne uma String representando se os conectores são compatíveis ou não. Se forem compatíveis, retorne a letra maiúscula “Y”; caso contrário, retorne a letra maiúscula “N”.

![](https://github.com/tnas/challenges-java/blob/master/wiki-images/automated-machine-sample.png)