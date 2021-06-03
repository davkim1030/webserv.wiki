# Config file 규칙

- 파일의 마지막은 반드시 뉴라인으로 끝내야함
- ;와 # 뒤는 주석으로 처리됨
- 한 줄에 {}가 들어가있으면 찾지 못함
- 블럭의 앞에는 반드시 이름이 있어야함
- 추가 규칙은 진행 상황에 따라 처리하기 어려울 경우 작성

# Config 클래스 사용 방법

## ServerConfig
- 모든 정보를 묶고 있는 인스턴스 형 객체
- 사용하려는 스코프 내부에서 Serverconfig::getInstance() 의 형식으로 호출 가능

###  내부의 Server 정보를 얻어오는 방법
- std::vector<Server> server = Serverconfig::getInstance()->getServers()
- server에 종속되는 변수 확인 방법
  - ㅇㄴ