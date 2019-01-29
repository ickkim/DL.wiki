# Model-Free Prediction

Some Markdown text with <span style="color:blue">some *blue* text</span>.

<span style="color:blue">some *This is Blue italic.* text</span>

ome Markdown text with <span style="color:blue">some <em>blue</em> text</span>.</p>
* * *
### Model Free Prediction vs. " " Control
[Model-free prediction](https://github.com/ickkim/DL/wiki/D.-Silver-Lecture-4/)
:Estimate the value function of an unknown MDP

[Model-free control](https://github.com/ickkim/DL/wiki/D.-Silver-Lecture-5/)
:1st_place_medal:  Optimise the value function of an unknown MDP

### Why 'Model Free Control'?
엘리베이터, 로보컵 축구, 바둑, 헬리콥터, 바이오리액터 등
For most of these problems, either:
MDP model is unknown, but experience can be sampled
MDP model is known, but is too big to use, except by samples
Model-free control can solve these problems

### On and Off-Policy Learning

On-policy learning  <br>
“Learn on the job”  <br>
Learn about policy π from experience sampled from π  <br> <br>
Off-policy learning  <br>
“Look over someone’s shoulder”  <br>
Learn about policy π from experience sampled from µ  <br>

## On-Policy Monte-Carlo Control

* Policy Iteration Using Action-Value Function

![](https://whikwon.github.io/images/david_silver/epsilon_greedy.png) <br>
일단 윗 식에서 e/m은 빼고 <br>
Q. 위 아래 그림에서 '/m'이 계속 들어가는 것? <br>
![](https://whikwon.github.io/images/david_silver/epsilon_greedy_theorem.png)


1.  ϵ-greedy Exploration


1.  Monte-Carlo Policy Iteration

![](https://whikwon.github.io/images/david_silver/sarsa2.png)<br>
Q. 그림에서 진동이 반으로 준 이유는?


## On-Policy Temporal-Difference Learning

1.   Sarsa

![](https://whikwon.github.io/images/david_silver/sarsa.png)

1.  n-Step Sarsa

![](https://whikwon.github.io/images/david_silver/n_sarsa.png)

## Off-Policy Learning

1.  Importance Sampling

(자주 듣던 건데...)

*  importance sampling이란 다른 두 가지의 확률분포를 함께 이용하여 expected value를 추정하는 방법이다.[Curt Park p126](https://www.slideshare.net/CurtPark1/dqn-reinforcement-learning-from-basics-to-dqn?qid=87e37baf-e15e-4d19-af5c-6a2fc84ae976&v=&b=&from_search=3)

*  importance sampling은 원하는 분포에 대한 expectation을 다른 분포에 대한 expectation을 통해서 추정함. Off-policy를 통해서 하려는 목적과 동일하므로 importance sampling을 적용시켜볼 수 있다.



>from [개인 블로그 근거 불명확 향후 삭제](http://arongdari.tistory.com/entry/Sampling-MCMC)<br>
샘플링을 통해 기대값의 근사치를 구하는 기법이다. Rejection Sampling과는 다르게 각각의 sample들이 importance를 가지고 있고 이를 활
용해서 expectation을 구하는게 key point이다.

>https://en.wikipedia.org/wiki/Importance_sampling <br>
http://blog.naver.com/leerider/220046149454 <br>
시뮬레이션(simulation)에서 importance sampling은 가중치(weight)를 주는 sampling방법입니다. <br>
예를들어 F(x)라는 분포에서 draw하기는 어려운데 g(x)에서는 비교적 쉽게 draw할 수 있는 경우에 <br>
g(x)에서 draw한 다음 Likelihood의 비율인 F(x)/g(x)를 가중치(weighting)로 사용해 각각의 draw에 가중치를 줍니다. <br>
즉, g(x) * [ F(x) / g(x) ] = F(x) 입니다. 이와같이 draw하기 쉬운 분포로부터 draw하지만 <br>
가중치를 곱하는 것에 의해 draw하기가 어려운 F(x)로 부터 draw하는 것과 결과적으로 같게 되는 데 표현해 보면 다음과 같습니다. <br><br>
importance sampling :  <br> 
Integral[x*(f(x))]dx  <br>
= Integral[x*(f(x)/g(x)]g(x)  <br>
= E(x)  <br><br>
여기서 x는 각각의 draw이고 E는 기대값(expectation), 즉 평균입니다. <br>
sampling distribution인 g(x)는 importance distribution이라고 부르고 <br>
F(x)는 nominal distribution 또는 target distribution이라고 부릅니다.<br>
[출처] importance sampling (중요도 표집), by 작성자 leerider

![](https://whikwon.github.io/images/david_silver/importance_sampling.png)

#### Off-Policy learning정리
* * *
![](https://whikwon.github.io/images/david_silver/DP_vs_TD.png)
* * *
![](https://whikwon.github.io/images/david_silver/DP_vs_TD2.png)





### reference
[권휘의 한글 요약 5/10](https://whikwon.github.io/articles/2017-12/RL_Lecture5) <br>
[D. Silver Lec 5/10](http://www0.cs.ucl.ac.uk/staff/D.Silver/web/Teaching_files/control.pdf)
