# 安裝教學 (Installation Guide)

本文件提供專案的後端 (Django)、前端 (React) 以及使用 Docker 的詳細安裝與執行教學。

---

## 1. Django 後端安裝教學

### 前置需求
*   已安裝 **Python 3.10** 或以上版本。
*   (建議) 已安裝 `virtualenv` 或 `venv` 用於建立虛擬環境。
*   若在 Linux 環境，需安裝 OpenCV 依賴庫 (`libgl1`, `libglib2.0-0`)。

### 手把手步驟

**步驟 1：進入後端目錄**
打開終端機 (Terminal) 或命令提示字元 (CMD)，進入 `lab_software_test/Back_end` 資料夾。

```bash
cd lab_software_test/Back_end
```

**步驟 2：建立並啟動虛擬環境 (建議)**
為了避免套件衝突，建議建立虛擬環境。

*   **Windows:**
    ```bash
    python -m venv venv
    venv\Scripts\activate
    ```
*   **macOS / Linux:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

**步驟 3：安裝依賴套件**
使用 `requirements.txt` 安裝所有需要的 Python 套件。

```bash
pip install -r requirements.txt
```
*注意：如果安裝 `opencv-python` 遇到問題，請確保 pip 已更新至最新版本 (`pip install --upgrade pip`)。*

**步驟 4：執行資料庫遷移**
初始化資料庫結構。

```bash
python manage.py migrate
```

**步驟 5：啟動開發伺服器**
執行以下指令啟動 Django 伺服器。

```bash
python manage.py runserver
```

伺服器預設將在 `http://127.0.0.1:8000/` 運行。

---

## 2. React 前端安裝教學

### 前置需求
*   已安裝 **Node.js** (建議 v18 或以上)。
*   已安裝 **npm** (通常隨 Node.js 附帶)。

### 手把手步驟

**步驟 1：進入前端目錄**
打開新的終端機視窗，進入 `lab_software_test/Front_end` 資料夾。

```bash
cd lab_software_test/Front_end
```

**步驟 2：安裝依賴套件**
下載 `package.json` 中定義的所有 Node 模組。

```bash
npm install
```

**步驟 3：啟動開發伺服器**
執行 React 開發伺服器，支援熱重載 (Hot Reload)。

```bash
npm start
```

伺服器預設將在 `http://localhost:3000/` 運行。

> **注意**：如果前端需要呼叫後端 API，請確保 Django 後端伺服器 (Port 8000) 已經啟動。

---

## 3. Docker 安裝與執行教學

如果您不想手動配置環境，可以使用 Docker 快速啟動。

### 前置需求
*   已安裝 **Docker** Desktop (Windows/Mac) 或 Docker Engine (Linux)。

### 手把手步驟

#### Option A: 個別建置並執行 (手動)

**1. 建置並執行後端 (Django)**

進入 `Back_end` 目錄建置映像檔：

```bash
cd lab_software_test/Back_end
docker build -t my-django-backend .
```

執行後端容器 (對應本機 8000 Port)：

```bash
docker run -d -p 8000:8000 --name backend-container my-django-backend
```

**2. 建置並執行前端 (React + Nginx)**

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

#### Option B: 使用 Docker Compose (若有)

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
