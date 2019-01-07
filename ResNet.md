### ResNet  
shortcut-connection와 pre-activation 이슈

뭔가 수학에 기반한 원리가 아닌 여러 경우의 수로 성능을 돌려봤더니... ~ 이러한 경우가 잘 나온다는 논지......

참고  
http://openresearch.ai/t/identity-mappings-in-deep-residual-networks/47  
https://m.blog.naver.com/laonple/220793640991  
https://kangbk0120.github.io/articles/2018-01/identity-mapping-in-deep-resnet  

### Shortcut_Connection
Gradient가 잘 흐를 수 있도록 Connection을 Skip하는 것. 이전 Step의 Gradient를 좀 더 잘 흐르게 만드려는 Long Term Short Memory(LSTM) 철학과 본질적으로 비슷하다.
![fse3ntq](https://user-images.githubusercontent.com/28250401/50749995-c9f90000-1285-11e9-8430-cd8d76b7632e.png)  

### pre-Activation
addition 이후에 ReLU를 취하던 부분을 제거하여 activation에 의해 zero-out되는 element를 줄여두었다는 것이다.  
fully pre-Activation이 가장 효과가 좋으나, 이것은 깊은 레이어로 가야 제대로 효력을 낸다.  
![image](https://user-images.githubusercontent.com/28250401/50750156-dcc00480-1286-11e9-8451-782d01e3568e.png)
![image](https://user-images.githubusercontent.com/28250401/50750139-cc0f8e80-1286-11e9-926f-8329c9dd5bb7.png)

### BottleNeck


