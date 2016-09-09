Welcome to the znn wiki!

I got a lot of inspiration from the following papers

Song Han:

http://papers.nips.cc/paper/5784-learning-both-weights-and-connections-for-efficient-neural-network.pdf 
https://pdfs.semanticscholar.org/5b6c/9dda1d88095fa4aac1507348e498a1f2e863.pdf
https://scholar.google.com/citations?view_op=view_citation&hl=en&user=E0iCaa4AAAAJ&citation_for_view=E0iCaa4AAAAJ:YsMSGLbcyi4C
http://arxiv.org/pdf/1607.04381.pdf
https://arxiv.org/abs/1602.01528

Philipp Matthias Gysel
https://arxiv.org/pdf/1605.06402v1.pdf

IBM
https://arxiv.org/pdf/1502.02551v1.pdf


Jiantao Qiu
https://nicsefc.ee.tsinghua.edu.cn/media/publications/2016/FPGA2016_None_6tAJnDW.pdf


I think its all quite interesting and moving forward quite very quickly with real commercial value. Originally I was focusing on GPUs, but these new developments  have inspired me to look at FPGAs seriously again. If FPGAs are good DNN platforms as is, then this could open up a large new market.

 I've been using Keras as a DNN development platform and I think its the right level for my development. My longish term goal is to port an FPGA DNN engine to work as a target for Keras. 


The key questions in my mind are:

1- can fixed point be used to implement commercial quality DNNs for inference? 
2- if so how much compression is obtainable?
3- will usable networks fit in a small embedded FPGA such as the 7020.
4- can the DNNs be implemented on a precompiled FPGA engine, to avoid user P&R



Here is an interesting CNN model named Squeeze Net which is quite efficient at categorizing images and is state of the art small. It has ~800k weights. With 10:1 compression this should fit onto an FPGA, and my goal is to implement it in the 7020 for real time video.  http://arxiv.org/pdf/1602.07360v3

