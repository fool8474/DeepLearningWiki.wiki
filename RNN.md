## RNN을 해봅시다  
참고  
[http://aikorea.org/blog/rnn-tutorial-1/](http://aikorea.org/blog/rnn-tutorial-1/)  

RNN은 루프가 들어있고, 과거의 데이터가 미래에 영향을 줄 수 있는 구조이다.  
RNN의 성과 대부분은 LSTM이 이뤄냈다. LSTM 개짱짱  

### Bidirectional RNN  
시간 스텝 t에서 출력값이 앞뒤 스텝으로 영향을 받는다! 영어는 앞뒤로 봐야 문맥이 파악되는 어려운 언어라서 이걸 써야한다고 한다. RNN에서 확장되어, 두 개의 RNN이 동시에 존재하고 출력값은 두 RNN의 hidden state에 모두 의존하도록 계산된다.  
![image](https://user-images.githubusercontent.com/28250401/50758774-7c40bf80-12a6-11e9-9d95-0bc0f4cb20d0.png)  

### Deep Bidirectional RNN  
Bidirectional RNN과 비슷하나, 매 시간 스텝마다 여러 Layer가 있다. 얘네는 학습할 수 있는 Capacity가 크다. (데이터도 더 많이 필요)  
![image](https://user-images.githubusercontent.com/28250401/50758830-a5615000-12a6-11e9-801d-cf07c11156bc.png)  

### LSTM 네트워크
Long short-term memory  
RNN의 뉴런 대신 메모리 셀이라는 구조를 사용. 입력값으로 이전 state![image](https://user-images.githubusercontent.com/28250401/50758886-d17cd100-12a6-11e9-8495-7213870759fb.png)와 현재 입력값![image](https://user-images.githubusercontent.com/28250401/50758905-dc376600-12a6-11e9-97d5-fdd324853dae.png)을 입력으로 받는다.  
[https://brunch.co.kr/@chris-song/9](https://brunch.co.kr/@chris-song/9)

RNN은 한계가 있다. 문장 표현의 갭이 크면, RNN은 두 정보의 문맥을 연결하기 힘들다. [장기 의존성 문제]  
ex) I grew up in France, I speak fluent ***를 할때, 우리는 ***를 위해 France라는 단어가 필요한데 이 거리가 멀고, 컴퓨터는 안타깝게도 이 문맥을 연결하는게 힘들다!  
#### 하지만 해냈다 LSTM 이 문제점  
LSTM은 기본적으로 오랫동안 정보를 기억하고 있다.  
![qqqq](https://user-images.githubusercontent.com/28250401/50759475-721fc080-12a8-11e9-8f34-1ba9516ca6ae.PNG)  
노랑 사각형은 Neural Network Layer이고 빨간 원은 Pointwise Operation(점단위 연산 ex)벡터 더하기 연산), 합쳐지는 선은 Concatenate(집중), 나눠지는 선은 Copy이다.  
  
### LSTM의 핵심 아이디어
저기서 노란 네모 기호는 시그모이드 레이어임. 0 혹은 1 값 출력, 각 구성요소 얼마나 영향주는지 결정해준다. 1 = 영향 ㄱㄱ 

