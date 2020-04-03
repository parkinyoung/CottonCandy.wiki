## 2.4 Docker의 작동 구조
### 컨테이너를 구획하하는 장치(namespace)
1. 컨테이너를 구획하하는 기술은 linux의 namespace기능을 이용
2. 모든 값들은 namespace 안에서 고유하게 생각되어짐
3. linux의 오브젝트들 앞에 namespace를 붙여줌
* PID namespace 
- 프로세스에 할당된 고유한 ID 
- namespace가 다른 프로세스끼리는 서로 접근할 수 없음
* Network namespace
- 네트워트 리소스(디바이스, ip주소, 포트번호, 라우팅 테이블, 필터링 테이블)를 namespace 마다 분리
- 호스트에서 특정 포트를 이미 사용중이더라도 컨테이너 안에서 동일한 포트를 사용할 수 있음
* UID namespace 
- uid, gid 를 namespace 독립적으로 가질 수 있음
- 권한레벨도 호스트 OS와 컨테이너를 다르게 가질수 있음 (Namespace에서는 root권한을 가지고 있더라도 host 내부에서는 부분권한만 지정할 수 있음)
 => 반대로도 적용이 되는지 궁금... root한테 접근 못하는 폴드를 만들수 있는지 확인하면 알수 있을것 같음
* Mount namespace
- namespace 내에서 만들어진 mount경로는 해당 namespace안에서만 접근가능함
- 
