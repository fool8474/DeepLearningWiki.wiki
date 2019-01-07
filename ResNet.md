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

