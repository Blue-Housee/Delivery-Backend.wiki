# 프로젝트 이름
Blue House 배달 서비스

# 프로젝트 소개
Blue House 배달 서비스는 코드의 가독성과 유지보수성을 높이고, 안정적인 서비스 운영을 목표로 한 배달 시스템입니다.
저희 팀은 효율적인 개발 프로세스를 위해 일관된 코드 스타일, 철저한 예외 처리, 코드 최적화에 집중하였습니다.

🎯 기술적 목표

✔ 일관된 코드 스타일 유지 ➝ 팀원 간의 협업을 원활하게 하고 유지보수성을 높이기 위해 코드 스타일을 통일하고 Best Practice를 적용했습니다.

✔ 철저한 예외 처리 ➝ 예상치 못한 오류로 인한 서비스 중단을 방지하기 위해 전역 예외 처리를 적용하고, 사용자에게 의미 있는 에러 메시지를 반환하도록 개선했습니다.

✔ 코드 간소화 및 최적화 ➝ 중복된 로직을 제거하고 공통 모듈화를 진행하여 코드 복잡도를 줄이고, 성능을 개선했습니다.

✔ 안정적인 인증 및 권한 관리 ➝ Spring Security와 JWT를 활용하여 안전한 사용자 인증 및 접근 제어를 구현했습니다.


# 개발 환경 소개
| 분류 | 상세 |
| ------------ | ------------- |
| IDE | IntelliJ |
| Language | Java 17 |
| Framework | Spring Boot 3.4.2 |
| Repository | PostgreSQL 17.2, H2 In-memeory |
| Build Tool | Gradle 8.8 |
| DevOps - dev |  채우기  |

# 프로젝트 실행 방법

<details>
<summary>프로젝트 실행 방법</summary>

## 1. 필수 환경 설정

### 1.1 필수 설치 프로그램

- **JDK 17** 이상
- **PostgreSQL 15** 이상
- **Gradle** (프로젝트 내 포함)
- **IntelliJ IDEA**
### 1.2 환경 변수 설정

`.env.properties` 파일을 프로젝트 루트 디렉토리에 생성한 후, 아래 정보를 입력합니다.

```
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/{DB_NAME}
SPRING_DATASOURCE_USERNAME={DB_USERNAME}
SPRING_DATASOURCE_PASSWORD={DB_PASSWORD}
SPRING_JPA_DATABASE_PLATFORM=org.hibernate.dialect.PostgreSQLDialect

JWT_SECRET_KEY={JWT_SECRET_KEY}

ADMIN_TOKEN={ADMIN_TOKEN}

# Gemini
gemini.api.url={GEMINI_URL}
gemini.api.key={GEMINI_KEY}
```

(해당 설정은 `application.properties`에서 로드됩니다.)

## 2. 프로젝트 빌드 및 실행

### 2.1 Git 저장소 클론

```sh
git clone https://github.com/Blue-Housee/Delivery-Backend.git
cd Delivery-Backend
```

### 2.2 데이터베이스 설정

PostgreSQL에서 새로운 데이터베이스를 생성합니다.

```sql
CREATE DATABASE mydb;
```

### 2.3 프로젝트 실행

터미널에서 아래 명령어를 실행합니다.

```sh
./gradlew bootRun   # Gradle 사용 시
```

**( `docker-compose` 설정이 필요할 수도 있으므로, 관련 내용은 이후 추가될 수 있습니다.)**

## 3. API 테스트 방법

- **Swagger UI** 제공: `http://localhost:8080/swagger-ui.html`
</details>


