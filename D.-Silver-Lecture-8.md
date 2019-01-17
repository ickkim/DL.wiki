#  Integrating Learning and Planning

> This lecture: learn model directly from experience <br>
                and use planning to construct a value function or policy <br>
                learning과 planning을 a single architecture로 통합 

![](https://whikwon.github.io/images/david_silver/model_learning.png)

Learning s, a → r is a regression problem <br>
Learning s, a → s' is a density estimation problem

> Q. density estimation problem??

### Model-Based Reinforcement Learning

Lecture 8의 방법은 MDP에 대한 model을 배우므로 Model-based RL이라고 칭하고, <br>
policy/value function을 배우는 과정을 planning 이라고 한다.

### Model Learning

1) Model?

model은 MDP의 S,A,P,R을 parameter η에 대해 나타낸 것이다

> Q. parameter η 가 뭔가요?

### Planning with a Model

1) Sample-Based Planning 

## Integrated Architectures

1) Dyna

![](https://whikwon.github.io/images/david_silver/dyna.png)


### Simulation-Based Search

1) Forward Search

2) Simulation-Based Search

몇몇 episode만 sampling해서 만들어내는 방법

![](https://whikwon.github.io/images/david_silver/simulation_search.png)

3) Monte-Carlo Search

4) Monte-Carlo Tree Search

5) Temporal-Difference Search

6) Dyna-2


> reference <br>
[권휘의 한글 요약 8/10](https://whikwon.github.io/articles/2017-12/RL_Lecture78) <br>
[D. Silver Lec 8/10](http://www0.cs.ucl.ac.uk/staff/D.Silver/web/Teaching_files/dyna.pdf)