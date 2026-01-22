# React 前端安裝教學

本文件提供專案前端 (React) 的詳細安裝與執行步驟。

## 前置需求
*   已安裝 **Node.js** (建議 v18 或以上)。
*   已安裝 **npm** (通常隨 Node.js 附帶)。

---

## 手把手步驟

### 步驟 1：建立 React 專案
若尚未建立專案，請使用 `npx create-react-app` 建立。

```bash
npx create-react-app Front_end
```
> **注意**：`Front_end` 是你的專案名稱，可以自定義。

---

### 步驟 2：進入前端目錄
打開新的終端機視窗，進入 `Front_end` 資料夾。

```bash
cd Front_end
```

---

### 步驟 3：安裝依賴套件
下載 `package.json` 中定義的所有 Node 模組，例如 `axios`。

```bash
npm install axios
```

---

### 步驟 4：啟動開發伺服器
執行 React 開發伺服器，支援熱重載 (Hot Reload)。

```bash
npm start
```

伺服器預設將在 `http://localhost:3000/` 運行。

> **注意**：如果前端需要呼叫後端 API，請確保 Django 後端伺服器 (Port 8000) 已經啟動。
