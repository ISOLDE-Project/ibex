# terminal 1
open terminal
```
. ./terminal_1.sh 
```
# terminal 2 + GTKTerm
| Terminal 2               |  GTKTerm  |
|--------------------------|-----------|
| telnet localhost 4444    |     V     |
| upload isolde_banner     |     V     |
| upload omp_test          |     V     |
| upload gemm_tiled        |     V     |
| upload onnx_complex_gemm |     V     |
|           ...            |     X     |
|                          | 

# terminal 2 + Terminal 3
```
. ./terminal_3.sh
```

| Terminal 2                  |                     Terminal 3           |
|-----------------------------|------------------------------------------|
|        ---                  | make TEST=onnx_radar_attention uart-plot |
| upload onnx_radar_attention |                                          |
|                             |                  X                       |
|        ---                  | make TEST=coremark uart-plot             |
| upload coremark             |                                          |
|                             |                  X                       |