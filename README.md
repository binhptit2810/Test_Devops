# Sổ Tay Chi Tiết Từng Bước Làm Đề Thi DevOps K24 (Đề Mẫu 01 – ShopLite)

> [!IMPORTANT]
> **Nguyên tắc vàng khi thi thật:**
> - **Mốc 1 (phút 90):** Hệ thống chốt commit mới nhất trên nhánh `main` để chấm **Intern (4.1)** và **Fresher (4.2)**. **Phải đạt Fresher ở Mốc 1 mới được xét Junior/Junior+!**
> - **Mốc 2 (phút 150):** Hệ thống chốt commit + tag trên `main` để chấm **Junior (4.3)** và **Junior+ (4.3.4)**.
> - **Không bao giờ sửa:** `app/src/`, `.devcontainer/`, `intern/site/`. **Không bao giờ commit** file `.env` thật.
> - **Push sớm & push nhiều lần:** Xong mục nhỏ nào commit + push ngay mục đó.

---

## Bảng Lộ Trình & Phân Bổ Thời Gian Gợi Ý (150 phút)

| Giai đoạn | Mục | Tiêu chí | Thời gian gợi ý | Mức AI |
|---|---|---|---|---|
| **Khởi tạo** | `3.2` Clone bundle, push GitHub, mở Codespace | Chuẩn bị | Phút 0 – 10 | AI-0 |
| **Intern** | `4.1.1` Dọn lịch sử Git + tag `v1.0.0` | `DO-I1` → `DO-I5` | Phút 10 – 25 | AI-0 |
| **Intern** | `4.1.2` & `4.1.3` `run_nginx.sh`, `run_db.sh` | `DO-I6` → `DO-I9` | Phút 25 – 35 | AI-0 |
| **Fresher** | `4.2.1` `app/Dockerfile` (multi-stage) | `DO-F1` → `DO-F4` | Phút 35 – 50 | AI-0 |
| **Fresher** | `4.2.2` `docker-compose.yml` + `.env.example` | `DO-F5` → `DO-F7` | Phút 50 – 65 | AI-0 |
| **Fresher** | `4.2.3` `.github/workflows/ci.yml` + đợi CI xanh | `DO-F8` → `DO-F10` | Phút 65 – 85 | AI-0 |
| **Chốt Mốc 1** | Rà soát GitHub (commit, tag `v1.0.0`, CI xanh) | Chốt Pha 1 | Phút 85 – 90 | AI-0 |
| **Junior** | `4.3.1` + `4.3.4 a,b` Sửa hệ thống `junior/` | `DO-J1`→`J4`, `JA1`→`JA2` | Phút 90 – 115 | AI-2 |
| **Junior** | `4.3.2` + `4.3.4 c,d` Sửa `release.yml`, push GHCR Public | `DO-J5`→`J6`, `JA3`→`JA4` | Phút 115 – 135 | AI-2 |
| **Báo cáo** | `4.3.3` Điền `bai_lam.md` + kiểm tra Mốc 2 | Báo cáo & Nhật ký AI | Phút 135 – 150 | AI-2 |

---

## Phần 0: Khởi Tạo Repository & Môi Trường (Mục 3.2)

### Bước 0.1 – Tạo repo GitHub rỗng
- Tạo repo **Public** đúng tên quy định: `[Tên Lớp]_DevOps_DanhGiaNangLuc`.
- **Tuyệt đối không tick** tạo `README`, `.gitignore`, hay `License` (repo phải trống 100%).

### Bước 0.2 – Clone từ `shoplite.bundle` và đẩy lên GitHub
Mở terminal tại thư mục chứa tệp `shoplite.bundle`, thay `<tk>/<repo>` bằng tài khoản & tên repo của bạn:

```bash
git clone shoplite.bundle shoplite
cd shoplite
git branch --track feature/bao-cao origin/feature/bao-cao
git remote set-url origin https://github.com/<tk>/<repo>.git
git push -u origin main feature/bao-cao
```

### Bước 0.3 – Mở Codespaces (khuyên dùng khi thi thật)
1. Trên GitHub repo: **Code → Codespaces → Create codespace on main** (đợi 2–3 phút).
2. Mở Terminal trong Codespace, kiểm tra môi trường và kéo đủ nhánh:
   ```bash
   docker version
   java -version
   git fetch origin
   git branch --track feature/bao-cao origin/feature/bao-cao
   ```

