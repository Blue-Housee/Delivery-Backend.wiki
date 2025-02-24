# 문제 상황
> 각 도메인의 테스트 코드를 개별적으로 실행하면 정상적으로 동작하지만, 모든 도메인의 테스트를 한 번에 실행하면 실패하는 문제가 발생함. 
> 또한, QueryDSL과 연관된 테스트 코드는 매 실행 전에 clean 작업을 수행해야만 테스트가 성공하는 현상이 나타남.

# 원인 파악

- QueryDSL 설정 문제: QueryDSL이 빌드될 때마다 동일한 엔티티 파일을 중복 생성하도록 설정되어 있었음.
- 전역 변수 사용: User 등 테스트 케이스에서 공통으로 사용하는 변수를 전역 변수로 선언하여 사용함.
- 테스트 실행 순서 의존성: 특정 테스트가 실행 순서에 의존하여 동작하도록 작성됨. 빌드 시 실행 순서가 바뀌면 정상 동작하지 않음.
- 테스트 데이터 간섭 문제: 다른 도메인의 테스트 데이터가 테스트용 DB에서 제거되지 않아 간섭이 발생함.

# 해결 과정

## 문제 해결

### 1. QueryDSL 설정 변경
  - 빌드할 때마다 동일한 엔티티 파일을 중복 생성하는 문제를 해결함.
  - 한 번 빌드된 엔티티가 존재하면 새로 생성하지 않고 기존 객체를 사용하도록 설정 변경.
![image](https://github.com/user-attachments/assets/f98f6a8f-5a12-41d2-a42a-ae4cf4f08e66)


### 2. 전역 변수 제거
  - 테스트 내부에서만 변수를 생성하고 사용하도록 변경하여 변수 간 간섭을 방지함.
![image](https://github.com/user-attachments/assets/e394a19b-ed78-4ea1-b2ed-37c770a9c75f)



### 3. 테스트 실행 순서 의존성 제거
  - 실행 순서와 무관하게 모든 테스트가 독립적으로 동작하도록 개선.
![image](https://github.com/user-attachments/assets/270ca8c2-da0b-4abd-bcfd-276d74412bf2)


### 4. 테스트 데이터 간섭 방지
  - teardown() 메서드를 활용하여 테스트 실행 전후에 DB를 초기화.
  - teardown() 메서드 내부에서 모든 테이블을 TRUNCATE하여 이전 테스트 데이터가 다음 테스트에 영향을 주지 않도록 처리함.
  - 연관 관계가 있는 테이블의 삭제 제약 조건을 일시적으로 해제한 후 삭제하고, 다시 원래 상태로 복구하는 방식으로 구현.
![image](https://github.com/user-attachments/assets/3726f681-51e7-409c-a049-2ef1ad6101a9)


## 코드 최적화
### 1. 테스트 데이터 초기화 모듈화
  - teardown()을 수행하는 클래스를 별도로 구현하여, 모든 테스트에서 상속받아 사용할 수 있도록 모듈화.


[IntegrationTestBase.java]

![image](https://github.com/user-attachments/assets/8853f192-20c0-495e-9423-31f7f358ebe6)

[DeliveryAddressServiceTest.java]

![image](https://github.com/user-attachments/assets/c32c6bc1-088a-413a-aef2-d5f10eea6288)



### 2. 테스트 코드 가독성 및 유지보수성 개선
  - 기존에 전역적으로 선언된 상수와 메서드를 별도의 클래스(FixtureGenerator)로 분리.
  - 테스트 코드에서는 테스트 로직에 집중할 수 있도록 구조를 단순화함.
![image](https://github.com/user-attachments/assets/f22b5f74-df9e-467c-a4f6-a50a35662928)



# 결과
✅ 도메인 간 테스트 데이터 간섭 문제를 해결하여 모든 테스트가 독립적으로 동작하도록 개선됨.

✅ 테스트 실행 순서와 무관하게 정상적으로 테스트가 동작하도록 수정됨.

✅ 테스트 코드의 가독성과 유지보수성이 향상됨.

이번 트러블 슈팅을 통해 테스트의 독립성을 보장하고, 향후 새로운 테스트 코드 추가 시에도 안정적으로 동작할 수 있도록 환경을 개선할 수 있었음.
