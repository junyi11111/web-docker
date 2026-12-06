# 웹서비스설계 13주차 · Docker 이미지와 컨테이너 실습

작은 정적 HTML 페이지를 `nginx:1.28-alpine` 기반 이미지로 만들어 실행하고, 이미지와 컨테이너의 차이·포트 연결·파일 격리·재시작/재생성·v1→v2 변경을 확인한 실습 저장소입니다.

## 파일 구성

| 파일 | 역할 |
|---|---|
| `Dockerfile` | `FROM nginx:1.28-alpine`로 기본 이미지를 정하고, `COPY`로 `index.html`을 `/usr/share/nginx/html/index.html`에 넣음 |
| `.dockerignore` | 빌드 컨텍스트에 `Dockerfile`, `index.html`만 포함 |
| `index.html` | 제공된 웹페이지 (현재 **v2**: `Release v2 is online.`) |
| `README.txt` | 과제에서 제공된 원본 안내 |

## 실행 방법

Docker Desktop(또는 Docker Engine)을 실행한 뒤 이 폴더에서:

```bash
# 1) 이미지 빌드
docker build -t wsd13ko:v2 .

# 2) 컨테이너 실행 (호스트 18383 → 컨테이너 80)
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2

# 3) 브라우저에서 확인
#    http://127.0.0.1:18383  →  "Release v2 is online."

# 4) 정리
docker stop wsd13ko-v2 && docker rm wsd13ko-v2
docker image rm wsd13ko:v2
```

v1을 확인하려면 v1 커밋을 체크아웃한 뒤 `wsd13ko:v1`로 빌드하고 18381번 포트로 실행합니다.

```bash
git checkout <v1 커밋> -- index.html
docker build -t wsd13ko:v1 .
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
```

## v1 → v2 변경 내용

| 버전 | 커밋 | `index.html`의 `<h1>` | 이미지 / 포트 |
|---|---|---|---|
| v1 | `v1: 제공된 시작 코드` | `Release v1 is online.` | `wsd13ko:v1` / 18381 (A), 18382 (B) |
| v2 | `v2: h1 문구를 v2로 변경` | `Release v2 is online.` | `wsd13ko:v2` / 18383 |

```diff
-  <h1>Release v1 is online.</h1>
+  <h1>Release v2 is online.</h1>
```

변경은 이 한 줄뿐입니다. 로컬 파일만 수정했을 때 실행 중인 v1 컨테이너 A는 계속 v1을 보여 줬습니다. `COPY`는 **빌드 시점**에 파일을 이미지 안으로 복사할 뿐이고, 로컬 파일과 계속 연결되지 않기 때문입니다. v2를 보려면 다음 세 단계가 모두 필요했습니다.

1. 로컬 파일 수정
2. `docker build -t wsd13ko:v2 .`로 새 이미지 빌드
3. `docker run`으로 새 컨테이너 실행

## 실습 환경

- macOS 26.5.2 (Apple Silicon, arm64)
- Docker Desktop 4.101.0 / Engine 29.10.1 (Client·Server)
- 포트: A 18381, B 18382, v2 18383 → 모두 컨테이너 80
