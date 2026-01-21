# Django 後端安裝教學

本文件提供專案後端 (Django) 的詳細安裝與執行步驟。

## 前置需求
*   已安裝 **Python 3.10** 或以上版本。
*   (建議) 已安裝 `virtualenv` 或 `venv` 用於建立虛擬環境。
*   若在 Linux 環境，需安裝 OpenCV 依賴庫 (`libgl1`, `libglib2.0-0`)。

## 手把手步驟

### 步驟 1：進入後端目錄
打開終端機 (Terminal) 或命令提示字元 (CMD)，進入 `lab_software_test/Back_end` 資料夾。

```bash
cd lab_software_test/Back_end
```

### 步驟 2：建立並啟動虛擬環境 (建議)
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

### 步驟 3：安裝依賴套件
使用 `requirements.txt` 安裝所有需要的 Python 套件。

```bash
pip install -r requirements.txt
```
*注意：如果安裝 `opencv-python` 遇到問題，請確保 pip 已更新至最新版本 (`pip install --upgrade pip`)。*

### 步驟 4：執行資料庫遷移
初始化資料庫結構。

```bash
python manage.py migrate
```

### 步驟 5：啟動開發伺服器
執行以下指令啟動 Django 伺服器。

```bash
python manage.py runserver
```

伺服器預設將在 `http://127.0.0.1:8000/` 運行。
