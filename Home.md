### Current results
MAXMEM is maximum (resident set size) memory (`ps -orss`) in MiB.
Other columns are time in seconds. Run on x86_64.

`data/UD_Czech/cs-ud-train-l.conllu` (68 MB, 41k sentences, 0.8 MWords):

experiment|TOTAL   |MAXMEM   |init |load    |save   |iter  |iterF|read  |write |rehang|remove|add   |reorder|
----------|-------:|--------:|----:|-------:|------:|-----:|----:|-----:|-----:|-----:|-----:|-----:|------:|
old_Treex |2989.996|18023.746|2.772|2501.309|201.291| 7.647|3.169| 9.185|11.618|55.882|58.347|47.265|35.765 |
pytreex   | 215.912| 3731.938|0.109| 177.463| 10.543| 3.199|1.235| 3.843| 3.610| 7.676| 0.161| 0.162| 0.165 |
perl_plain|  60.794| 1068.227|0.077|  17.065|  6.024| 1.947|1.295| 2.477| 2.352| 6.972| 5.557| 6.031| 8.511 |
java      |   9.105| 1655.184|0.121|   3.451|  2.651| 0.231|0.223| 0.363| 0.229| 0.274| 0.309| 0.461| 0.590 |
cpp_raw   |   3.090|  356.359|0.004|   1.148|  0.976| 0.041|0.034| 0.249| 0.175|skip  |skip  |skip  |skip   |