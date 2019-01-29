# Markov Decision Processes
## 노트 요약
![kakaotalk_photo_2019-01-26-19-42-00](https://user-images.githubusercontent.com/19884408/51786075-a6e5b000-21a2-11e9-815b-ef874418958a.jpeg)


## Bellman eqn in matrix form
(추가)

## 1. Markov Decision Processes
![](https://whikwon.github.io/images/david_silver/markov_decision_process.png)

## 2. Policy
agent의 행동을 완전히 나타내며 time-independent(stationary)
![](https://whikwon.github.io/images/david_silver/policy.png)

## 3. Value function
MDP에서는 state-value function과 action-value function

두 가치함수는 `total **return**` 기대값을 그 값으로 한다.

![](https://whikwon.github.io/images/david_silver/value_function2.png)

## 4. Bellman Expectation Equation
action의 선택에 따른 분기를 고려하여,
v → q → v'→ q'



> reference <br>
[권휘의 한글 요약 2/10](https://whikwon.github.io/articles/2017-11/RL_Lecture2) <br>
[D. Silver Lec 2/10](http://www0.cs.ucl.ac.uk/staff/D.Silver/web/Teaching_files/MDP.pdf)
