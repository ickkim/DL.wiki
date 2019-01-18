# Exploration and Exploitation

> 강의 내용: <br>
>   Optimal Value function 학습이 되지 않았을 때 계속 증가하는 regret을 해결 방법을 3가지 소개 <br>
> * Random Exploration Algorithm: 무작위로 action을 결정해서 state space를 explore한다.<br>
> * Optimism in the Face of Uncertainty: Uncertainty를 정의하고 이를 기준으로 action을 결정해서 state space를 explore한다.<br>
> * Information State Space

### Exploration vs Exploitation 방법

![](https://whikwon.github.io/images/david_silver/principles.png)

### Multi-Armed Bandit 

팔이 여러 개 달린 슬롯 머신에서 어떤 팔을 당겨야 가장 돈을 많이 벌까?

![](https://whikwon.github.io/images/david_silver/multi_armed_bandit.png)

### Regret

![](https://whikwon.github.io/images/david_silver/regret.png)

![](https://whikwon.github.io/images/david_silver/linear_regret.png)

#### Decaying ϵ-Greedy Algorithm
점진적으로 ϵ을 낮추어 0에 수렴하게 만들어준다. <br>
regret을 sub-linear하게 만들 수 있다. <br>
하지만, 어느 정도로 천천히(혹은 빨리) decaying 시킬 지에 대한 사전 지식이 필요하다


![Action들에 대해서 어느 정도 action-value(Q)를 가질지에 대한 확률 분포](https://whikwon.github.io/images/david_silver/optimism_uncertainty.png)

Action들에 대해서 어느 정도 action-value(Q)를 가질지에 대한 확률 분포가 위 그림과 같을 때

어떤 action을 선택해야 할까? 

Optimism in the Face of Uncertainty에서 얘기하는 것은 

(현재 가장 좋은 action(초록)이 아닌) 가장 잠재력이 있는 action(파랑)을 선택하라는 것


### UCB, Upper Confidence Bounds: uncertainty의 기준

예) 95% 신뢰구간의 upper bound 값을 통해 각 action의 잠재력을 정의 가능.

UCB로부터 greedy하게 action을 선택하면 현재 상황에 uncertainty를 고려했을 때의 최선의 action을 얻을 수 있다.

![](https://whikwon.github.io/images/david_silver/UCB.png)

아직 uncertainty를 나타내는 방법을 살펴보지 않았다. 방문 횟수에 따라 어떻게 분포를 나타내는지 살펴보자.

### Hoeffding’s inequality: uncertainty를 나타내는 방법

UCB와 ϵ-greey 알고리즘을 비교한 결과이다. UCB가 더 좋은 성능을 내는 것을 볼 수 있다.

![](https://whikwon.github.io/images/david_silver/UCB_vs_egreedy.png)

### Bayesian Bandits
위에서 본 내용은 reward 분포에 대한 prior가 없다는 가정에서 exploitation, exploration을 진행했다. 

그럼, reward 분포에 대한 prior를 가정하면 어떻게 될까?

Bayesian 접근 방법의 경우 prior 분포를 가정하고 

여기에 경험이 반영되는 식으로 진행이 되므로 처음에 p[R]의 prior를 가지고, 
history h<sub>t</sub>=a<sub>1</sub>,r<sub>1</sub>,...,a<sub>t−1</sub>,r<sub>t−1</sub>가 더해지면서 posterior 분포인 p[R|h<sub>t</sub>]로 update 된다.

prior 분포가 true reward 분포와 아주 유사하다면 점차적으로 posterior 분포는 true reward에 가까워질 것이다.


> reference <br>
[권휘의 한글 요약 9/10](https://whikwon.github.io/articles/2017-12/RL_Lecture9) <br>
[D. Silver Lec 9/10](http://www0.cs.ucl.ac.uk/staff/D.Silver/web/Teaching_files/XX.pdf)