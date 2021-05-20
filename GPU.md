
### Admin
- 1번 컴퓨터 [SHSongs](https://github.com/SHSongs) 
- 2번 컴퓨터 [Ldoun](https://github.com/Ldoun)
- 3번 컴퓨터 [SHSongs](https://github.com/SHSongs) 

### 접속 방법
windows10 환경을 기준으로 푸티나 power shell 을 이용해 부여받은 계정으로 접속한다. 


기본적으로 python 과 pytorch가 설치되어 있으며 
이외의 라이브러리가 필요할 경우에는 docker로 bash를 실행시켜 사용한다. 

사용하기전 ```nvidia-smi``` 명령어를 이용해 gpu를 사용중인지 확인한다. 

상시 전원이 아니기 때문에 평일 기준 7시 부터 22시 까지 사용할 수 있다. 

gpu server를 사용하는 사람이 많지 않기 때문에 
4개의 Quadro RTX 5000을 모두 활용하는 코드를 작성하고.
dram 256gb이기 때문에 dataset을 ssd에서 가져오는 것이 아닌 미리 dram에 적재시켜두는 코드를 작성한다. 

ssd는 1tb이기 때문에 불필요한 파라미터 저장은 자제하고 학습이 끝나면 파라미터를 자신의 기기로 옮긴다. 이때 ```scp```를 이용할 수 있다.


reboot나 위험하다고 생각되는 작업이 필요할 시 먼저 서버 관리자한테 문의한다.  


도커로 작업 할 시 컨테이너는 삭제될 위험이 있으므로 
소스코드, 파라미터, 데이터셋을 마운트해 사용한다. 



```
/home/부여받은 계정/프로젝트 이름/ 
```
이런 구조로 자료를 관리하고 있으며

```
/home/공용계정/dataset/ 
```
이런식으로 공용 dataset을 관리중이다.


