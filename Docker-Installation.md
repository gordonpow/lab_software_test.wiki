# Docker 安裝與執行教學

如果您不想手動配置環境，可以使用 Docker 快速啟動。

## 前置需求
*   已安裝 **Docker** Desktop (Windows/Mac) 或 Docker Engine (Linux)。

## 手把手步驟

### Option A: 個別建置並執行 (手動)

#### 1. 建置並執行後端 (Django)

進入 `Back_end` 目錄建置映像檔：

```bash
cd lab_software_test/Back_end
docker build -t my-django-backend .
```

執行後端容器 (對應本機 8000 Port)：

```bash
docker run -d -p 8000:8000 --name backend-container my-django-backend
```

#### 2. 建置並執行前端 (React + Nginx)

進入 `Front_end` 目錄建置映像檔：

```bash
cd ../Front_end
docker build -t my-react-frontend .
```

執行前端容器 (對應本機 80 Port)：

```bash
docker run -d -p 80:80 --name frontend-container my-react-frontend
```

現在，您可以在瀏覽器開啟 `http://localhost` 存取前端應用程式。

### Option B: 使用 Docker Compose (若有)

*目前專案根目錄尚未偵測到 `docker-compose.yml`，建議於專案根目錄建立以下檔案以簡化流程：*

**docker-compose.yml (範例)**
```yaml
version: '3.8'
services:
  backend:
    build: ./Back_end
    ports:
      - "8000:8000"
    volumes:
      - ./Back_end:/app  # 開發時掛載程式碼
  frontend:
    build: ./Front_end
    ports:
      - "80:80"
    depends_on:
      - backend
```

建立後，僅需執行以下指令即可同時啟動：

```bash
docker-compose up --build
```
