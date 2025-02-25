# EC2 Blue-Green Deployment 무중단 배포 문제 해결 사례

## 문제 개요
EC2 환경에서 Blue-Green Deployment(무중단 배포)를 설정하면서 두 개의 컨테이너를 동시에 실행할 때 EC2 인스턴스가 멈추는 문제가 발생했습니다.
결국, 하나의 컨테이너만 실행하도록 설정하여 문제를 우회했습니다. (추후 실습 예정)

---

## 환경 설정
- **AWS EC2 (Ubuntu)**
- **Docker Compose**
- **Blue-Green Deployment**
- **Nginx**
- **PostgreSQL**

---

## 문제 상황
- `docker-compose`를 사용하여 Blue 컨테이너가 띄워져 있는 상황에서 `main` 브랜치에 푸시가 일어나면 Green 컨테이너가 실행됩니다.
- 이때 두 개의 컨테이너가 동시에 실행되며, Blue 컨테이너는 설정에 맞게 종료되도록 구현했습니다.
- 그러나 두 컨테이너가 동시에 실행되면서 EC2 인스턴스가 컨테이너 4개를 실행하게 되고, 결국 서버가 다운되는 문제가 발생했습니다.
- 최종적으로는 Blue-Green 중 하나의 컨테이너만 활성화시키는 방식으로 우회하여 문제를 해결했습니다.

---

## 원인 분석
- **EC2 인스턴스 자원 부족:**
  - 두 개의 컨테이너를 동시에 실행할 만큼 메모리나 CPU 자원이 부족한 상태였습니다.
  - EC2 인스턴스의 자원을 효율적으로 사용하지 못한 것으로 분석됩니다.

---

## 해결 과정 및 시도

### 1. 포트 분리 시도
- Blue는 `8080`, Green은 `8081` 포트를 사용하도록 분리했습니다.
- Nginx에서 `upstream` 설정 시 두 포트를 각각 연결했습니다.
- 그러나 Nginx가 두 포트를 동시에 처리하지 못하고 멈추는 현상이 발생했습니다.

### 2. 자원 부족 해결 시도
- EC2 인스턴스의 메모리를 늘렸지만 여전히 두 개의 컨테이너를 동시에 띄우면 멈추는 현상이 지속되었습니다.
- **튜터님의 방안:** EC2 인스턴스를 업그레이드하여 사용 권장

### 3. 기존 컨테이너 종료 후 새로운 컨테이너 실행
- `deploy.sh` 스크립트가 실행되면 기존 컨테이너를 종료하고 새로운 컨테이너를 실행하도록 수정했습니다.
- 이 방법으로 문제는 해결되었으나, 잠깐의 다운타임이 발생했습니다.

---

## 결론 및 최종 해결 방안
- **Blue와 Green 중 하나의 컨테이너만 활성화**시키고, 무중단 배포 시 잠시 다운타임을 감수하는 방향으로 결정했습니다.
- Nginx에서 `proxy_pass` 설정을 하나의 컨테이너에만 연결했습니다.
- EC2 인스턴스의 스펙을 올려보고 Docker Compose 설정 최적화를 계획 중입니다.
       
---

## 배운 점 및 향후 계획
- 무중단 배포를 위해서는 **EC2 인스턴스의 자원 관리**가 매우 중요하다는 점을 배웠습니다.
- **Nginx와 Docker 네트워크 설정의 호환성**을 미리 테스트해야 합니다.
- 향후 무중단 배포 방식을 연구할 계획입니다.

---

## 결론
이번 사례를 통해 Blue-Green Deployment 과정에서 발생할 수 있는 자원 부족 문제를 인지하고 해결할 수 있었습니다.
AWS 환경에서의 무중단 배포를 보다 효율적으로 관리하기 위해 EC2 인스턴스의 자원 활용을 극대화하는 방법을 모색해야 할 필요성을 느꼈습니다.

향후에는 무중단 배포 방식을 적용해 볼 예정입니다.

    #!/bin/bash
    set -ex

    ERR_MSG=''

    trap 'echo "Error occured: $ERR_MSG. error deploy script."; exit 1' ERR

    # 현재 실행 중인 서비스에 따라 RUN_TARGET, STOP_TARGET 결정
    if sudo docker ps --filter "name=delivery-blue" --quiet | grep -E .; then
        RUN_TARGET="delivery-green"
        STOP_TARGET="delivery-blue"
        WAS_RUN_PORT=8081
        WAS_STOP_PORT=8080
    else
        RUN_TARGET="delivery-blue"
        STOP_TARGET="delivery-green"
        WAS_RUN_PORT=8080
        WAS_STOP_PORT=8081
    fi

    echo "The $STOP_TARGET version is currently running on the server. Starting the $RUN_TARGET version." 

    # 사용할 docker-compose 파일 지정
    DOCKER_COMPOSE_FILE="$RUN_TARGET-deploy.yml"

    # 이미지 Pull 및 컨테이너 실행
    sudo docker-compose -f "$DOCKER_COMPOSE_FILE" pull || { ERR_MSG='Failed to pull docker image'; exit 1; }
    sudo docker-compose -f "$DOCKER_COMPOSE_FILE" up -d || { ERR_MSG='Failed to start docker image'; exit 1; }

    # 현재 진행한 방법은 이곳에서 컨테이너 종료 메소드를 추가함!
    
    # 컨테이너 안정적 실행을 위해 대기
    sleep 10

    # Nginx 설정 업데이트 및 재로드
    NGINX_ID=$(sudo docker ps --filter "name=nginx" --quiet)
    NGINX_CONFIG="/etc/nginx/conf.d/default.conf"

    sudo docker exec "$NGINX_ID" /bin/bash -c "sed -i 's/$STOP_TARGET:8080/$RUN_TARGET:8080/' $NGINX_CONFIG"
    sudo docker exec "$NGINX_ID" /bin/bash -c "nginx -s reload" || { ERR_MSG='Failed to reload nginx'; exit 1; }  
    # 기존(중지할) 컨테이너 종료 및 제거
    echo "Terminating the $STOP_TARGET applications."
    STOP_CONTAINER_ID=$(sudo docker ps --filter "name=$STOP_TARGET" --quiet)
    if [ -n "$STOP_CONTAINER_ID" ]; then
      sudo docker stop "$STOP_CONTAINER_ID"
      sudo docker rm "$STOP_CONTAINER_ID"
      sudo docker image prune -af
    fi

    echo "Deployment success."
    exit 0


