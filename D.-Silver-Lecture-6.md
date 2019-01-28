# Value Function Approximation

> 강의 내용:  tabular한 방식은 MDP가 커질 수록  state, action table이 과대해짐. <br>
             따라서 메모리 문제 해결하기위해 value function을 근사식으로 나타내보자 <br>
             feature vector x 설정, parameter vector w 찾아내는 듯.

> Q. w 뭐에요? 그냥 parameter vector로 찾아내서 에러 최소화 <br>
(본문 중) Parameter vector w gives value of each individual state. <br>
(이건 단편적인 발췌. 이 얘기 아닌 것 같음) 

### Value Function Approximation
Let's solve (Backgammon(1020), Go(10170), Helicopter(continuous)) with model-free method~! <br>
How to scale up? → value function을 근사하자~!

![](https://whikwon.github.io/images/david_silver/value_approximation.png)<br>
* 메모리 문제를 해결
* True value function 값을 구하는 것이 아니라 수식으로 근사(일반화되는 특징) <br>
   → 직접 관찰하지 않은 데이터에 대해서도 예측을 가능

### Function Approximator 종류?
>주로 differentiable한 Linear combinations of features, Neural Network 사용 <br>
  and (training method that is suitable for non-stationary, non-iid data)

>Q. iid?

# A.  Incremental Methods(Policy Prediction)

### 1.  Stochastic Gradient Descent 

![](https://whikwon.github.io/images/david_silver/SGD.png) <br>
>Q. SGD samples the gradient... 샘플하는 것 의미 <br>
위 그림에서 E<sub>π</sub>...평균값? 대신에 한 케이스 값을 쓴 것처럼 보임.


### 2. Linear Value Function Approximation <br>
먼저 Represent state by a feature vector, x(S).<br>
![](https://whikwon.github.io/images/david_silver/linear_value_approx.png)

> feature vector 예<br>
Distance of robot from landmarks <br>
Trends in the stock market <br>
Piece and pawn configurations in chess <br>

### 3.  Incremental Prediction Algorithms <br>
Supervisor 역할을 대신하는 target value <br>
![](https://whikwon.github.io/images/david_silver/supervisor_target.png)

### 4.  Monte-Carlo with Value Function Approximation <br>
![](https://whikwon.github.io/images/david_silver/MC_value_approx.png) <br>
> Q. 마지막 식 뭐한건지? 저게 linear MC  policy evaluation을 적용한 것?

### 5.  TD with Value Function Approximation <br>
TD-target은 biased 하지만 MC에 비해 variance가 작은 특징이 있다.<br>
![](https://whikwon.github.io/images/david_silver/TD_value_approx.png)

### 6.  TD(λ) with Value Function Approximation
* forward view: 전체를 다 본 뒤에 step 별로 가중치를 줘서 합친 값인 G<sup>λ</sup><sub>t</sub>을 target으로 supervised learning으로 value function을 학습

* backward view: 현재 상태에 영향을 미친 과거 상태의 빈도(x(S<sub>t</sub>))와 얼마나 최신 일인지에 대해 고려(γλE<sub>t−1</sub>)한 값을 target으로 supervised learning으로 value function을 학습

![](https://whikwon.github.io/images/david_silver/TD_lamb_value_approx.png)

### 7. Policy control with Value Function Approximation

Action-Value Function Approximation <br>
q에 대해서 위와 비슷하게 실시

> Q. 'λ 가 1일 때 MC(no bootstrap)', bootstrap에 대한 이해가 더 필요.<br>
  A. [Lecture3 맨 위](https://github.com/ickkim/DL/wiki/D.-Silver-Lecture-3)


### 8. Gradient TD <br>
* TD does not follow the gradient of any objective function
* This is why TD can diverge when off-policy or using non-linear function approximation
* Gradient TD follows true gradient of projected Bellman error

### Convergence of Prediction Algorithms
![](https://whikwon.github.io/images/david_silver/convergence.png)

### Convergence of Control Algorithms
![](https://whikwon.github.io/images/david_silver/gradient_TD.png)

# B.  Batch Methods
지금까지 gradient descent 방법을 통한 value function을 근사하는 예를 살펴보았다. 간단하게 experience를 sampling해서 gradient descent에 비례해서 update 시켜주는 방식인데 이렇게 진행할 경우에 experience를 1회성으로 쓰고 다시 불러오기 때문에 비효율적이다. 그래서 조금 더 효율적으로 하기 위해서 experience를 왕창 뽑아서 batch(training data)를 만드는 것이 필요하고 마찬가지로 gradient descent 방법으로 반복적으로 학습할 수 있게 된다.

* GD it is not sample efficient
* Batch methods seek to find the best fitting value function
* Given the agent’s experience (“training data”)

### 1. Least Square prediction
MSE와 동일한 방법(Least squares)으로 value function을 학습시킨다. <br>
이 때, 아래 식에서도 볼 수 있듯이 매 학습마다 batch 전체 를 사용한다.

### 2. Experience Replay

agent로부터 sampling한 batch 데이터 전체를 사용하는 것이 아니라 <br>
`batch에서 sampling 한 뒤 stochastic gradient descent로 학습하는 것`이 Experience replay 이다

![](https://whikwon.github.io/images/david_silver/experience_replay.png)


### 3. Experience Replay in DQN

* DQN에 experience replay가 fixed Q-targets와 함께 사용된다. 

* agent로부터 experience를 sampling해서 batch를 만들고 <br>
여기에서 일부 sampling(experience replay)해서 Q-learning target과 Q-network의 값을 구한 뒤 <br>
stochastic gradient descent로 학습하는 방법

![](https://whikwon.github.io/images/david_silver/DQN.png)


ex. DQN in Atari

![](https://whikwon.github.io/images/david_silver/DQN_atari.png)

![](https://whikwon.github.io/images/david_silver/DQN_stabilize.png)



### 4. Linear Least Squares Prediction

* Experience replay finds least squares solution

* But it may take many iterations

* Using linear value function approximation ˆv(s, w) = x(s)<sup>T</sup>w

* We can solve the least squares solution directly

![](https://whikwon.github.io/images/david_silver/linear_LS.png)


> reference <br>
[권휘의 한글 요약 6/10](https://whikwon.github.io/articles/2017-12/RL_Lecture6) <br>
[D. Silver Lec 6/10](http://www0.cs.ucl.ac.uk/staff/D.Silver/web/Teaching_files/FA.pdf)