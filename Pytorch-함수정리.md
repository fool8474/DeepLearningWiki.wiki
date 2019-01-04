# Pytorch의 알쏭달쏭한 함수를 정리합니다.

### device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
gpu 사용 가능시 cuda로, 아닐시 cpu로 설정되어, 연산시 .to(device)를 붙임으로써 GPU의 사용이 가능하게 함.  
