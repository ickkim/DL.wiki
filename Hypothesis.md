### Goal : 최적 성능 구조 합성 & 합성 경로 찾기(or 만들기)
0. (먼저) 원하는 성능을 `기하학적 기준`으로 도출하여 좋은 타겟 material을 합성해내다.

1. [AlphaFold](https://deepmind.com/blog/alphafold/)처럼 

      using vast ~genomic~ 합성반응 data to predict ~protein structure~ 역합성 경로. 


### deep RL 현황
Deep RL 온라인 응용에서는 게임 외에 별 특별한 게 ~안보이는 듯~ 적은 듯^^

### 타겟 material 현황
(어디)에서 발전이 병목되어있다.

### 역합성 현황
(어째서) 합성 경로 검색/선정이 (무엇)때문에 어렵다.

### 가설
1. 원하는 성능을 `기하학적 기준`으로 도출하여 `generative neural network`으로 좋은 타겟 material을 `생성` 가능하다.

   1.  repeatedly replaced pieces of a ~protein~ `material` structure with new ~protein~ `submaterial` fragments   

2. 역합성 경로 옵션 1: 역합성 경로를 90년대 ML 해결책 + RL + DNN + (RNN or CNN or GAN or Autoencoder)

3. 역합성 경로 옵션 2: AlphaFold에서 영감받은 +alpha한 해결책

   1.  off policy A3C

 
4. 그러나 추가된 아이디어는 전체적으로 simple하고, 구현이 용이했으면 좋겠다

   특히, AlphaFold에서의 아이디어를 유도되었을 경우, 기존의 방법에 덧붙이는 게 simple하거나, 기본 것을 더 simple하게 

(2, 3 좀 더 세분화/구체화)



#### Approach 1
여러 분야에서의 RL 접근 방향 중,

수학에서는 operation research쪽에서 발전.

경제학에서는 Bounded rationality에서 발전.

이 중에서 검증된 방법이면서 Deep RL에서 아직 쓰지 않은 방법 찾아보기.

#### Approach 2
향후 다룰 알고리즘 pseudo code 정리/개선

#### Approach 3
최적화 문제 eqn 마사지

#### AlphaFold
> we similarly hope that one day, AI breakthroughs will help us master fundamental scientific problems

![](https://storage.googleapis.com/deepmind-live-cms/images/Origami-CASP-181127-r01_fig4-method.width-1500.png)



