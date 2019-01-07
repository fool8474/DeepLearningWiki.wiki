## RNN을 해봅시다  
참고  
[http://aikorea.org/blog/rnn-tutorial-1/](http://aikorea.org/blog/rnn-tutorial-1/)  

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
