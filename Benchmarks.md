Amazon P2 (K80) [http://www.bitfusion.io/2016/11/03/quick-comparison-of-tensorflow-gpu-performance-on-aws-p2-and-g2-instances/](http://www.bitfusion.io/2016/11/03/quick-comparison-of-tensorflow-gpu-performance-on-aws-p2-and-g2-instances/)

Johnsons benchmarks
[https://github.com/jcjohnson/cnn-benchmarks#resnet-cvpr](https://github.com/jcjohnson/cnn-benchmarks#resnet-cvpr)

They show a that Titan X GPUs operate between 5-80% of capacity

Titan X = 3584 cores at 1.42 GHz = 10.17 TFLOP
GTX1080 = 2560 cores at 1.6 GHz = 8.2 GFLOP  
X1 = 256 cores at 1 GHz = 1 TFLOP 2 * MULT16*(1add+1mult)

According to Nvidia the number of flops is the number of cores * 2 for a fused multiplyF32 + add. However the new architectures support 2 multiplyF16 per core for 4 FLOP16s/core (FMA)
[http://docs.nvidia.com/gameworks/content/developertools/desktop/analysis/report/cudaexperiments/kernellevel/achievedflops.htm](http://docs.nvidia.com/gameworks/content/developertools/desktop/analysis/report/cudaexperiments/kernellevel/achievedflops.htm)

Link to my performance spreadsheet
[https://docs.google.com/spreadsheets/d/1ZZepimvrIiliqyyJ1q-5KwdhH3DMIrZGRs8JNijyizo/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1ZZepimvrIiliqyyJ1q-5KwdhH3DMIrZGRs8JNijyizo/edit?usp=sharing)