> [!TIP]
> **Xử lý 2 lỗi hay gặp ở bước khởi tạo Codespace:**
> - Nếu `git branch --track feature/bao-cao origin/feature/bao-cao` báo `does not exist`: chạy `git fetch origin` trước (nếu vẫn không thấy, chạy `git fetch origin feature/bao-cao:feature/bao-cao`).
> - Nếu `java: command not found`: bấm `Ctrl+Shift+P` → **Codespaces: Rebuild Container** (hoặc xóa Codespace cũ và tạo lại sau khi đã push code lên GitHub).
> - Nếu làm trên máy Windows cá nhân có Docker Desktop: nhớ chuyển đuôi xuống dòng các file `.sh` sang **LF** (không để `CRLF`)!

---

## PHA 1: KHÔNG DÙNG AI (PHÚT 0 – 90 | CHỐT MỐC 1)

---

### Mục 4.1.1 – Dọn Lịch Sử Git Trên Nhánh `main` (`DO-I1` → `DO-I5`)

> [!WARNING]
> **Phải làm 4.1.1 đầu tiên** trước khi sửa bất kỳ file nào khác để lịch sử Git sạch và tag `v1.0.0` trỏ đúng commit đã xong a–d.

#### 1. Xem lịch sử ban đầu để nắm các mã commit
```bash
git log --oneline --graph --all
```
Tìm mã commit có nội dung `"Tạm tắt test cho build nhanh"` (gọi tắt là `<commit-tat-test>`).

#### 2. Merge nhánh `feature/bao-cao` và sửa xung đột `CHANGELOG.md` (a, b)
```bash
git merge feature/bao-cao
```
- Git báo xung đột ở `CHANGELOG.md`. Mở file, xóa hết các dòng `<<<<<<<`, `=======`, `>>>>>>>`, **giữ cả 2 dòng mới** của cả hai nhánh:
  ```markdown
  # Nhật ký thay đổi ShopLite

  ## 1.0.0
  - Quản lý sản phẩm: thêm, xem danh sách
  - Kiểm tra sức khoẻ ứng dụng: GET /actuator/health
  - Báo cáo doanh thu theo tháng
  ```
- Lưu file và hoàn tất merge commit:
  ```bash
  git add CHANGELOG.md
  git commit --no-edit
  ```

#### 3. Hoàn tác commit tắt test bằng `git revert` (c)
```bash
git revert <commit-tat-test> --no-edit
```
Kiểm tra `app/build.gradle`: dòng `enabled = false` trong `tasks.named('test')` đã được gỡ bỏ.

#### 4. Ngừng theo dõi `.env` và thêm vào `.gitignore` (d)
```bash
git rm --cached .env
```
Mở `.gitignore`, thêm dòng `.env` vào cuối file rồi lưu lại:
```gitignore
.env
```
*(Một dòng `.env` không có dấu `/` phía trước sẽ tự chặn mọi tệp `.env` ở cả thư mục gốc lẫn thư mục con `junior/.env`, trong khi vẫn cho phép commit `.env.example`.)*

Commit thay đổi:
```bash
git add .gitignore
git commit -m "Ngung theo doi .env va them vao .gitignore"
```

#### 5. Gắn tag có chú thích `v1.0.0` và push (e)
```bash
git tag -a v1.0.0 -m "Hoan thanh don lich su Git"
git push origin main v1.0.0
```

#### Kiểm chứng 4.1.1
```bash
git log --oneline --graph --all     # Có merge commit, có revert commit, không mất lịch sử
git ls-files .env                   # Không in ra gì (đã bỏ theo dõi)
git check-ignore -v .env junior/.env # Đều khớp .gitignore
git show --stat v1.0.0              # Annotated tag, trỏ đúng commit vừa xong a–d
```

---

### Mục 4.1.2 & 4.1.3 – Script Chạy Nginx & PostgreSQL (`DO-I6` → `DO-I9`)

> [!IMPORTANT]
> Cả 2 script bắt buộc phải **idempotent** (chạy lại lần 2 không báo lỗi trùng tên container) và chạy từ thư mục gốc bằng `sh intern/run_nginx.sh`, `sh intern/run_db.sh`. Trên Windows nhớ lưu dạng **LF**.

