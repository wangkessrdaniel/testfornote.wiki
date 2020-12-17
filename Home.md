# 第五章：（IVPS）

initial-value problems for CDES



## convex set的定义

![image-20201210170644179](week10.assets/image-20201210170644179.png)



D 是定义域的意思：

在定义域任何两点的链接 这两点连成的线都不会超过domain



## lipschitz condition

首先由L condition

![image-20201210204623120](week10.assets/image-20201210204623120.png)

![image-20201210204741378](week10.assets/image-20201210204741378.png)



![image-20201210170454096](week10.assets/image-20201210170454096.png)

对于每一个part 考虑  t  本身的最大值 



## Existence of the unique solution

1. function(t,y) is convex & continuous on D
2. satisfies the L condition

then it has the unique solution

convex 的特殊情况：

![image-20201210205116959](week10.assets/image-20201210205116959.png)



### elementary theory of the Initial-value problem(IVPS)



==initial value is y(a)=a== 最后的证明结果



#### 应用

1. 首先证明是连续的 在定义域之上 同时convex
2. 满足了L condition

如何证明满足 L condition

![image-20201210211422054](week10.assets/image-20201210211422054.png)

![image-20201210205307339](week10.assets/image-20201210205307339.png)

![image-20201210212117054](week10.assets/image-20201210212117054.png)





- 首先求导
- 关注t的取值范围



同时也可以使用 Mean Value Theorem



![image-20201210212338086](week10.assets/image-20201210212338086.png)



### Well-Posed Problems



Problem的变化会导致solution的变化吗



![image-20201210212809667](week10.assets/image-20201210212809667.png)

![image-20201210213210897](week10.assets/image-20201210213210897.png)

- unique solution是存在t的（符合了两个条件）

- 任意的 ε 选择

- ==initial value is y(a)=a+ε==

- ==同时满足 $|z(t)-y(t)|<k*ε $  呈现的是linear的关系==

  



总之就是在一定范围之内 变化不大



conditions to ensure that an initial-value problem is well-posed

#### 

#### 应用



始终注意 treat 't' as the constant when 求导的时候



small changes in the value will also get the small changes to the result (Well posed)



![image-20201210214952495](week10.assets/image-20201210214952495.png)

 ==注意x变成t==



![image-20201210222358694](week10.assets/image-20201210222358694.png)







# 第五章：Euler’s Method



## Derivation

目标是获得approximation to the well-posed IVP 

- 连续的估计值无法获得
- 可以获得various value -- mesh points
- 使用interpolation可以只用算一个点



1. set up an equally-distrbuted mesh

我们首先规定 ==mesh points== 均匀分布在定义域之上

  ![image-20201210224208129](week10.assets/image-20201210224208129.png)



2. using the taylor ==> derivation of the Euler's method



![image-20201210224333555](week10.assets/image-20201210224333555.png)



![image-20201210224851802](week10.assets/image-20201210224851802.png)

- also depends on the index i

![image-20201210225813237](week10.assets/image-20201210225813237.png)

- also call the difference equation







3. apply the Euler's Method 

![image-20201210232650176](week10.assets/image-20201210232650176.png)









## Numerical Algorithm(算法)



![image-20201210233308405](week10.assets/image-20201210233308405.png)

```matlab
disp("Euler's Method")
%function defination
clear
clc


myF = @(t,y) y-t^2+1;

a=0;
b=2;
h=0.5;

alpha = 0.5;
N=(b-a)/h;



fprintf("t		w\n\n")

%step1
t=a
w=alpha



fprintf("%f 	%f\n\n",t,w)


%step2
for i = 1 : N
	%Step3
	w = w+h*myF(t,w);
	t=a+i*h;
	%step4
	fprintf("%f 	%f\n\n",t,w)
	
end  %step5 STOP





```



## Geometric Interpretation



注意error会不断的积累 随着index的不断增大

![image-20201211112548797](week10.assets/image-20201211112548797.png)









## Numerical Example





![image-20201211113450330](week10.assets/image-20201211113450330.png)















# 第五章：RL burden & J D Faires



## Computational Lemmas

![image-20201211114758196](week10.assets/image-20201211114758196.png)











## Error Bound for Euler's Method 













## Error Bound Example









