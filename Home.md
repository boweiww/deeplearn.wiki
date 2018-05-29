Welcome to the deeplearn wiki!

Some knowledge about DL:

DBM and DBN
BM is a type of stochastic recurrent neural network(wikipedia).
There is a full connection between all the nodes in BM. BM is a network of units with an "energy" defined for the overall network. Its units produce binary results(wikipedia). 

RBM: Restricted Boltzmann machine
Block all the connections between the elements of hidden layers. This is the basic of the DBM.

DBM: Deep Boltzmann Machine
Made of several layers of RBM, all the vectors of the system has a random binary value.

DBN: Deep Belief Network
The deepest layer(on the other word, the layer that farthest from the visible layer), is RBM all the other layers are one direction. 

![](https://img-blog.csdn.net/20131217190150125?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvd2hpdGVpbmJsdWU=/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/Center)

This might means that the DBN can be trained much easier than DBM. Without back transmission, we can train the DBN by one layer, instead of training the whole model.

