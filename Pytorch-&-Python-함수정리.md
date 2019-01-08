# Pytorch & Python의 알쏭달쏭한 함수를 정리합니다.

### [https://pytorch.org/docs/0.4.0/index.html](https://pytorch.org/docs/0.4.0/index.html)  
Pytorch Documentation.

### device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
gpu 사용 가능시 cuda로, 아닐시 cpu로 설정되어, 연산시 .to(device)를 붙임으로써 GPU의 사용이 가능하게 함.  

-> 일반적으로는 .to(device)보다 .cuda()를 붙여 사용한다.!!

### enumerate(x)  
for문에 사용하면, 인덱스와 해당 원소의 값을 반환합니다.  
ex) for i, (images, labels) in enumerate(train_loader) :  
-> 0,[이미지0,라벨0], 1,[이미지1,라벨1], 2,[이미지2,라벨2], 3,[이미지3,라벨3] ...  
