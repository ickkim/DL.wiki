# Planning by Dynamic Programming

[권휘의 한글 요약 3/10](https://whikwon.github.io/articles/2017-11/RL_Lecture3) <br>
[D. Silver Lec 3/10](http://www0.cs.ucl.ac.uk/staff/D.Silver/web/Teaching_files/DP.pdf)

## 궁금증
(무시 가능) Q1. 교재 중 발췌: "Control: MDP가 주어졌을 때 optimal value function(v<sub>∗</sub>)과 optimal policy(π<sub>∗</sub>)를 구하는 것. 최종 목적인 optimal solution을 구할 수 있다." <br>
(무시 가능) Q1-a. control은 최적값 찾는 것임 <br>
(그런 것 같기도 한데.. control이란 게 꼭 그런건가요? 단어 뜻 그대로 optimization의 목적 아닌가?) <br>

## 내용 정리
### Policy Evaluation
1) Iterative Policy Evaluation <br>
policy π에 대해 평가를 하기 위해서 value function을 구한다. 방법은 iterative application of Bellman expectation backup 을 사용한다. 아래 그림을 보면 쉬운데 Bellman equation에 따라서 순서대로 one-step lookahead 방식으로 value function을 구하는 방법이다. (v1→v2→...→vπ) 순서대로 처리하므로 synchronous backup의 형태로 진행이 되는데 나중에 asynchronous backup에 대해서도 살펴본다고 한다. <br>
Q2. (영어 단어) 어떤 점에서 synchronous backup? 순서대로 해서? 순서대로 안할때 asynchronous?

> cf) **Javascript에서 동기(Synchronous)와 비동기(Asynchronous) 개념** <br>
동기는 요청과 그 결과가 **동시에** 일어난다는 뜻입니다.<br>
다시 말하면, 어떤 객체 또는 함수 내부에서 다른 함수를 호출했을 때, 이 함수의 결과를 호출한 쪽에서 처리하면 동기입니다.<br><br>
비동기는 요청과 그 결과가 동시에 일어나지 않는다는 뜻이며,<br>
동기와 달리 어떤 객체 또는 함수 내부에서 다른 함수를 호출했을 때, 이 함수의 결과를 호출한 쪽에서 처리하지 않으면 비동기입니다.

![](https://whikwon.github.io/images/david_silver/iterative_policy_evaluation.png)

Q3. 마지막 식은 행렬 곱으로 써본 건가요? 저렇게 되나요? ([Lecture 2 확인 요](https://github.com/ickkim/DL/wiki/D.-Silver-Lecture-3/_edit))

예시2) policy evaluation을 통해서 value function의 참 값을 구할 수 있는지 살펴보는 예제이다. 4×4 바둑판에서 총 16개의 state와 4개의 action(좌,우,상,하)로 이루어져 있다. 이 때 왼쪽 위 모서리, 오른쪽 아래 모서리로 나가는 문제를 풀며 매 움직임 당 reward를 -1로 준다. policy는 uniform random으로 주어진다.

이 때, 주어진 조건에서 Bellman equation vk+1(s)=∑a∈Aπ(a|s)(Ras+γ∑s′∈SPass′vk(s′)) 을 풀면 아래와 같이 value function의 참 값을 구할 수 있게 된다. 그리고 이를 통해서 optimal policy도 구할 수 있게 된다.

![](https://whikwon.github.io/images/david_silver/gridworld.png)