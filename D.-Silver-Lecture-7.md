# Policy Gradient
### Policy-based RL 소개
![](https://whikwon.github.io/images/david_silver/value_policy_based.png)

### 장점 / 단점

![](https://whikwon.github.io/images/david_silver/policy_advantage.png)

### (Policy) Objective Function

최적화 문제를 푸는 방법으로 진행된다. So 목적함수를 정의하자.

아래 Objective Function ~4~3가지 후보가 설명되어 있다.

![](https://whikwon.github.io/images/david_silver/policy_objective_function.png)

###  Optimization
![](https://whikwon.github.io/images/david_silver/policy_optimization.png)

몇가지가 있지만 gradient descent가 효율적이므로 이에 대해서만 다룬다.

### Step 진행

보통 analytic하게 구하는 방법을 사용한다. numerical하게 구할 수도 있긴 한데 policy가 non-differentiable한 경우를 제외하곤 연산량도 너무 많고 정확하지도 않기 때문에 사용하지 않는다. (강의에서는 AIBO를 numerical한 방법으로 학습시키는 소개 정도만 한다.)

![](https://whikwon.github.io/images/david_silver/policy_gradient.png)

### Score Function
![](https://whikwon.github.io/images/david_silver/score_function.png)

*  Softmax로 policy를 나타내었을 경우 

![](https://whikwon.github.io/images/david_silver/softmax_policy.png)

*  Gaussian으로 policy를 나타내었을 경우

![](https://whikwon.github.io/images/david_silver/gaussian_policy.png)

#### Policy Gradient Theorem
one-step에서 multi-step MDP로 일반화하기 위해서 <br>
하나의 단기 reward보다 장기적인 관점에서 보는게 필요 <br>
∴ reward(r)를 action-value function(Qπ(s,a))으로 바꿔준다

![](https://whikwon.github.io/images/david_silver/PG_theorem.png)


#### Monte-Carlo Policy Gradient
policy gradient를 MC 방법으로 풀기

전체 episode를 살피면서 time step별 return(Gt)를 구한 뒤 update. 

![](https://whikwon.github.io/images/david_silver/MC_PG.png)

### Policy Gradient의 문제점
2가지 문제

1. 높은 variance

![](https://whikwon.github.io/images/CS294_problem_of_policy_gradient.png)

>Q. reward가 양수/음수값이 되는 것과 양수값만 있을 경우 variance가 어떻게 되는 것.... 

2. 느린 학습 속도: 위에서도 본 것처럼 value-based 대비 학습 iteration이 크게 필요했다

이유: [Peters & Schaal 2008](https://www.ncbi.nlm.nih.gov/pubmed/18482830)

이를 해결하기위해 natural gradient 방법을 도입한다.

# Actor-Critic
 Policy gradient에 Value-based를 섞어서 Policy gradient의 문제점들을 해결

##### 뭐가 달라졌나? <br>
* PG는 Q,π 모두 θ에 관한 식으로 update, 방향 모두 하나의 parameter

* 반면 Actor-Critic은 방향을 제시하는 action-value function Q<sub>π<sub>θ</sub></sub>를 <br>
  새로운 parameter w에 관한 식으로 근사해서 update 식과 방향에 대한 식을 분리

![](https://whikwon.github.io/images/david_silver/actor_critic.png)


> Q. 여러가지 time scale (MC, TD, …)?



> reference <br>
[권휘의 한글 요약 7/10](https://whikwon.github.io/articles/2017-12/RL_Lecture7) <br>
[D. Silver Lec 7/10](http://www0.cs.ucl.ac.uk/staff/D.Silver/web/Teaching_files/pg.pdf)