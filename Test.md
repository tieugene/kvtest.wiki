# Test

Testing misc file-based key-value engines depending on records number (2<sup>Pow</sup>), Add/Get/GetOrAdd time (s).

Intel G3450 (2&times;3.4 GHz), 4GB RAM, HDD; Fedora 33:

LevelDB:

Pow| Add  | Get  | Try  | HDD
---|-----:|-----:|-----:|----:
20 |    3 |    3 |    6 |   62
21 |   10 |    8 |   14 |  105
22 |   27 |   17 |   33 |  212
23 |   87 |   33 |   71 |  430
24 |  203 |   66 |  164 |  828
25 |  537 |  128 |  368 | 1613

Kyotocabinet:

Pow| Add  | Get | Try | HDD
---|-----:|----:|----:|----:
20 |    1 |   1 |   1 |   67
21 |    2 |   3 |   5 |  127
22 |    9 |   9 |  19 |  247
23 |   30 |  28 |  57 |  487
24 |   90 |  85 | 162 |  967
25 |  322 | 240 | 543 | 1927

Tkrzw:

Pow| Add | Get | Try |0.9.5| HDD
---|----:|----:|----:|----:|----:
20 |   1 |   0 |   2 |   1 |   53
21 |   2 |   2 |   3 |   2 |  101
22 |   5 |   5 |   9 |   7 |  197
23 |  14 |  13 |  32 |  22 |  389
24 |  46 |  44 | 107 |  76 |  773
25 | 153 | 154 | 411 | 292 | 1541