#### 1. Nội dung `intern/run_nginx.sh` (4.1.2)
```sh
#!/bin/sh
set -e

docker rm -f web-tinh >/dev/null 2>&1 || true

docker run -d \
  --name web-tinh \
  --restart unless-stopped \
  -p 8081:80 \
  -v "$(pwd)/intern/site:/usr/share/nginx/html:ro" \
  nginx:1.27-alpine
```

#### 2. Nội dung `intern/run_db.sh` (4.1.3)
```sh
#!/bin/sh
set -e

docker rm -f db-thu >/dev/null 2>&1 || true

docker run -d \
  --name db-thu \
  --restart unless-stopped \
  -e POSTGRES_DB=shoplite \
  -e POSTGRES_USER=shoplite \
  -e POSTGRES_PASSWORD=thu123 \
  -p 5433:5432 \
  -v pgdata-thu:/var/lib/postgresql/data \
  postgres:16-alpine
```

#### 3. Kiểm chứng (chạy mỗi script 2 lần liên tiếp) & Commit + Push
```bash
sh intern/run_nginx.sh && sh intern/run_nginx.sh
sh intern/run_db.sh && sh intern/run_db.sh

docker ps
curl -i http://localhost:8081
docker inspect web-tinh --format '{{.HostConfig.RestartPolicy.Name}} {{range .Mounts}}{{.Destination}}:RW={{.RW}}{{end}}'
docker inspect db-thu --format '{{.HostConfig.RestartPolicy.Name}} {{range .Mounts}}{{.Name}}->{{.Destination}}{{end}}'
docker exec db-thu pg_isready -U shoplite -d shoplite

# Dọn container test cho sạch môi trường
docker rm -f web-tinh db-thu

git add intern/run_nginx.sh intern/run_db.sh
git commit -m "Hoan thanh 4.1.2 va 4.1.3: script run_nginx.sh va run_db.sh"
git push origin main
```

---

### Mục 4.2.1 – Viết Multi-Stage `app/Dockerfile` (`DO-F1` → `DO-F4`)

#### 1. Tạo tệp `app/Dockerfile`
```dockerfile
# Giai doan 1: Build bang Gradle + JDK 17
FROM gradle:8.10-jdk17-alpine AS build
WORKDIR /src
COPY build.gradle settings.gradle ./
COPY src ./src
RUN gradle bootJar --no-daemon

# Giai doan 2: Chay chi bang JRE 17 + file jar
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Tao user thuong (khong dung root)
RUN addgroup -S app && adduser -S app -G app

# Copy jar tu giai doan build va gan quyen cho user app
COPY --from=build --chown=app:app /src/build/libs/shoplite.jar /app/shoplite.jar

USER app

# Ho tro truyen phien ban luc build (phuc vu luon 4.3.4d), mac dinh "dev"
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
```

**Điểm cần nhớ:**
- Chỉ copy `build.gradle`, `settings.gradle`, `src` → không dính rác `.gradle/` hay `bin/`.
- Image cuối dùng `eclipse-temurin:17-jre-alpine` (~247 MB trên Linux, nhỏ hơn hẳn giới hạn 350 MB, không có JDK/Gradle/mã nguồn).
- `COPY --chown=app:app` tránh tạo thêm 1 layer nhân đôi dung lượng file jar.
- `ARG APP_VERSION=dev` + `ENV APP_VERSION=${APP_VERSION}` giúp chuẩn bị sẵn cho tiêu chí nâng cao `DO-JA4`.

#### 2. Kiểm chứng đủ 4 tiêu chí & Commit + Push
```bash
# DO-F1: Build
docker build -t shoplite app

# DO-F2: Kiểm tra dung lượng <= 350 MB
docker images shoplite

# DO-F3: Kiểm tra chạy bằng user thường (không phải uid=0 root)
docker run --rm --entrypoint id shoplite

# DO-F4: Chạy độc lập với profile local -> health UP
docker run -d --name shoplite-test -p 8080:8080 -e SPRING_PROFILES_ACTIVE=local shoplite
sleep 8
curl -s http://localhost:8080/actuator/health
docker rm -f shoplite-test

git add app/Dockerfile
git commit -m "Hoan thanh 4.2.1: multi-stage Dockerfile cho ShopLite"
git push origin main
```

---

### Mục 4.2.2 – Docker Compose Ở Thư Mục Gốc (`DO-F5` → `DO-F7`)

#### 1. Tạo `.env.example` (đúng 4 khoá quy định)
```dotenv
DB_NAME=shoplite
DB_USER=shoplite
DB_PASSWORD=shoplite_mau
APP_PORT=8088
```

