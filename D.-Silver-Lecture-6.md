# Value Function Approximation

> 강의 내용:  tabular한 방식은 MDP가 커질 수록  state, action table을 과대해짐. <br>
             따라서 메모리 문제 해결하기위해 value function을 근사식으로 나타내보자 

### Value Function Approximation
Solve (Backgammon(1020), Go(10170), Helicopter(continuous)) with model-free method <br>
How to scale up? → value function을 근사하자!

![](https://whikwon.github.io/images/david_silver/value_approximation.png)<br>
* 메모리 문제를 해결
* True value function 값을 구하는 것이 아니라 수식으로 근사(일반화되는 특징) <br>
   → 직접 관찰하지 않은 데이터에 대해서도 예측을 가능

### Function Approximator 종류?
>주로 differentiable한 Linear combinations of features, Neural Network 사용 <br>
  and (training method that is suitable for non-stationary, non-iid data)

Q. iid?

# Incremental Methods(Policy Prediction)








> reference <br>
[권휘의 한글 요약 6/10](https://whikwon.github.io/articles/2017-12/RL_Lecture6) <br>
[D. Silver Lec 6/10](http://www0.cs.ucl.ac.uk/staff/D.Silver/web/Teaching_files/FA.pdf)