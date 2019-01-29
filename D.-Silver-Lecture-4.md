# Model-Free Prediction
### 노트 요약
![kakaotalk_photo_2019-01-26-19-42-18](https://user-images.githubusercontent.com/19884408/51786326-f4afe780-21a5-11e9-932b-7d6e16560152.jpeg)

(cf1) =  True TD target   ... is unbiased estimate of v<sub>π</sub>(S<sub>t</sub>) 

![kakaotalk_photo_2019-01-26-19-42-28](https://user-images.githubusercontent.com/19884408/51786330-fbd6f580-21a5-11e9-91b4-af6fb9f39bd5.jpeg)
![kakaotalk_image_2019-01-26-20-11-23](https://user-images.githubusercontent.com/19884408/51786365-92a3b200-21a6-11e9-9b54-2bc25cbd6b87.jpeg)

geometric mean은 아니다. 합이 1인 weight.

> 강의 목적: MDP가 주어지지 않았을 때, 어떤 방법을 사용해서 value function을 정확하게 구할 수 있을까? <br>
강의 범위: Prediction과 Control([Lec 5](https://github.com/ickkim/DL/wiki/D.-Silver-Lecture-5)) 중 Predictions만 다룸<br>

* model-free란? <br>
MDP가 주어지지 않았을 때(model-free)를 의미 <br>
* 그럼 이 때 문제를 어떻게 해결할 것인가? MC와 TD가 해결 방법 중 하나<br>
* (Prediction은 policy evaluation을 다룸)  <br>
→ (value function을 구함) 


## A. Monte-Carlo Reinforcement Learning
* model-free인 MC method는 완전한 episode 경험으로부터 직접적으로 배움 <br>
* DP에서처럼 [bootstrapping](https://learningcarrot.wordpress.com/2015/11/12/%EB%B6%80%ED%8A%B8%EC%8A%A4%ED%8A%B8%EB%9E%A9%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC-bootstrapping/)을 하지 않으며 끝이 있는 episode에 대해서만 적용 <br>
* Prediction 방법은 `value == mean return` 으로 놓고 문제 풀기. <br> 
이전에는 mean이 아닌 expected return으로 했다고함.<br>

### value function을 구하기: 2가지 policy evaluation 방법 사용 <br>
1) First-Visit MC Policy Evaluation <br>
2) Every-Visit MC Policy Evaluation

## B. Temporal-Difference Learning
* model-free인 TD는 episode가 완전하지 않아도 되며 
* DP에서처럼 bootstrapping 을 사용.
* MC에서 G<sub>t</sub>(actual return) 사용하였으나, TD R<sub>t+1</sub>+γV(S<sub>t+1</sub>)(estimated return) 사용
![](https://whikwon.github.io/images/david_silver/MC_vs_TD.png)
![](https://whikwon.github.io/images/david_silver/driving_home.png)

## C. TD(λ)

* forward TD(λ)

* backward TD(λ)
   * eligibility

### MC vs. TD
![1](https://whikwon.github.io/images/david_silver/MC_vs_TD.png)
![2](https://whikwon.github.io/images/david_silver/MC_vs_TD2.png)


*  TD exploits Markov property
    *  Usually more ecient in Markov environments

*  MC does not exploit Markov property
    *  Usually more eective in non-Markov environments


> reference <br>
[권휘의 한글 요약 4/10](https://whikwon.github.io/articles/2017-11/RL_Lecture4) <br>
[D. Silver Lec 4/10](http://www0.cs.ucl.ac.uk/staff/D.Silver/web/Teaching_files/MC-TD.pdf)