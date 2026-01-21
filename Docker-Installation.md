# Docker 安裝與執行教學

如果您不想手動配置環境，可以使用 Docker 快速啟動。

## 前置需求
*   已安裝 **Docker** Desktop (Windows/Mac) 或 Docker Engine (Linux)。

## Django

#### 1. 導出你的 Conda 環境套件
```bash
pip freeze > requirements.txt
```
---

#### 2.建立 Dockerfile
```bash
# 1. 使用 Python 3.10 Slim 版本 (輕量化)
FROM python:3.10-slim

# 2. 設定容器內的工作目錄
WORKDIR /app

# 3. 安裝系統依賴 (OpenCV 必須)
# libgl1-mesa-glx 和 libglib2.0-0 是 cv2 跑起來的關鍵
RUN apt-get update && apt-get install -y \
    libgl1-mesa-glx \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

# 4. 複製 requirements.txt 並安裝 Python 套件
# (確保你已經在 Back_end 資料夾執行過 pip freeze > requirements.txt)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 5. 複製專案所有程式碼
COPY . .

# 6. 暴露 Django 預設 Port
EXPOSE 8000

# 7. 啟動指令 (使用 Daphne 支援 WebSocket)
CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
```

---

#### 3.執行打包指令

```bash
docker build -t ai-backend .
```
* **注意**：ai-backend 是你的映像檔名稱，可以自定義。
---

#### 3. 執行容器
* -d: 背景執行
* -p 8000:8000: 將電腦的 8000 對應到容器的 8000
* -v: 掛載資料夾，確保影片(media)和資料庫(db.sqlite3)不會因為重啟容器而消失
* --name my-backend-container: 給容器取名

```bash

docker run -d \
  -p 8000:8000 \
  -v "$(pwd)/media:/app/media" \
  -v "$(pwd)/db.sqlite3:/app/db.sqlite3" \
  --name my-backend-container \
  ai-backend
```

---

## React + Nginx
### 1. 準備設定檔
* **建立 Nginx 設定檔**:在`Front_end`新增個叫`nginx.conf`的檔案
這是為了讓 React Router (單頁應用) 能夠正常運作

```bash
server {
    listen 80;
    server_name localhost;

    location / {
        root /usr/share/nginx/html;
        index index.html index.htm;
        # 重要：如果找不到路徑，回傳 index.html (交給 React 處理路由)
        try_files $uri $uri/ /index.html;
    }

    error_page 500 502 503 504 /50x.html;
    location = /50x.html {
        root /usr/share/nginx/html;
    }
}
```

---

### 2. 建立 Dockerfile
```bash
# --- 第一階段：編譯 (Build Stage) ---
FROM node:18-alpine as build

WORKDIR /app

# 先複製 package.json 安裝依賴 (利用 Cache 加速)
COPY package.json package-lock.json ./
RUN npm install

# 複製程式碼並開始打包
COPY . .
# 注意：這一步會讀取你 App.js 裡的 API_BASE
# 建議將 App.js 的 API_BASE 設為 "http://localhost:8000" (因為是瀏覽器去連)
RUN npm run build

# --- 第二階段：生產環境 (Production Stage) ---
FROM nginx:alpine

# 複製 Nginx 設定檔
COPY nginx.conf /etc/nginx/conf.d/default.conf

# 把第一階段打包好的 build 資料夾，複製到 Nginx 的預設目錄
COPY --from=build /app/build /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

---

### 3. 執行打包指令
請在終端機進入 Front_end 資料夾，執行：
```bash
docker build -t ai-frontend .
```
* **注意**：ai-frontend 是你的映像檔名稱，可以自定義。
---

### 4. 執行容器
* -d: 背景執行
* -p 80:80: 將電腦的 80 對應到容器的 80
* --name my-frontend-container: 給容器取名


Linux
```bash
docker run -d \
  -p 80:80 \
  --name my-frontend-container \
  ai-frontend
```

Windows
```bash
docker run -d -p 9090:80 --name my-frontend-container ai-frontend
```
---
