# Sentry

## 요구사항

로깅으로 단순한 에러 트랙킹을 넘어서, API 트랜잭션 마다 얼마만큼의 시간이 걸렸는지와 실패 정도를 분석하고 싶다.   
어느정도는 구현할 수 있겠지만, 구현에 시간이 소요된다는 문제점 외에도 요청이 몰려 WAS까지 오지도 못하고 실패할 경우, 로깅을 남기기 힘들다.

## Sentry

Sentry는 다음과 같은 정보를 제공해준다.

#### 상세한 Error tracking
<img width="1478" alt="스크린샷 2023-08-27 오후 3 57 20" src="https://github.com/woowasap/ASAP/assets/62425964/6be45492-cf4c-4082-b531-23615b3b3ade">
   
   
#### API별 performance   
<img width="1478" alt="스크린샷 2023-08-27 오후 3 58 05" src="https://github.com/woowasap/ASAP/assets/62425964/fa6f89dd-a5bb-4666-84ac-dcf4c4d42ce6">

## 문제점

> Sentry를 사용하면 결국 네트워크 비용이 한번 더 증가하는것이므로, 성능에 악영향을 미칠 수 있다.

performance는 traces-sample-rate 와 같이 센트리 설정을 조절하면서, 얼마만큼의 정보를 트랙킹할지 조절하면서 설정 가능할 것 같고,   
에러의 경우, BadRequest는 보내지 않는등 진짜 에러 상황만 sentry로 보내는 방식으로 해결할 수 있을것 같다. 
