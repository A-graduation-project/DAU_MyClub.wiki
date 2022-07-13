### Port Forwarding & AWS
- [Port Forwarding](https://ko.wikipedia.org/wiki/%ED%8F%AC%ED%8A%B8_%ED%8F%AC%EC%9B%8C%EB%94%A9) ; 외부 IP(도메인 등)를 통해 접속한 클라이언트가 특정 포트를 통하여 요청 시, 내부 IP로 보내 처리하는 것  
 -> ex) 노트북과 공유기 사이에 길을 만들고 이정표를 달아주는 것
- [AWS](https://ko.wikipedia.org/wiki/%EC%95%84%EB%A7%88%EC%A1%B4_%EC%9B%B9_%EC%84%9C%EB%B9%84%EC%8A%A4) ; Amazon Web Service  
 매번 port forwarding을 위한 설정이 번거롭고 복잡하기에 아마존에서 제공하는 web service 중 cloud computing service를 이용할 것

- Protocol ; 각 식당마다의 주문 방식이 정해진 것처럼 컴퓨터와 컴퓨터 사이에서도 통신 방식이 정해져 있는데 이에 관한 규약
  - http ; 서버와 클라이언트가 인터넷 상에서 데이터를 주고받기 위한 protocol
  - https ; http + 보안
  - mysql ; 
  - ssh ; 네트워크 상 다른 컴퓨터에 로그인 혹은 원격 시스템에서 사용하는 protocol
  - ftp ; 파일 전송 protocol
  - sftp ; ftp + 보안
- IP & Port
  - IP ; 위도, 경도(숫자 주소)
  - 도메인 ; 도로명 주소(쉬운 주소)
  - Port ; 직원용 문(Port), 손님용 문(Port) 등 용도에 따라 다른 Port가 존재  
  -> ex) http: 80, https: 443 ...