#### 2. Tạo `docker-compose.yml` ở thư mục gốc
```yaml
services:
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - shoplite-net

  app:
    build: ./app
    restart: unless-stopped
    environment:
      DB_HOST: db
      DB_PORT: 5432
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
    ports:
      - "${APP_PORT}:8080"
    depends_on:
      - db
    networks:
      - shoplite-net

volumes:
  pgdata:

networks:
  shoplite-net:
```

#### 3. Kiểm chứng đủ 3 tiêu chí & Commit + Push
```bash
cp .env.example .env
docker compose up -d --build
sleep 12

# DO-F5: Kiểm tra health UP và db là PostgreSQL UP
curl -s http://localhost:8088/actuator/health

# DO-F6: Tạo sản phẩm -> down -> up -d -> sản phẩm vẫn còn
curl -X POST http://localhost:8088/api/products \
  -H "Content-Type: application/json" \
  -d '{"name":"But bi","price":5000}'
docker compose down
docker compose up -d
sleep 10
curl -s http://localhost:8088/api/products

# Dọn sau khi test
docker compose down

# DO-F7: Kiểm tra KHÔNG có .env trong git status
git status
git add docker-compose.yml .env.example
git commit -m "Hoan thanh 4.2.2: docker-compose.yml va .env.example"
git push origin main
```

---

### Mục 4.2.3 – CI Bằng GitHub Actions (`DO-F8` → `DO-F10`)

#### 1. Tạo `.github/workflows/ci.yml`
```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: app
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
          cache: gradle

      - name: Chay test
        run: ./gradlew test

      - name: Build jar
        run: ./gradlew bootJar

      - name: Luu jar thanh artifact
        uses: actions/upload-artifact@v4
        with:
          name: shoplite-jar
          path: app/build/libs/shoplite.jar
```

#### 2. Commit, Push & Kiểm tra xanh trước Mốc 1 (phút 90)
```bash
# Nếu app/gradlew bị lỗi Permission denied trên CI:
# git update-index --chmod=+x app/gradlew

git add .github/workflows/ci.yml
git commit -m "Hoan thanh 4.2.3: thiet lap CI bang GitHub Actions"
git push origin main
```
- Mở GitHub → tab **Actions** → đảm bảo workflow **CI** chạy **xanh (✓)** và có artifact `shoplite-jar`.
- Đánh dấu `[x]` 6 ô Pha 1 trong `bai_lam.md`, commit & push trước phút 90.

---

## PHA 2: ĐƯỢC DÙNG AI & GHI NHẬT KÝ (PHÚT 90 – 150 | CHỐT MỐC 2)

---

### Mục 4.3.1 (+ Nâng Cao 4.3.4 a, b) – Sửa Hệ Thống `junior/` (`DO-J1` → `DO-J4`, `DO-JA1`, `DO-JA2`)

#### Bảng tổng hợp 5 lỗi đang hỏng trong `junior/`
| # | File lỗi | Hiện tượng / Dấu hiệu | Nguyên nhân | Cách sửa |
|---|---|---|---|---|
| 1 | `junior/docker-compose.yml` | `docker compose up` báo `port is already allocated` | Cả `app` (`8080:8080`) và `proxy` (`8080:80`) cùng mở cổng `8080` ra máy host | Xóa `ports` của `app`, chỉ để `proxy` mở cổng `8080:80` *(đạt luôn `DO-JA1`)* |
| 2 | `junior/docker-compose.yml` | Container `db` thoát ngay, log báo thiếu `POSTGRES_PASSWORD` | `db` dùng `${DB_PASS}` trong khi `junior/.env.example` định nghĩa `DB_PASSWORD` | Sửa thành `POSTGRES_PASSWORD: ${DB_PASSWORD}` |
| 3 | `junior/docker-compose.yml` | Log `app` báo `Connection to localhost:5432 refused` | `app` đặt `DB_HOST: localhost` thay vì tên service `db` | Sửa thành `DB_HOST: db` (kèm `DB_PORT: 5432`) |
| 4 | `junior/docker-compose.yml` | Chạy lần đầu trên volume trống, `app` lỗi kết nối DB và phải restart | `depends_on: [db]` không chờ Postgres sẵn sàng; thiếu `healthcheck` | Thêm `healthcheck` cho `db` (`pg_isready`) và `app` (`wget`); dùng `condition: service_healthy` |
| 5 | `junior/nginx/default.conf` | Gọi `http://localhost:8080` trả `502 Bad Gateway`, log nginx báo `connect() failed ...:8081` | Nginx trỏ `proxy_pass http://app:8081;` trong khi ShopLite chạy cổng `8080` | Sửa thành `proxy_pass http://app:8080;` |

