# 史鑑六卷

中二中國歷史 · 上考溫習。以單文件 HTML 提供講史動畫、小回顧與八語切換。

**[開啟正式網站](https://zengkinming-a11y.github.io/)**

## 使用方式

- **直接使用：** 打開上方正式網站。
- **本地使用：** 下載本倉庫的 `index.html`，再用瀏覽器開啟。
- **公開備份：** [shijian6](https://github.com/zengkinming-a11y/shijian6) 只作備份，不自動部署。

## 倉庫定位

這裡是正式網站的公開發布倉庫。主要文件如下：

```text
.
├── index.html                 # 完整單頁應用
├── robots.txt
└── .github/workflows/
    └── publish.yml            # 下載、校驗並發布應用
```

## 發布與完整性校驗

`.github/workflows/publish.yml` 會從設定的 `APP_URL` 下載應用，先檢查文件大小，再以 `EXPECT_SHA` 核對 SHA-256；只有校驗通過且內容有變化時，才會提交新的 `index.html`。

更新發布來源時，必須同時更新工作流內的 `APP_URL` 與 `EXPECT_SHA`，不要跳過雜湊校驗。也可用以下命令手動核對本地文件：

```bash
sha256sum index.html
```

macOS 可使用：

```bash
shasum -a 256 index.html
```

## English

A single-file Chinese History revision app featuring narrated animations, short reviews and eight-language switching.

KinMing × GPT6.3 Astra 製作
