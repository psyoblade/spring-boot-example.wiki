# 스프링 부트 실습

## 목표
* [완료] 스프링부트를 활용하여 간단한 API 서버 구성 (~5/9)
  - 프로젝트 초기화 및 스프링부트 프로젝트 구성을 바닥부터 타이핑 하여 작성
  - 덧셈, 뺄셈, 곱셈, 나눗셈 연산 API 엔드포인트 설계 및 개발
* [완료] 개별 엔드포인트의 성능 측정 기능을 구현 (~5/12)
  - 소요되는 시간을 반환하는 와쳐 기능을 추가
  - 동일한 요청이 들어오는 경우 캐싱을 하는 기능을 추가
* [완료] 흩어진 코드를 하나로 모으기 위해 AOP 를 적용하여 리팩토링 (~5/14)
  - AOP 개념에 대한 이해 및 정리
  - AOP 활용한 Aspect 개발 및 적용
* [실패] 멀티 프로젝트로 Aspect 와 Application 을 분리 (~5/16)
  - [spring-boot-for-dummies/multi-project](https://github.com/psyoblade/spring-boot-for-dummies/tree/master/multi-project) 참고
  - 그레이들 멀티 프로젝트를 통해 Aspect 파트는 별도의 라이브러리로 구현
  - API 서버는 외부 해당 Aspect 라이브러리를 참조하여 사용하도록 구성
  - private/psyoblade 브랜치를 통해 테스트해 보았으나, 프로젝트 참조를 통해서 Aspect 라이브러리를 찾을 수 없어 테스트에 실패
* [완료] 다른 프로젝트에서 해당 Aspect 연동 및 적용 예제 (~5/22)
  - 기존 API 서버에 참조 라이브르리를 활용하여 적용
  - 메소드 단위로 하게 할 지, 모든 메소드에 적용할 지에 대한 검토 필요함.
  - 기존 정적 연동을 LogRunningTime 클래스로, 동적 연동을 LogExecutionTime 으로 구성하여 테스트