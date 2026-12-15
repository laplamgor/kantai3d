其他語言：[English](https://github.com/laplamgor/kantai3d/blob/main/README.md) [日本語](https://github.com/laplamgor/kantai3d/blob/main/README.ja.md)

> 相關代碼庫：
> * 安裝方式一 (PC Chrome)：[Chrome 擴充功能](https://github.com/laplamgor/kantai3d-chrome-extension)
> * 安裝方式二 (PC [poi](https://github.com/poooi/poi))：[Poi 瀏覽器插件](https://github.com/laplamgor/kantai3d-poi-plugin)
> * ~~安裝方式三 (PC Proxy)：[KanColle Cache Proxy Patcher](https://github.com/laplamgor/kantai3d-kccp-patcher)~~（已棄用）
> * 安裝方式四 (Android)：[GotoBrowser (2.6 或更新版本)](https://github.com/antest1/GotoBrowser) - Kantai3D 於其設定頁面中提供
> * 運行時補丁與存檔：[Kantai3D Depth Maps / metadata2.md](https://github.com/laplamgor/kantai3d-depth-maps)（託管 v5.0 統一補丁；~~手繪深度圖庫已棄用~~）
> * [深度圖生成器 (Apple Depth Pro 2)](https://github.com/laplamgor/kantai3d-depth-gen)
> * ~~貢獻者專用：[網頁版深度圖編輯器](https://github.com/laplamgor/kantai3d-online-editor)~~（已停止徵集貢獻；仍可用於預覽或測試非遊戲立繪）

# Kantai3D
Kantai3D 是艦隊收藏 (Kancolle - Kantai Collection) 的第三方模組 (MOD)。它為秘書艦帶來真實的透視 3D 視覺效果及互動式物理動態效果。

### 1. 透視 3D 效果 (v5.0 全面升級)：
![ezgif-5-acf95d0da0e8](https://user-images.githubusercontent.com/11514317/144702625-fcf94f94-adc7-4741-b098-976cf757c556.gif)  
![ezgif-5-651e1f9db9ac](https://user-images.githubusercontent.com/11514317/144702627-36642582-4b92-4af7-8c58-613d7acca56e.gif)

本模組並非使用 Live2D 技術。它採用自定義視差遮蔽映射 (Parallax Occlusion Mapping, POM) 著色器，結合 **16-bit 高精度深度圖** 模擬 3D 光線遮擋效果。

**v5.0 新特性：**
- **透視 3D 旋轉視角**：取代舊版正交平面傾斜，改為圍繞立繪中心在 3D 空間中真實旋轉，且在零傾斜角度時與原圖完全一致。
- **半透明斷層混合**：將前景與背景之間陡峭的深度斷層柔和地與後方被遮擋的畫面混合，大幅減少邊緣拉扯感。
- **流暢低耗效能**：透過 4x4 空白區域跳過優化及鼠標／陀螺儀平滑防跳變保護，即使在手機裝置上也能流暢運行。

### 2. 互動式物理效果 (v5.0 強化)：
![ezgif-7-39734d119569](https://user-images.githubusercontent.com/11514317/134775124-3ceb0bc6-a425-47c9-8219-5fb181767ade.gif)  
![ezgif-5-7d7de6bb4a51](https://user-images.githubusercontent.com/11514317/144702132-9954f9ad-f43a-41f3-8db9-6eceda3ca156.gif)

自 v5.0 起，物理效果除了跟隨視角傾斜與呼吸動畫晃動外，還支援 **鼠標／觸控劃過碰撞** 及 **點擊拖曳彈性拉扯**，並在靜止後自動休眠以節省資源。

### 3. 遊戲內切換介面 (v5.0 更新)：
![download](https://user-images.githubusercontent.com/11514317/166011636-9b9a93cc-5786-4983-91a1-963da70ce514.png)

在遊戲內設定視窗中可切換以下選項：
- **120 FPS**（PC 版客戶端）
- **Kantai3D V5.0**（全域開關）
- **目前立繪 3D**（v5.0 新增）：顯示最新載入立繪的 CG ID，可針對該立繪單獨開關 3D 效果並立即生效，停用清單會自動保存在本地。

# 支持的立繪

1. **[AI 生成 16-bit 深度圖 (Apple Depth Pro 2)](https://github.com/laplamgor/kantai3d-depth-gen)**
   - 現為主要且推薦的深度圖來源，幾乎涵蓋所有艦娘立繪。
   - 採用 **Apple Depth Pro 2** 模型自動生成 16-bit 深度資訊與自動物理權重區域，品質大幅超越過去的手繪深度圖。
2. ~~[自定義手繪深度圖](https://github.com/users/laplamgor/projects/3/views/1)~~（**已棄用**）
   - 由於 Apple Depth Pro 2 的生成品質已全面超越人工繪製，手繪深度圖已不再維護或需要人工補完。

# 安裝方法

目前 Kantai3D 支援以下平台：

PC Chrome 用戶請使用 [Chrome 擴充功能](https://github.com/laplamgor/kantai3d-chrome-extension)。

PC [poi](https://github.com/poooi/poi) 用戶請在瀏覽器插件管理頁面安裝 [專用插件](https://github.com/laplamgor/kantai3d-poi-plugin)。

~~其他 PC 用戶可通過 [KanColle Cache Proxy Patcher](https://github.com/laplamgor/kantai3d-kccp-patcher) 安裝。~~  
~~此方式需配合 [KC Cache Proxy](https://github.com/Tibowl/KCCacheProxy) 使用。~~（已棄用）

Android 用戶可使用 [GotoBrowser](https://github.com/antest1/GotoBrowser)，這是一款內置 Kantai3D 功能的第三方艦隊收藏瀏覽器應用。

# ~~貢獻自定義深度圖~~（已棄用）

> **已棄用：** 本項目已停止徵集手繪深度圖貢獻。由 **Apple Depth Pro 2**（[kantai3d-depth-gen](https://github.com/laplamgor/kantai3d-depth-gen)）自動生成的 16-bit 深度圖在精確度與立體細節上已遠超手繪深度圖。

[網頁版深度圖編輯器](https://github.com/laplamgor/kantai3d-online-editor) 與 [深度圖代碼庫](https://github.com/laplamgor/kantai3d-depth-maps) 仍會保留，可供您預覽 v5.0 透視 3D 著色器或測試非遊戲立繪使用。

# 免責聲明
Kantai3D 並非 DMM 官方認可的程式，使用可能違反其服務條款。

Kantai3D 通過修改本地遊戲客戶端（main.js）實現視覺效果，但不會修改任何遊戲內 API 請求與響應，因此不會影響正常遊戲流程或平衡。

請自行承擔使用風險。

本模組不包含任何原遊戲數據。存檔中的舊版自定義深度圖均為手工繪製，而 AI 生成的深度圖因潛在版權問題並未收錄於此開源項目中。

如有任何問題或疑問，請聯繫：laplamgor@gmail.com