#### 1. Sửa `junior/nginx/default.conf`
```nginx
server {
    listen 80;

    location / {
        proxy_pass http://app:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

#### 2. Sửa `junior/docker-compose.yml` (gồm cả nâng cao 4.3.4 a & b)
```yaml
name: shoplite-prod

services:
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: shoplite
      POSTGRES_USER: shoplite
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - prod-db:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U shoplite -d shoplite"]
      interval: 5s
      timeout: 5s
      retries: 10
      start_period: 5s

  app:
    build: ../app
    restart: unless-stopped
    environment:
      DB_HOST: db
      DB_PORT: 5432
      DB_NAME: shoplite
      DB_USER: shoplite
      DB_PASSWORD: ${DB_PASSWORD}
      APP_VERSION: prod
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://localhost:8080/actuator/health | grep -q '\"status\":\"UP\"'"]
      interval: 5s
      timeout: 5s
      retries: 12
      start_period: 20s
    deploy:
      resources:
        limits:
          memory: 512m

  proxy:
    image: nginx:1.27-alpine
    restart: unless-stopped
    ports:
      - "8080:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      app:
        condition: service_healthy

volumes:
  prod-db:
```

#### 3. Kiểm chứng trên volume trống & Commit + Push
```bash
cp junior/.env.example junior/.env
docker compose -f junior/docker-compose.yml down -v
docker compose -f junior/docker-compose.yml up -d --build

# Kiểm tra đủ 3 dịch vụ, db & app đều (healthy), chỉ proxy mở cổng 8080
docker compose -f junior/docker-compose.yml ps

# Kiểm tra RestartCount=0, Health=healthy, MemLimit=536870912 (512MB)
docker inspect shoplite-prod-app-1 --format "RestartCount={{.RestartCount}} Health={{.State.Health.Status}} MemLimit={{.HostConfig.Memory}}"

# Kiểm tra API & health qua proxy cổng 8080
curl -i http://localhost:8080/api/products
curl -s http://localhost:8080/actuator/health

# Dọn hệ thống sau khi test
docker compose -f junior/docker-compose.yml down

# Chắc chắn KHÔNG commit junior/.env
git status
git add junior/docker-compose.yml junior/nginx/default.conf
git commit -m "Hoan thanh 4.3.1 va 4.3.4a-b: sua he thong junior, healthcheck, gioi han bo nho"
git push origin main
```

---

### Mục 4.3.2 (+ Nâng Cao 4.3.4 c, d) – Sửa Pipeline Phát Hành `.github/workflows/release.yml` (`DO-J5`, `DO-J6`, `DO-JA3`, `DO-JA4`)

#### Bảng tổng hợp 6 lỗi đang hỏng trong `.github/workflows/release.yml`
| # | Lỗi trong file gốc | Nguyên nhân | Cách sửa |
|---|---|---|---|
| 1 | Thiếu khối `permissions` | `GITHUB_TOKEN` mặc định không có quyền đẩy package lên GHCR (`403 Forbidden`) | Thêm `permissions: contents: read` và `packages: write` |
| 2 | `java-version: '11'` | Dự án cấu hình toolchain Java 17 trong `app/build.gradle` | Đổi sang `java-version: '17'` (thêm `cache: gradle`) |
| 3 | `run: ./gradlew test` ở thư mục gốc | `gradlew` nằm trong thư mục `app/` (`No such file or directory`) | Thêm `working-directory: app` (tách thành job `test` riêng + `needs: test` đạt luôn `DO-JA3`) |
| 4 | `password: ${{ secrets.GHCR_TOKEN }}` | Không tồn tại secret `GHCR_TOKEN` trong repo | Đổi thành `${{ secrets.GITHUB_TOKEN }}` |
| 5 | `context: .` | `Dockerfile` nằm ở `app/Dockerfile`, không phải thư mục gốc | Đổi thành `context: ./app` (và thêm `docker/setup-buildx-action@v3`) |
| 6 | `github.repository_owner` không đổi chữ thường | GHCR bắt buộc tên image phải viết thường hoàn toàn | Chuyển `repository_owner` sang chữ thường bằng `tr '[:upper:]' '[:lower:]'` |

#### 1. Nội dung `.github/workflows/release.yml` đã sửa (đủ 4.3.2 + nâng cao 4.3.4 c, d)
```yaml
name: Release image