# 설계 산출물
- [테이블 명세서](https://github.com/Blue-Housee/Delivery-Backend/wiki/%ED%85%8C%EC%9D%B4%EB%B8%94-%EB%AA%85%EC%84%B8%EC%84%9C)
- [ERD](https://github.com/Blue-Housee/Delivery-Backend/wiki/%ED%85%8C%EC%9D%B4%EB%B8%94-%EB%AA%85%EC%84%B8%EC%84%9C)
- [API 명세](https://github.com/Blue-Housee/Delivery-Backend/wiki/API-%EC%84%A4%EA%B3%84%EB%8F%84)
- [인프라 설계도](https://github.com/Blue-Housee/Delivery-Backend/wiki/%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%84%A4%EA%B3%84%EB%8F%84)
- [Convention](https://github.com/Blue-Housee/Delivery-Backend/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%BB%A8%EB%B2%A4%EC%85%98)
- [GitHub Project URL](https://github.com/Blue-Housee/Delivery-Backend)

# 개발 산출물
- 트러블 슈팅
  - [트러블 슈팅 #1 : Test Code 통합 오류 해결](https://github.com/Blue-Housee/Delivery-Backend/wiki/%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85-%231-:-Test-Code-%ED%86%B5%ED%95%A9-%EC%98%A4%EB%A5%98-%ED%95%B4%EA%B2%B0)
  - [트러블 슈팅 #2 : EC2 Blue-Green Deployment 무중단 배포 문제 해결 사례](https://github.com/Blue-Housee/Delivery-Backend/wiki/EC2-%ED%99%98%EA%B2%BD%EC%97%90%EC%84%9C-%EB%AC%B4%EC%A4%91%EB%8B%A8-%EB%B0%B0%ED%8F%AC-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)
  - [트러블 슈팅 #3 : 삭제된 유저의 로그인 및 활동 차단](https://github.com/Blue-Housee/Delivery-Backend/wiki/%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85-:-%EC%82%AD%EC%A0%9C%EB%90%9C-%EC%9C%A0%EC%A0%80%EC%9D%98-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EB%B0%8F-%ED%99%9C%EB%8F%99-%EC%B0%A8%EB%8B%A8)
  - [트러블 슈팅 #4 : 상위 권한자의 정보 수정 차단](https://github.com/Blue-Housee/Delivery-Backend/wiki/%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85-:--%EC%83%81%EC%9C%84-%EA%B6%8C%ED%95%9C%EC%9E%90%EC%9D%98-%EC%A0%95%EB%B3%B4-%EB%B3%80%EA%B2%BD-%EC%B0%A8%EB%8B%A8)
- 공통 관심 사항
  - [공통 관심 사항 #1 : Entity 관련 코드 컨벤션 정립](https://github.com/Blue-Housee/Delivery-Backend/wiki/%EA%B3%B5%ED%86%B5-%EA%B4%80%EC%8B%AC-%EC%82%AC%ED%95%AD-%231-:-Entity-%EA%B4%80%EB%A0%A8-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%A0%95%EB%A6%BD)
  - [공통 관심 사항 #2 : 일관된 응답 반환을 위한 공통 응답 객체 정의](https://github.com/Blue-Housee/Delivery-Backend/wiki/%EC%9D%BC%EA%B4%80%EB%90%9C-%EC%9D%91%EB%8B%B5-%EB%B0%98%ED%99%98%EC%9D%84-%EC%9C%84%ED%95%9C-%EA%B3%B5%ED%86%B5-%EC%9D%91%EB%8B%B5-%EA%B0%9D%EC%B2%B4-%EC%A0%95%EC%9D%98)
  - [공통 관심 사항 #3 : 인가코드 최적화](https://github.com/Blue-Housee/Delivery-Backend/wiki/Spring-Security-%EC%9D%B8%EA%B0%80-%EC%BD%94%EB%93%9C-%EC%B5%9C%EC%A0%81%ED%99%94:-@PreAuthorize-vs.-AOP-%EC%BB%A4%EC%8A%A4%ED%85%80-%EA%B5%AC%ED%98%84)
- 테스트 코드
  - [작성된 전체 테스트 코드 수](https://github.com/Blue-Housee/Delivery-Backend/wiki/%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BD%94%EB%93%9C-%EC%A7%91%EA%B3%84)
  - [계층별 테스트 코드 작성 전략](https://github.com/Blue-Housee/Delivery-Backend/wiki/%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BD%94%EB%93%9C-%EC%9E%91%EC%84%B1-%EC%A0%84%EB%9E%B5)

- [설계 대비 API 구현률](https://github.com/Blue-Housee/Delivery-Backend/wiki/API-%EA%B5%AC%ED%98%84%EB%A5%A0-%EC%A7%91%EA%B3%84)

- 개발 측면에서 우리 조가 잘한 것들


# 시스템을 발전 시키기 위해 더 해본다면?

# 협업 시 우리조가 잘한 것들

# 협업 시 아쉽거나 부족했던 부분들

# 팀원 소개
## 🧑‍💻 재은 (Leader)
- **User Management**: 사용자 관리 및 인증/인가 기능 구현 (CRUD 및 검색)

---

## 🏪 태웅 (Member)
- **Store Management**: CRUD 및 검색 기능
- **Category Management**: CRUD 및 검색 기능

---

## 📝 경목 (Member)
- **Review Management**: CRUD 및 검색 기능
- **Delivery Address Management**: CRUD 및 검색 기능

---

## 💳 대중 (Member)
- **Order Management**: CRUD 및 검색 기능
- **Payment API**: 결제 관련 API 구현

---

## 🍽️ 민주 (Member)
- **Menu Management**: CRUD 및 검색 기능
- **AI API 활용**: 메뉴명과 설명 추천 로직 구현
