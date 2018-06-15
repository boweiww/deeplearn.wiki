Sigmoid：

f(x)=1/1+e^(−x)
the output should be either 1 or 0
disadvantage: the model may lose gradient when its valus is very large or small
the averge value of sigmoid is not 0, so there might be some bias, if the number of layers is large, the bias may be obvious.
![](https://upload.wikimedia.org/wikipedia/commons/thumb/8/88/Logistic-curve.svg/600px-Logistic-curve.svg.png)

tanh:

tanh(x)=2sigmoid(2x)−1
The model may lose gradient when its valus is very large or small (the gradient cannot be clearly observed when
the value is large.
The better place for tanh than Sigmoid is that the central of tanh is 0 (it takes -1 0 1) so models trained under
tanh is more banlanced than Sigmoid.
We usually user tanh in hidden layers for it is more balance and use sigmoid as the output layer for we usually handle 
the 2-type classfication problems.
![](https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1529066591148&di=4818263d04c10f36da85766cf4f3c010&imgtype=0&src=http%3A%2F%2Fufldl.stanford.edu%2Fwiki%2Fimages%2Fthumb%2Fa%2Faa%2FTanh_Function.png%2F400px-Tanh_Function.png)

relu:

f(x)=max(0,x)
The gradient of relu will never die when the input value is positive, however if the input is negative value, 
the gradient and output of relu will always be 0. That means this point is dead. 
The central of relu is not 0.
![](https://upload.wikimedia.org/wikipedia/commons/thumb/6/6c/Rectifier_and_softplus_functions.svg/495px-Rectifier_and_softplus_functions.svg.png)
The calculation of relu is simple with fast speed. When applying SGD, the relu can convergent much faster than other models.

elu：

Elu is the improved model based on relu, the gradient is not immidiate 0 when the input comes to negative,
But when the value of the input value becomes a larger negative number, it still cannot handle.
![](https://images2017.cnblogs.com/blog/606386/201711/606386-20171102101447857-1756364198.png)

PReLU：
PRelU is also a improvement version of relu, it has a small gradient in the negative. So the activation will not dead if the input value comes to negative. This model is slightly better than elu and relu.
For the PRelu with very small slope alpha, we call it leaky Relu.