on:
  push:
    tags:
      - 'release-*'

permissions:
  contents: read
  packages: write

jobs:
  test:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: app
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
          cache: gradle

      - name: Chay test
        run: ./gradlew test

  release:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Chuan hoa ten chu so huu chu thuong
        id: vars
        run: echo "owner=$(echo "${{ github.repository_owner }}" | tr '[:upper:]' '[:lower:]')" >> "$GITHUB_OUTPUT"

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: ./app
          push: true
          build-args: |
            APP_VERSION=${{ github.ref_name }}
          tags: |
            ghcr.io/${{ steps.vars.outputs.owner }}/shoplite:${{ github.ref_name }}
            ghcr.io/${{ steps.vars.outputs.owner }}/shoplite:latest
```

**Ghi chú 2 mục nâng cao đã gộp sẵn:**
- `needs: test` + tag `latest` → đạt **DO-JA3**.
- `build-args: APP_VERSION=${{ github.ref_name }}` kết hợp `ARG/ENV APP_VERSION` trong `app/Dockerfile` → `GET /api/version` trả đúng `{"version":"release-1"}` → đạt **DO-JA4**.

#### 2. Commit, Push lên `main` rồi gắn & push tag `release-1`
```bash
git add .github/workflows/release.yml
git commit -m "Hoan thanh 4.3.2 va 4.3.4c-d: sua release.yml day image len GHCR"
git push origin main

