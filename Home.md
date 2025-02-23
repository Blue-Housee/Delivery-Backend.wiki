# 프로젝트 이름
Blue House 배달 서비스

# 프로젝트 소개
Blue House 배달 서비스는 코드의 가독성과 유지보수성을 높이고, 안정적인 서비스 운영을 목표로 한 배달 시스템입니다.
저희 팀은 효율적인 개발 프로세스를 위해 일관된 코드 스타일, 철저한 예외 처리, 코드 최적화에 집중하였습니다.

🎯 기술적 목표

✔ 일관된 코드 스타일 유지
  
➝ 팀원 간의 협업을 원활하게 하고 유지보수성을 높이기 위해 코드 스타일을 통일하고 Best Practice를 적용했습니다.

✔ 철저한 예외 처리
  
➝ 예상치 못한 오류로 인한 서비스 중단을 방지하기 위해 전역 예외 처리를 적용하고, 사용자에게 의미 있는 에러 메시지를 반환하도록 개선했습니다.

✔ 코드 간소화 및 최적화
  
➝ 중복된 로직을 제거하고 공통 모듈화를 진행하여 코드 복잡도를 줄이고, 성능을 개선했습니다.

✔ 안정적인 인증 및 권한 관리
  
➝ Spring Security와 JWT를 활용하여 안전한 사용자 인증 및 접근 제어를 구현했습니다.


# 개발 환경 소개
| 분류 | 상세 |
| ------------ | ------------- |
| IDE | IntelliJ |
| Language | Java 17 |
| Framework | Spring Boot 3.4.2 |
| Repository | PostgreSQL 17.2, H2 In-memeory |
| Build Tool | Gradle |
| DevOps - dev |  채우기  |

# 프로젝트 실행 방법
- Local 환경에서 필요한 .env 양식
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

# 설계 산출물
- [테이블 명세서](https://github.com/Blue-Housee/Delivery-Backend/wiki/%ED%85%8C%EC%9D%B4%EB%B8%94-%EB%AA%85%EC%84%B8%EC%84%9C)
- [ERD](https://github.com/Blue-Housee/Delivery-Backend/wiki/%ED%85%8C%EC%9D%B4%EB%B8%94-%EB%AA%85%EC%84%B8%EC%84%9C)
- [API 명세](https://github.com/Blue-Housee/Delivery-Backend/wiki/API-%EC%84%A4%EA%B3%84%EB%8F%84)
- [인프라 설계도](https://github.com/Blue-Housee/Delivery-Backend/wiki/%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%84%A4%EA%B3%84%EB%8F%84)
- [Convention](https://github.com/Blue-Housee/Delivery-Backend/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%BB%A8%EB%B2%A4%EC%85%98)
- [GitHub Project URL](https://github.com/Blue-Housee/Delivery-Backend)

# 개발 산출물

# 시스템을 발전 시키기 위해 더 해본다면?

# 협업 시 우리조가 잘한 것들

# 협업 시 아쉽거나 부족했던 부분들

# 팀원 소개
## 🧑‍💻 재은 (Leader)
- **User Management**: 사용자 관리 및 인증/인가 기능 구현, 사용자 CRUD 및 검색 기능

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
- **AI API 활용**: 소개글 추천 로직 구현
