# Model-Free Prediction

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
그림에서 진동이 반으로 준 이유는?


## On-Policy Temporal-Difference Learning

1.   Sarsa

![](https://whikwon.github.io/images/david_silver/sarsa.png)

1.  n-Step Sarsa

![](https://whikwon.github.io/images/david_silver/n_sarsa.png)

## Off-Policy Learning

1.  Importance Sampling

(자주 듣던 건데... bayesian에서 들은 것 같기도 하고)

importance sampling은 원하는 분포에 대한 expectation을 다른 분포에 대한 expectation을 통해서 추정함. Off-policy를 통해서 하려는 목적과 동일하므로 importance sampling을 적용시켜볼 수 있다.

![](https://whikwon.github.io/images/david_silver/importance_sampling.png)






### reference
[권휘의 한글 요약 5/10](https://whikwon.github.io/articles/2017-12/RL_Lecture5) <br>
[D. Silver Lec 5/10](http://www0.cs.ucl.ac.uk/staff/D.Silver/web/Teaching_files/control.pdf)