# Tag release-* phải trỏ vào commit trên main!
git tag -a release-1 -m "Phat hanh phien ban release-1"
git push origin release-1
```

#### 3. Đợi Actions xanh & Đổi Package sang **Public** (BẮT BUỘC cho `DO-J6`)
1. Mở GitHub → tab **Actions** → kiểm tra workflow **Release image** (gồm 2 job `test` → `release`) đều chuyển **xanh (✓)**.
2. Vào trang cá nhân GitHub → tab **Packages** → chọn package **`shoplite`** → **Package settings** → kéo xuống mục **Danger Zone** → **Change visibility** → chọn **Public** và xác nhận.
3. Kiểm chứng kéo image về chạy (không cần đăng nhập GHCR):
   ```bash
   docker run -d --name shoplite-rel -e SPRING_PROFILES_ACTIVE=local -p 8080:8080 ghcr.io/<tk-chu-thuong>/shoplite:release-1
   sleep 8
   curl -s http://localhost:8080/actuator/health
   curl -s http://localhost:8080/api/version
   # Phải trả về: {"version":"release-1"}
   docker rm -f shoplite-rel
   ```

> [!WARNING]
> Nếu sau khi tạo `release-1` bạn phải sửa lại `release.yml`, hãy commit lên `main` rồi tạo tag mới `release-2` và push (`git tag -a release-2 -m "..." && git push origin release-2`) để không phải xóa/ghi đè tag.

---

### Mục 4.3.3 – Điền Báo Cáo Sự Cố & Nhật Ký AI (`bai_lam.md`)

Điền đầy đủ 4 phần trong `bai_lam.md`:
1. **Thông tin sinh viên:** Họ tên, Mã sinh viên, Lớp, Link Repository.
2. **Checkbox Pha 1:** Đánh dấu `[x]` toàn bộ 6 mục đã hoàn thành trước Mốc 1.
3. **Báo cáo sự cố `junior/` & lỗi `release.yml`:** Dùng đúng 5 lỗi ở bảng 4.3.1 và 6 lỗi ở bảng 4.3.2, ghi rõ đủ 4 cột: **Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Lệnh kiểm chứng**.
4. **Nhật ký dùng AI:** Ghi trung thực từng lần hỏi AI trong Pha 2:
   - *Bạn hỏi AI điều gì?* (ví dụ: gửi log `docker compose up` lỗi cổng 8080 / hỏi cách cấu hình healthcheck cho Spring Boot Alpine và Postgres / hỏi nguyên nhân lỗi 403 trên GHCR).
   - *AI gợi ý gì?*
   - *Bạn giữ / sửa / loại bỏ phần nào và vì sao?* (ví dụ: *AI gợi ý dùng `curl` trong healthcheck nhưng image `eclipse-temurin:17-jre-alpine` không cài sẵn `curl` nên sửa thành `wget -qO-` có sẵn trong Alpine; AI gợi ý giữ cổng `8081:8080` cho `app` nhưng đề nâng cao 4.3.4a yêu cầu chỉ `proxy` mở cổng nên bỏ hẳn `ports` ở `app`*).

Commit & push lần cuối trước phút 150:
```bash
git add bai_lam.md
git commit -m "Hoan thanh 4.3.3: dien bao cao su co va nhat ky AI trong bai_lam.md"
git push origin main
```

---

## Checklist Rà Soát Nhanh Trước Khi Chốt Bài

### Trước Mốc 1 (phút 85–90)
- [ ] Repo GitHub đang **Public**, không chứa file `.env`.
- [ ] `git log --oneline --graph --all` có merge commit `feature/bao-cao`, có commit `Revert`, không rebase/force-push `main`.
- [ ] Tag `v1.0.0` đã hiện trên GitHub (mục Tags) và là annotated tag.
- [ ] `intern/run_nginx.sh`, `intern/run_db.sh` dùng **LF**, chạy lại lần 2 không lỗi.
- [ ] `app/Dockerfile` build được, ≤ 350 MB, non-root, chạy `SPRING_PROFILES_ACTIVE=local` trả `UP`.
- [ ] `docker-compose.yml` + `.env.example` đủ 4 khoá, không ghi cứng mật khẩu, có top-level `volumes` và `networks`.
- [ ] Tab **Actions** trên GitHub: workflow **CI** trên commit mới nhất đã **xanh (✓)** và có artifact `shoplite-jar`.

### Trước Mốc 2 (phút 145–150)
- [ ] Hệ thống `junior/` khởi động trên volume trống (`down -v` → `up -d --build`) lên đủ 3 dịch vụ, `db` & `app` đều `healthy`, `app` có `RestartCount=0`, chỉ `proxy` mở cổng `8080`, `app` có memory limit.
- [ ] Tag `release-*` trỏ vào commit trên `main`, đã push lên GitHub, workflow **Release image** chạy **xanh (✓)**.
- [ ] Package `shoplite` trên GitHub Packages đã chuyển sang **Public** và `docker run` kéo về chạy ra đúng `/api/version`.
- [ ] `bai_lam.md` đã điền đầy đủ thông tin, báo cáo lỗi và nhật ký AI, đã push lên `main`.
- [ ] **Xóa Codespace** sau khi thi xong để tránh tốn dung lượng.

---

## Các Câu Hỏi Giảng Viên Hay Hỏi Vấn Đáp (Chuẩn Bị Trước)
1. **Tại sao phải dùng `git revert` mà không dùng `git reset`?** → Vì `main` đã push lên remote; `reset` viết lại lịch sử, còn `revert` tạo commit mới đảo ngược thay đổi, an toàn cho làm việc nhóm.
2. **Tại sao `git rm --cached .env` vẫn giữ file trên máy?** → Cờ `--cached` chỉ xóa file khỏi Git index/repository, không xóa file thật trên ổ đĩa local.
3. **Multi-stage Dockerfile khác single-stage ở điểm nào?** → Tách giai đoạn build (chứa JDK, Gradle, mã nguồn) khỏi giai đoạn chạy (chỉ có JRE + file jar), giúp image nhẹ hơn rất nhiều và an toàn hơn.
4. **Vì sao trong `junior/`, `depends_on: [db]` vẫn làm `app` bị crash lần đầu?** → `depends_on` mặc định chỉ chờ container `db` ở trạng thái *started* chứ PostgreSQL chưa khởi tạo xong DB để nhận kết nối; phải kết hợp `healthcheck` (`pg_isready`) và `condition: service_healthy`.
5. **Tại sao `app` kết nối `db` qua `DB_HOST=db` chứ không phải `localhost`?** → Trong Docker network, `localhost` bên trong container `app` là chính container `app`; Docker DNS phân giải tên service `db` sang IP nội bộ của container PostgreSQL.
6. **Vì sao trong `release.yml` phải chuyển `repository_owner` thành chữ thường và cấp `permissions: packages: write`?** → Chuẩn OCI/Docker bắt buộc tên repository/image viết thường; GitHub Actions mặc định cấp quyền tối thiểu nên cần khai báo `packages: write` để `GITHUB_TOKEN` đẩy được image lên GHCR.
