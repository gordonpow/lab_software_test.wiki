# Django 後端安裝教學

本文件提供專案後端 (Django) 的詳細安裝與執行步驟。

## 前置需求
*   已安裝 **Python 3.10** 或以上版本。
*   (建議) 已安裝 `virtualenv` 或 `venv` 用於建立虛擬環境。
*   若在 Linux 環境，需安裝 OpenCV 依賴庫 (`libgl1`, `libglib2.0-0`)。

---

## 手把手步驟

### 步驟 1：進入後端目錄
打開終端機 (Terminal) 或命令提示字元 (CMD)，進入 `lab_software_test/Back_end` 資料夾。

```bash
cd lab_software_test/Back_end
```

---

### 步驟 2：建立並啟動虛擬環境 (建議)
為了避免套件衝突，建議建立虛擬環境。請選擇對應作業系統的指令：

**Windows**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Conda**
```bash
conda create -n myenv python=3.10
conda activate myenv
```

---

### 步驟 3：安裝依賴套件
安裝需要的 Python 套件。

```bash
pip install django django-cors-headers requests
```
> **注意**：如果安裝 `opencv-python` 遇到問題，請確保 pip 已更新至最新版本 (`pip install --upgrade pip`)。

---

### 步驟 4：建立專案
若尚未建立專案，請執行以下指令：

```bash
django-admin startproject my_backend .
```
> **注意**：`my_backend` 是你的專案名稱，可以自定義。

---

### 步驟 4-1：建立管理員帳號
此步驟為選擇性，若需要進入後台管理介面請執行：

```bash
python manage.py createsuperuser
```
> **注意**：建立管理員帳號後，可以透過 `http://localhost:8000/admin/` 登入管理後台。

---

### 步驟 5：啟動開發伺服器
執行以下指令啟動 Django 伺服器。

```bash
python manage.py runserver
```

伺服器預設將在 `http://127.0.0.1:8000/` 運行。
