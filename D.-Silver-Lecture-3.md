# Planning by Dynamic Programming

## 노트 요약
![kakaotalk_photo_2019-01-26-19-42-09](https://user-images.githubusercontent.com/19884408/51786322-ecf04300-21a5-11e9-94db-b945473dcd8a.jpeg)
![kakaotalk_photo_2019-01-26-19-42-14](https://user-images.githubusercontent.com/19884408/51786325-f1b4f700-21a5-11e9-9bac-85c3e32c3649.jpeg)
![kakaotalk_photo_2019-01-26-19-42-18](https://user-images.githubusercontent.com/19884408/51786326-f4afe780-21a5-11e9-932b-7d6e16560152.jpeg)
![kakaotalk_photo_2019-01-26-19-42-23](https://user-images.githubusercontent.com/19884408/51786328-f7124180-21a5-11e9-8699-a6b246f9a06d.jpeg)

 

>**Q5**. DP는 bootstraping 한다고하는데....(model free는 그렇지 않고), bootstraping 뭔가요? <br>
A-1. 잇다른 state들의 value에 대한 추정을 기반으로 현재 state의 value를 추정 [curt park 자료 p80](https://www.slideshare.net/CurtPark1/dqn-reinforcement-learning-from-basics-to-dqn?qid=87e37baf-e15e-4d19-af5c-6a2fc84ae976&v=&b=&from_search=3)<br>
A0. 현재 state의 value의 estimate를 `다음 state의 value의 estimate`, V(S<sub>t+1</sub>) <br>
로 update하는 것을 bootstrapping 이라고 한다. <br> 
MC는 bootstrapping을 하지 않고 DP와 TD는 bootstrapping을 한다.<br><br>
A1. TL(시간차 학습)에서 설명, wikipedia.kr <br>
Richard Sutton 왈, 시간차 학습의 핵심 아이디어는 <br>
예측이 관측된 결과 뿐만이 아니라 미래에 대한 다른 예측에 잘 부합하도록 수정되도록 하는 것.<br>
이러한 과정은 부트스트랩이라고 불린다.<br><br>
A2. 통계학에서의 부트스트랩 (Bootstrap in statistics)<br>
일단 “bootstrapping”이란 용어는 통계학에서 사용된다. 이는 가설 검증(test)을 하거나 메트릭(metric)을 계산하기 전에 random sampling을 적용하는 방법을 일컫는다.<br>
A3. ML에서의 부트스트랩 (Bootstrap in machine learning)<br>
이 “bootstrapping”은 ML에서도 사용되며, 이는 랜덤 샘플링을 통해 training data를 늘리는 방법이다.
데이터가 편향이 심할 때, 적은 데이터 수를 늘이기 위해서 쓴다.

“bootstrapping”이 사용되는 경우로 데이터 셋(training set) 내의 데이터 분포가 고르지 않은 경우를 말할 수 있다.<br>
(ex. 대부분의 샘플이 A이고, 극소수만 B인 경우)<br>
출처: [2015년 일반인 개인 블로그](https://learningcarrot.wordpress.com/2015/11/12/%EB%B6%80%ED%8A%B8%EC%8A%A4%ED%8A%B8%EB%9E%A9%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC-bootstrapping/)
![](https://learningcarrot.files.wordpress.com/2015/11/ozone.png)
> overfitting 막는 용도<br>
회색으로 표시된 각각의 model은 overfit되어 있지만,<br>
그들의 평균으로 이루어진 빨간선은 더 안정적이다. <br>
(출처: Wikipedia/Bootstrap_aggregating)


>**Q0**. DP에서는 MRP만? action을 greedy하게 하니 MDP일 것 같은데, 전반에서는 v function만 보다가 policy improvement에서 q function도 보기 시작함.<br>
(trivial) Q1. 교재 중 발췌: "Control: MDP가 주어졌을 때 optimal value function(v<sub>∗</sub>)과 optimal policy(π<sub>∗</sub>)를 구하는 것. 최종 목적인 optimal solution을 구할 수 있다." <br>
(trivial) Q1-a. control은 최적값 찾는 것임 <br>
(그런 것 같기도 한데.. control이란 게 꼭 그런건가요? 단어 뜻 그대로 optimization의 목적 아닌가?) <br>

* * *
### version 1
* * *
## Policy Evaluation
1) Iterative Policy Evaluation <br>
policy π에 대해 평가를 하기 위해서 value function을 구한다. 방법은 iterative application of Bellman expectation backup 을 사용한다. 아래 그림을 보면 쉬운데 Bellman equation에 따라서 순서대로 one-step lookahead 방식으로 value function을 구하는 방법이다. (v<sub>1</sub>→v<sub>2</sub>→...→v<sub>π</sub>) 순서대로 처리하므로 synchronous backup의 형태로 진행이 된다. <br>

>Q2. (영어 단어) 어떤 점에서 synchronous backup? 순서대로 해서? 순서대로 안할때 asynchronous? <br>
 A. ( 전체 states를 매 스텝 다 업데이트 )

> (완전 무관) **Javascript에서 동기(Synchronous)와 비동기(Asynchronous) 개념** <br>
동기는 요청과 그 결과가 **동시에** 일어난다는 뜻입니다.<br>
다시 말하면, 어떤 객체 또는 함수 내부에서 다른 함수를 호출했을 때, 이 함수의 결과를 호출한 쪽에서 처리하면 동기입니다.<br><br>
비동기는 요청과 그 결과가 동시에 일어나지 않는다는 뜻이며,<br>
동기와 달리 어떤 객체 또는 함수 내부에서 다른 함수를 호출했을 때, 이 함수의 결과를 호출한 쪽에서 처리하지 않으면 비동기입니다.

> Q. backup? 뭘 뜻하는건가요? <br>
A. 어떤 state의 value, v(s<sub>t</sub>)를 미래의 state의 value, v(s<sub>t+i</sub>), i=1 또는 다른 값)로 update하는 것 <br>
from [권휘 블로그 4강 Model Free Prediction](https://whikwon.github.io/articles/2017-11/RL_Lecture4) 

![](https://whikwon.github.io/images/david_silver/iterative_policy_evaluation.png)

>Q3. 마지막 식은 matrix 곱으로 써본 건가요? 저렇게 되나요? ([Lecture 2 확인 요](https://github.com/ickkim/DL/wiki/D.-Silver-Lecture-3/_edit)) (맨 윗 부분 추가할 부분으로 안들어가 있음)

예시2) policy evaluation을 통해서 value function의 참 값을 구할 수 있는지 살펴보는 예제이다. 4×4 바둑판에서 총 16개의 state와 4개의 action(좌,우,상,하)로 이루어져 있다. 이 때 왼쪽 위 모서리, 오른쪽 아래 모서리로 나가는 문제를 풀며 매 움직임 당 reward를 -1로 준다. policy는 uniform random으로 주어진다.

이 때, 주어진 조건에서 Bellman equation v<sub>k+1</sub>(s)=∑<sub>a∈A</sub>π(a|s)(R<sup>a</sup><sub>s</sub>+γ∑<sub>s′∈S</sub>P<sup>a</sup><sub>ss′</sub>v<sub>k</sub>(s′)) 을 풀면 아래와 같이 value function의 참 값을 구할 수 있게 된다. 그리고 이를 통해서 optimal policy도 구할 수 있게 된다.

![](https://whikwon.github.io/images/david_silver/gridworld.png)
![](https://whikwon.github.io/images/david_silver/gridworld2.png)

아래 세 개는 벌써 3번의 iterations만에 optimal policy에 수렴했음을 얘기하는 듯.

## Policy iteration
평가는 위와 마찬가지로 value function을 통해서 진행하고 <br>
개선은 value function에서 action을 greedy하게 택하는 방식을 취한다. 


그림으로 나타내면 아래와 같은데 어떤 v,π에서 시작하든 iteration을 통해서  <br>
`optimal policy`, `optimal value function`에 도달할 수 있다.

![](https://whikwon.github.io/images/david_silver/policy_iteration.png)


![](https://whikwon.github.io/images/david_silver/policy_improvement.png)

Q. 두번째 식에서 LHS π' 들어간 것. 다음 스텝(successor)을 보기 때문에 /'/이 들어간 건지? 아님 그냥 optimal하다는 뜻의 /*/ 대신 쓴 건지? 근데 s'이 아니라 π'(s)이니까 π에서 한단계 optimal하게 업그레이드 하는 것을 말하는 듯

![](https://whikwon.github.io/images/david_silver/jacks_car.png)

## Value iteration
* optimal policy π를 구하는 것을 목적

*  iterative application of Bellman optimality backup 을 사용

![](https://whikwon.github.io/images/david_silver/value_iteration.png)

* 'policy evaluation을 어느 정도 한 뒤에 구한 value function을 바탕으로 policy를 구할 수 있지 않을까?' 라는 생각을 할 수 있다. <br>
(small gridworld의 경우 k=3일 때 policy를 구하면 최적의 policy를 얻을 수 있었다.) <br>
그렇게 해서 나온 것이 value iteration 이다.

*  그래서 value iteration이 policy iteration과 다른 점
     * value에 대해서만 iteration하고 마지막에 한 번만 policy를 결정하므로 과정 중간에 explicit policy는 없다
     * 수렴되지 않은 중간 value function을 통해서 policy를 구할 수 없다.

![](https://whikwon.github.io/images/david_silver/shortest_path.png)



## Dynamic Programming Algorithms

지금까지의 요약 
![](https://whikwon.github.io/images/david_silver/DP_algorithms.png)

## Extensions to Dynamic Programming
*
*
*

## Contraction Mapping

* Iterative policy evaluation converges on v<sub>π</sub>

* Policy iteration converges on v<sub>*</sub>

* Value iteration converges on v<sub>*</sub>

> reference <br>
[Inflearn](https://www.inflearn.com/course/%EA%B0%95%ED%99%94%ED%95%99%EC%8A%B5/planning-by-dynamic-programming/) <br>
[권휘의 한글 요약 3/10](https://whikwon.github.io/articles/2017-11/RL_Lecture3) <br>
[D. Silver Lec 3/10](http://www0.cs.ucl.ac.uk/staff/D.Silver/web/Teaching_files/DP.pdf)