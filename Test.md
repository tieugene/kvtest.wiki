# Test

Testing misc file-based key-value engines depending on records number (2<sup>Pow</sup>), Add/Get/GetOrAdd time (s).

MacBook mid 2012 (i5-3210M (2 x 2.5GHz), 8GB RAM, HDD), Fedora 33:

Pow| kc | tk | ldb
--:|---:|---:|---:
20 | 1/1/1 | 1/1/2 | 6/3/9
22 | 13/10/24 | 4/6/9 | 33/20/41
24 | 137/115/238 | 56/57/140 | &hellip;
