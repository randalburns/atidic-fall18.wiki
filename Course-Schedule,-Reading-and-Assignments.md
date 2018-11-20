### (4 September 2018) Practical Deep Learning: How a combination of algorithms and GPUs rescued this tortured approach
  * _Reading_: 
    * [Hinton _et al._, A Fast Learning Algorithm for Deep Belief Nets, Neural Computation 18, 1527–1554 (2006)](http://www.mitpressjournals.org/doi/pdfplus/10.1162/neco.2006.18.7.1527)
  * _Lecture_: [[Lecture 1: Intro and How to Read a Paper]]
  * Exercise: [[Configure Gigantum]] for GPU accelerated learning.

### (6 September 2018) Practical Deep Learning: How a combination of algorithms and GPUs rescued this tortured approach
  * _Reading_: 
      * [Hinton _et al._, ImageNet Classification with Deep Convolutional Neural Networks, NIPS 2012.](http://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks)
  * _Project 1_ [[Deep Learning on GPUs]]

### (11 September 2018) Roofline
  * _Reading_: We will discuss the first paper.  The second can be read more casually and for reference.
      * [Williams _et al_. Roofline: An Insightful Visual Performance Model for Floating-Point Programs and Multicore Architectures, CACM](http://escholarship.org/uc/item/5tz795vq)
      * [Lorenzo _et al._ Using an extended Roofline Model to understand
data and thread affinities on NUMA systems, Annals for GPU and Mutlicore Programming, 1(1), 2014.](https://dialnet.unirioja.es/descarga/articulo/4744516.pdf)

### (13 September 2018) Tensor Processing Unit
  * _Reading_: Amazing. Please spend some extra time looking at the history of RISC/CISC processors and be prepared to discuss how a return to a CISC approach is reasonable for a TPU.
    * [Jouppi _et al_. In-Datacenter Performance Analysis of a Tensor Processing Unit. ISCA, 2017.](https://arxiv.org/ftp/arxiv/papers/1704/1704.04760.pdf)

### (18 September 2018) EIE
  * _Reading_: We will discuss the first paper.  The second can be read more casually and for reference.
      * [S. Han _et al._ EIE: Efficient Inference Engine on Compressed Deep Neural Network, ISCA, 2016.](https://arxiv.org/pdf/1602.01528.pdf)
      * [S. Han _et al._ Learning both weights and connections for efficient neural networks. NIPS, 2015.](https://arxiv.org/abs/1506.02626)

### (20 September 2018) NN+LSH
  * _Reading_:
    * [R Spring and A. Shrivastava. Scalable and Sustainable Deep Learning via Randomized Hashing. KDD, 2016](https://arxiv.org/abs/1602.08194)
  * _Background Reading_: not for discussion, but for context
      * [Sections 3.3. and 3.4. Leskovec, Rajaraman, and Ullman, Mining of Massive Datasets, Cambridge Unviersity Press, 2014.](http://infolab.stanford.edu/~ullman/mmds/ch3a.pdf)

### (25 September 2018) Presentations

### (27 September 2018) Getting Big. HogWild!
  * _Reading_: 
      * [F. Niu et al. Hogwild!: A Lock-Free Approach to Parallelizing Stochastic
Gradient Descent. NIPS, 2011.](https://papers.nips.cc/paper/4390-hogwild-a-lock-free-approach-to-parallelizing-stochastic-gradient-descent.pdf)

### (2 October 2018) 
  * _Reading_: 
    * [Chen _et al_. MXNet: A Flexible and Efficient Machine Learning
Library for Heterogeneous Distributed Systems. arXiv:1512.01274v1, 3 Dec 2015](https://arxiv.org/pdf/1512.01274.pdf)
  * _Project 2_ [[Reverse Engineering MLaaS]]

### (4 October 2018) 
  * _Reading_: 
    * [M. Li et al. Scaling Distributed Machine Learning with the Parameter Server. OSDI, 2014.](https://www.cs.cmu.edu/~muli/file/parameter_server_osdi14.pdf)

### (9 October 2018) Work Day
  * No paper.  Gather as teams.

### (11 October 2018) Project 2 Presentations
  * __NOTE__ Class is in _Remsen 101_ . We have been moved by the trustees.

### (16 October 2018) Class Cancelled
  Sorry, I am ill and not able to make it to class today.

### (18 October 2018) Forests I and Presentations II
Let's read this paper quite carefully. This is a new concept spacing so you will have to do some background reading on topics like bagging, gradient boosting and CART to really understand this paper.  This is the first section about looking at the computational properties of trees.  Keep an eye on parallelism as you read this paper.
* [T. Chen and C. Guestrin. XGBoost: A Scalable Tree Boosting System. KDD 2016.](https://arxiv.org/pdf/1603.02754.pdf)

### (23 October 2018) Forests II
* _Reading_:
  * [Guolin Ke, Qi Meng, Thomas Finley, Taifeng Wang, Wei Chen, Weidong Ma, Qiwei Ye, and Tie-Yan Liu. "LightGBM: A Highly Efficient Gradient Boosting Decision Tree". In Advances in Neural Information Processing Systems (NIPS), pp. 3149-3157. 2017.](https://papers.nips.cc/paper/6907-lightgbm-a-highly-efficient-gradient-boosting-decision-tree)
* _Final Project_:  [[One Page Summary]] due Friday 26 October 2018.  Submit by email to Randal.


### (25 October 2018) Tree-based approaches to NN
This paper relates to both readings on random forest (for comparable techniques) and LSH (for nearest neighbors).  
* _Reading_:
    * [M. Muja and D. Lowe. Scalable Nearest Neighbor Algorithms for High Dimensional Data.  IEEE Trans. PAMI. 36(11), 2014.](http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=6809191)


### (30 October 2018) Graph approaches to NN (and benchmarking)
Please read both papers.  Benchmarking first.  The _Smal)l World Graphs_ paper is the current leader on the benchmarking site.
* _Reading_:
    * [M. Aumiller, E. Bernhardsson, and A. Faithfull. ANN-Benchmarks: A Benchmarking Tool
for Approximate Nearest Neighbor Algorithms.  SISAP, 2017.](http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=6809191)
  * [Y. A. Malkov and D. A. Yashunin. Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs. arXiv:1603.09320 [cs.DS]](https://arxiv.org/abs/1603.09320)

### (6 November 2018) PANENE (by Seth)
* _Reading_:
    * [J. Jo, J. Seo, and J. D. Fekete. PANENE: A Progressive Algorithm for Indexing and Querying Approximate k-Nearest Neighbors. IEEE TVCG 2015.](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=8462793&tag=1)

### (8 November 2018) Dense Linear Algebra
* _Reading_: CUBLAS. Let's get down in the weeds with Linear Algebra.
  * [Dongarra et al. Accelerating Numerical Dense Linear Algebra Calculations with GPUs.   Chapter of Numerical Computations with GPUs. Springer, Cham. 2014](https://link.springer.com/chapter/10.1007/978-3-319-06548-9_1)

### (13 November 2018) Sparse Linear Algebra
* _Reading_: 
  * [A. Buluc and J. R. Gilbert. 
Parallel Sparse Matrix-Matrix Multiplication and Indexing: Implementation and Experiments. SIAM J. Sci. Comput., 34(4), 170 - 191, 2012](https://arxiv.org/abs/1109.3739)

### (15 November 2018) Project Pitches . (__Delayed indefinitely__) 
* _Talks_: Prepare a 1 (or 2 slide) presentation that will last 4 minutes that expresses:
  * What research question does your project attempt to answer?
  * What experiment are you going to run to answer that question?
  * What is the expected outcome of the experiment?
  * What conclusion are you going to draw?
* Please add your slide(s) to https://docs.google.com/presentation/d/1TP2HhkKFaaWST4XTPgs1LmNm56qUm-EmSKEwH-692iE/edit?usp=sharing
  * Include a title slide (example provided)
  * Append your slides to the end of the deck (we will go in order, don't cut in line)
  * If you want to present in PPT/Keynote/Markdown or don't feel like Google slides is suitable, you can present from your own laptop. 


### (27 and 29 November) Clustering Week
Randal is at a conference and out this week.  I'll need two volunteers to lead discussions on the following topics and papers.
  * Tues: KMeans++: [B. Bahmani et al. Scalable K-Means++.  VLDB 2012.](http://theory.stanford.edu/~sergei/papers/vldb12-kmpar.pdf)
  * Thurs: Spectral Clustering: [W. Y. Chen et al. Parallel Spectral Clustering in Distributed Systems. IEEE Trans PAMI, 33(3), 2011.](http://ieeexplore.ieee.org/abstract/document/5444877/)