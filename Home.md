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
| DevOps - dev |  Docker, Docker-compose, GitHub Actions, AWS EC2, NGINX |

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

> ⚠️ **주의:** `.env.properties` 파일에는 보안이 필요한 정보(비밀번호, API 키 등)가 포함되므로, `.gitignore`에 추가하여 Git에 커밋되지 않도록 합니다.

이 파일은 `application.properties`에서 `@PropertySource("classpath:.env.properties")` 등의 설정을 통해 로드됩니다.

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
git clone https://github.com/Blue-Housee/Delivery-Backend.git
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

- **Swagger UI** 제공: `http://localhost:8080/swagger-ui/index.html`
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
  - [공통 관심 사항 #4 : 글로벌 예외 처리](https://github.com/Blue-Housee/Delivery-Backend/wiki/%EA%B3%B5%ED%86%B5-%EA%B4%80%EC%8B%AC-%EC%82%AC%ED%95%AD-%234-:-%EA%B8%80%EB%A1%9C%EB%B2%8C-%EC%98%88%EC%99%B8-%EC%B2%98%EB%A6%AC)
- 테스트 코드
  - [작성된 전체 테스트 코드 수](https://github.com/Blue-Housee/Delivery-Backend/wiki/%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BD%94%EB%93%9C-%EC%A7%91%EA%B3%84)
  - [계층별 테스트 코드 작성 전략](https://github.com/Blue-Housee/Delivery-Backend/wiki/%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BD%94%EB%93%9C-%EC%9E%91%EC%84%B1-%EC%A0%84%EB%9E%B5)

- [설계 대비 API 구현률](https://github.com/Blue-Housee/Delivery-Backend/wiki/API-%EA%B5%AC%ED%98%84%EB%A5%A0-%EC%A7%91%EA%B3%84)

- [개발 측면에서 우리 조가 잘한 것들](https://github.com/Blue-Housee/Delivery-Backend/wiki/%EA%B0%9C%EB%B0%9C-%EC%B8%A1%EB%A9%B4%EC%97%90%EC%84%9C-%EC%9A%B0%EB%A6%AC-%EC%A1%B0%EA%B0%80-%EC%9E%98%ED%95%9C-%EC%A0%90)


# 시스템을 발전 시키기 위해 더 해본다면?
[시스템 발전 방안](https://github.com/Blue-Housee/Delivery-Backend/wiki/%EC%8B%9C%EC%8A%A4%ED%85%9C-%EB%B0%9C%EC%A0%84-%EB%B0%A9%EC%95%88)
# 협업 시 우리조가 잘한 것들
-  **적극적인 의견 제시**: 팀원들이 서로 좋은 방법을 적극적으로 제시하며 협업한 점이 돋보였습니다. 예를 들어, BaseEntity를 활용하여 엔티티 간 공통 속성을 상속받도록 설계함으로써 유지보수성과 확장성을 높이는 방안을 논의하고 적용하였습니다.
- **트러블슈팅 과정에서의 협업:** 이슈가 발생할 때마다 팀원들이 함께 모여 문제를 분석하고 해결 방안을 고민하며 적극적으로 논의하였습니다. 이를 통해 문제 해결 속도를 높이고, 다양한 관점을 반영할 수 있었습니다.
- **체계적인 Git 관리:** Git 컨벤션(커밋 메시지, 브랜치명, PR 메시지 형식 등)을 통일하여 코드 히스토리를 명확하게 관리할 수 있었습니다.
- **소통 활성화:** 디스코드(자료 공유, 질문방 등)를 적극 활용하여 원활한 의사소통을 진행하였습니다.
- **Git과 디스코드 연동:** PR 발생 시 디스코드에서 즉시 확인할 수 있도록 자동 알림을 설정하여 리뷰 및 코드 병합 과정을 효율적으로 운영하였습니다.

# 협업 시 아쉽거나 부족했던 부분들
- **코드 리뷰 활성화 필요:** 코드 리뷰를 더 적극적으로 진행했다면, 서로의 코드를 보며 개선해야 할 점을 공유하고 피드백을 주고받고, 그 과정에서 코드 스타일과 문제 해결 방식을 배우며 성장할 기회가 많았을 텐데, 코드 리뷰가 충분히 이루어지지 못한 점이 아쉬웠습니다.
- **초기 환경 설정 개선:** 프로젝트 초기에 Docker Compose를 활용하여 컨테이너화된 환경을 구축했더라면 더욱 원활한 협업이 가능했을 것입니다.
- **API 및 ERD 설계 개선:** API 및 ERD를 사전에 더욱 체계적으로 설계하고, 시나리오를 구체적으로 정의하여 개발 초기부터 명확한 방향성을 잡았더라면 좋았을 것입니다.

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
