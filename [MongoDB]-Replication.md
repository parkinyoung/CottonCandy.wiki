3.1 몽고디비의 복제
 - 몽고디비는 Raft모델, Secondary는 쓰기를 할 수 없다.
 - Secondary에 데이터를 쓰고 싶을 경우, Local이라는 디비에 저장하면 Secondary가 쓸 수 있고, Local 디비는 복제가 되지 않는다.

3.2 Replica Set 구성
 - mysql은 secondary를 읽기로 사용하고 싶으면, secondary끼리 엘포를 묶어서 특정 도메인을 호출하는 형식으로 해야되는데, 
몽고디비는 이 기능이 옵션으로 가능
 - primary옵션 : 읽는 정보를 최신으로 하고 싶을떄, 읽기도 primary로 쓰기도 primary로 (defalutMode)
 - secondaryPreferred(권장) : 읽을려는 데이터가 Secondary에 없을 경우 Primary에 가서 읽는 것
 - nearest : 네트워크 속도 빠른거 우선

3.2 Replica Set 구성_정족수
 - 투표가능 서버는 7대로 제한, 하트비트에 대한 부담 때문,
 - primary가 되는 조건 : 어떤 하나의 Sencondary서버가 내가 primary 한다고 손들면,  o/x로 응답을 주고(답한 모든 Sencondary는 무조건 찬성해야함) 과반수 이상이 참여해야지 Primary로 등록됨
 - 과반이 넘는 Secondary와 통신이 안되면 스스로 Primary를 내려놓음
 - splits brain 문제(프라이머리가 두개 이상 생성되는 경우)때문에 과반의 조건이 붙음

3.2 Replica Set 구성_아비터
  - 실제 복제를 가지고 있지 않지만, 투표만 해주는 역할, 하지만 물리적으로 분리는 꼭 필수로 해야함

3.3 Primary 선출
  - 선출시도시 증가되는 숫자
  - 선출과정이 중복되면 중복된 선출은 모두 무효가 되고 다음 숫자로 넘어간다
  - 선출조건 => 문서 참고

3.3 Primary 선출_롤백

  - Primary가 죽었을때, 프라이머리만 가지고 있었던 데이터를 복구하는법
```
1. 원조 Primary가 Secondary로 떳을 때, Primary에서 받아오다가 다른부분이 있으면 본인걸 롤백하고 현재 Primary의 oplog를 받아적용.
2. 원조 Primary는 롤백내용을 rollback 디스크에다가 저장
3. 롤백내용은 수동으로 처리해야함
```
 - OPLOG 는 capped collection (설정된 OPLOG 사이즈 이상으로 넘어갈시 잘라냄). 그러므로 원조 Primary를 Secondary로 빠르게 띄워야지 위의 기능으로 복구가 가능함. 4.0 이상 부터는 oplog의 리밋이 없어서 복구가 용이하다.

3.4 복제 프로세스
 - 몽고 디비는 멀티 스레드를 이용해서 oplog를 보고 복제를 진행하기 때문에 복제지연은 거의 없음, 걍 없음, 이정도가 되려면 primary에서도 문제가 발생하고 있는 수준의 상황임
 - 가지고 온 oplog 를 통해서 자신의 데이터를 업데이트만 하는게 아니라 자신의 oplog도 똑같이 써서 다른 Secondary가 복제를 할수 있도록 함.
 - 기본적으로 한쓰레드당 한번에 5000개의 로그를 가져오고, 16개의 멀티 쓰레드를 가짐
 - 멀티쓰레드로 동작하기 때문에 덜 쓰여진 상태의 oplog 를 읽어 갈수 있으므로 oplog에 글로벌 락을 걸어버리는 방식을 이전엔 사용, 미묘하지만 오래걸렸음. 이런문제가 4.0에서 개선되어서 글로벌 락을 사용하지 않고, oplog chunck의 timestamp 값을 사용해서 그 당시의 스냅샷을 읽음 (최신 상태는 아니겠지만 지연없이 가져갈수 있고, 최신상태도 빠르게 다시 가져갈꺼니)

3.4 복제 프로세스_Read Concern
 - linearizable : 서버하나가 죽었을 경우에, 문제가 되므로 사용 x, 모든 레플리카가 가지고 있는 데이터만 보여주는 옵션.
 - majority 가 local보다 속도가 느림.
 - majority, local 중 선택해서 사용, 하면 되는데, 업무할떄는 꼭필요한경우아니면 local을 쓰라고 권장중


3.5 IDC DR
 - IDC 도 3개로 => 짝수로 mongoDB 노드를 만들기 위해서 
 - 서버 한대가 죽었을때는 같은 IDC에 있는 몽고노드를 primary로 만들고 싶을때, 우선순위를 이용하는 방법 밖에 없음
 - 메뉴어리 페일오버 vs 강종 : 정상적인 페일오버하면 데이터 유실없음(oplog를 반영하고 secondary가됨), 강종은 있음
 - 우선순위가 높은 sencondary가 올라와서 현재 primary를 넘겨줘야되는 상황에서는 데이터 유실이 발생(강종과 비슷하게)
   => 요부분은 Menuary Failover 처럼 픽스 하겠다고 했으나 아직 적용이 안되있음.