`make bench`

```
goos: darwin
goarch: amd64
pkg: github.com/yut-kt/dimea
cpu: Intel(R) Core(TM) i7-9750H CPU @ 2.60GHz
BenchmarkEuclidean-12                       9678            105032 ns/op              48 B/op          2 allocs/op
BenchmarkEuclidean-12                      10000            102322 ns/op              48 B/op          2 allocs/op
BenchmarkEuclidean-12                      10000            101978 ns/op              48 B/op          2 allocs/op
BenchmarkEuclidean-12                      10000            102091 ns/op              48 B/op          2 allocs/op
BenchmarkEuclidean-12                      10000            101970 ns/op              48 B/op          2 allocs/op
BenchmarkSquaredEuclidean-12               10000            101935 ns/op              48 B/op          2 allocs/op
BenchmarkSquaredEuclidean-12               10000            101798 ns/op              48 B/op          2 allocs/op
BenchmarkSquaredEuclidean-12               10000            101896 ns/op              48 B/op          2 allocs/op
BenchmarkSquaredEuclidean-12               10000            101604 ns/op              48 B/op          2 allocs/op
BenchmarkSquaredEuclidean-12               10000            102189 ns/op              48 B/op          2 allocs/op
BenchmarkCosineSimilarity-12               10000            103317 ns/op              48 B/op          2 allocs/op
BenchmarkCosineSimilarity-12               10000            102825 ns/op              48 B/op          2 allocs/op
BenchmarkCosineSimilarity-12               10000            103294 ns/op              48 B/op          2 allocs/op
BenchmarkCosineSimilarity-12               10000            102786 ns/op              48 B/op          2 allocs/op
BenchmarkCosineSimilarity-12               10000            102821 ns/op              48 B/op          2 allocs/op
BenchmarkHamming-12                          232           5107938 ns/op         1600057 B/op     200002 allocs/op
BenchmarkHamming-12                          235           5078806 ns/op         1600058 B/op     200002 allocs/op
BenchmarkHamming-12                          235           5090729 ns/op         1600056 B/op     200002 allocs/op
BenchmarkHamming-12                          234           5104969 ns/op         1600057 B/op     200002 allocs/op
BenchmarkHamming-12                          234           5108370 ns/op         1600058 B/op     200002 allocs/op
BenchmarkManhattan-12                      10000            102756 ns/op              48 B/op          2 allocs/op
BenchmarkManhattan-12                      10000            102634 ns/op              48 B/op          2 allocs/op
BenchmarkManhattan-12                      10000            102733 ns/op              48 B/op          2 allocs/op
BenchmarkManhattan-12                      10000            102299 ns/op              48 B/op          2 allocs/op
BenchmarkManhattan-12                      10000            102778 ns/op              48 B/op          2 allocs/op
BenchmarkChebyshev-12                      12302             99229 ns/op              48 B/op          2 allocs/op
BenchmarkChebyshev-12                      12357             97385 ns/op              48 B/op          2 allocs/op
BenchmarkChebyshev-12                      12312             97373 ns/op              48 B/op          2 allocs/op
BenchmarkChebyshev-12                      12336             98371 ns/op              48 B/op          2 allocs/op
BenchmarkChebyshev-12                      12337             97187 ns/op              48 B/op          2 allocs/op
BenchmarkMinkowski-12                       3642            308933 ns/op              48 B/op          2 allocs/op
BenchmarkMinkowski-12                       3867            308794 ns/op              48 B/op          2 allocs/op
BenchmarkMinkowski-12                       3856            308841 ns/op              48 B/op          2 allocs/op
BenchmarkMinkowski-12                       3855            308419 ns/op              48 B/op          2 allocs/op
BenchmarkMinkowski-12                       3841            308387 ns/op              48 B/op          2 allocs/op
BenchmarkJaccardIndex-12                      43          27187836 ns/op          802842 B/op          2 allocs/op
BenchmarkJaccardIndex-12                      42          27139644 ns/op          802840 B/op          2 allocs/op
BenchmarkJaccardIndex-12                      42          27247870 ns/op          802840 B/op          2 allocs/op
BenchmarkJaccardIndex-12                      43          27161604 ns/op          802840 B/op          2 allocs/op
BenchmarkJaccardIndex-12                      43          27266845 ns/op          802840 B/op          2 allocs/op
PASS
ok      github.com/yut-kt/dimea 52.827s
```
