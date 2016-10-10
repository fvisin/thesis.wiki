Outline
-------

1. Abstract
2. Intro
3. Background
4. ReNet (Intro, SOTA, motivation, model, results)
5. ReSeg (Intro, SOTA, motivation, model, results)
6. Video segmentation (Intro, SOTA, motivation, model, results)
7. Conclusions

***

Roadmap
-------

- Background (best before 7/9)
    - ~~backprop (5/9)~~
    - ~~convolutions (5/9)~~
    - ~~rnns (6/9 -- 19/9)~~
- ReNet (best before 12/9)
    - ~~intro task, metrics (see [this](http://ufldl.stanford.edu/tutorial/supervised/SoftmaxRegression/)).. (7/9)~~
    - current SOTA (8/9) --> avoided for now
    - ~~rephrase paper (10/9)~~
- ReSeg (best before 17/9)
    - intro task, metrics.. (11/9)
    - current SOTA (13/9)
    - explain vgg, rephrase paper (15/9)
- Video segmentation (best before 24/9)
    - intro task, metrics.. (16/9)
    - current SOTA (18/9)
    - write model, etc (20/9)
    - add results + samples, graphs, etc (23/9)
- Intro (best before 29/9)
    - how important everything is (24/9)
- Conclusions + Abstract (best before 30/9)
    - we did this and that bla bla (25/9)
\---

Extra
-----
* Add negative samples for reseg
* Add more in-depth description of the metrics (with mask)
* SOTA chapter: take obj recognition from [here](http://cs231n.github.io/convolutional-networks/#layersizepat) and old SOTA in obj rec from [here](http://ac.els-cdn.com/S107731421300091X/1-s2.0-S107731421300091X-main.pdf?_tid=7a67587a-8646-11e6-9cac-00000aacb35d&acdnat=1475154974_933d282ce4b6d7cb58251860ea39b05f)
* Copy Cho's figure on MLP and linearization of the space
* Add a bunch of nonlinearities:
    * http://cs231n.github.io/neural-networks-1/
    * http://stats.stackexchange.com/questions/115258/comprehensive-list-of-activation-functions-in-neural-networks-with-pros-cons
* Generalization, over/underfitting [figures here](http://cs231n.github.io/neural-networks-1/)
* BN, why --> [look this](https://www.quora.com/Why-does-batch-normalization-help)
* Initialization
* Cost functions? 
* Increase nsamples at the end
* Train, valid, test
* Universal approximator [here](http://cs231n.github.io/neural-networks-1/)

Very extra
----------
* [Dilated conv](http://www.inference.vc/dilated-convolutions-and-kronecker-factorisation/)
* How to pick parameters, study of VGG, etc.. [here](http://cs231n.github.io/convolutional-networks/#layersizepat)
* Add figures for CNN activations from [here](http://folk.ntnu.no/alfredvc/workshop/cnn.html)
* Add filters from Krizhevsky ([here](http://cs231n.github.io/convolutional-networks/))
* Mention that the CNN filters are learned with BP
* MLP as NxN convolutions with NxN input, Dilated convolutions
* RNN why: var length sequence, long term dependency, stateful representation, memory
* Altro cap con storia obj recognition / detection / segmentation (http://www.cs.unc.edu/~lazebnik/spring10/lec16_recognition_intro.pdf)
* [A Tour of Machine Learning Algorithms](http://machinelearningmastery.com/a-tour-of-machine-learning-algorithms/)
* [Why crossentropy](https://jamesmccaffrey.wordpress.com/2013/11/05/why-you-should-use-cross-entropy-error-instead-of-classification-error-or-mean-squared-error-for-neural-network-classifier-training/)