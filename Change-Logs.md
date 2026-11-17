舊版 <= 5.0.10
https://aotter.gitbook.io/android/support/change-logs

mediation 套件的 POM 會宣告配對的 `trek-ads` 版本，由 Gradle 自動拉入，接入端不用自己加 `trek-ads`。版本配對與 Google Mobile Ads SDK 相容性見 [COMPATIBILITY.md](https://github.com/aotter/aotter-trek-mediation-android/blob/release/COMPATIBILITY.md)。

# Release
### 2026/11/17 - Mediation `5.6.6`（Recommend）
- 搭配 `trek-ads` 5.6.6
- `trek-ads` 5.6.6：修正 App 用 R8 full mode（Android Gradle Plugin 8.0 起預設）壓縮後，每個 Trek 請求都在執行時失敗、AdMob 與 Ad Manager 只收到 no fill 的問題；`trek-ads` 自帶需要的 keep 規則，Retrofit 升到 2.12.0
- AdMob、Ad Manager adapter 自帶 Room 的 keep 規則：Google Mobile Ads SDK 帶進的舊版 WorkManager，其 Room 規則沒有保留資料庫的建構子，App 用 R8 full mode 壓縮後會一啟動就當在 `WorkDatabase`
- 還在 5.6.5 以前的 App：升級到 5.6.6，或在 App 的 ProGuard 檔加上 [R8 full mode](https://aotter.gitbook.io/android/android/get-started/proguard#r8-full-mode) 的兩條規則，以及 [Proguard](https://aotter.gitbook.io/android/integration-of-third-party-ad-network/admob/proguard) 列出的 Room 規則

### 2026/11/05 - Mediation `5.6.5`
- 搭配 `trek-ads` 5.6.5
- AdMob、Ad Manager 原生廣告 extras 新增 `adType`，表示廣告所屬的 Trek 版位類型：`NATIVE`（Native Ad 版位）、`NATIVE_MULTIMEDIA`（Native Multimedia Ad 版位）、`BANNER`；其他版位類型不帶這個 key
- Trek 沒有廣告可填時回報 `ERROR_CODE_NO_FILL`，其他失敗回報 `ERROR_CODE_INTERNAL_ERROR`
- `trek-ads` 5.6.5：載入失敗改帶錯誤碼 `TrekAdError`（800 沒有廣告、900 其他失敗、901 尚未初始化、1000 placeUid 空白），尚未初始化時載入不再拋出例外；新增 `onAdMediaLoaded`；`constraintlayout` 改為 `api` 依賴；OkHttp logging-interceptor 升到 4.12.1
- `COMPATIBILITY.md` 補上 GMA Next-Gen SDK 列

### 2026/10/22 - Mediation `5.6.4`
- 搭配 `trek-ads` 5.6.4
- adapter 預設不再寫 logcat，log 改依 `TrekAds.setLogLevel()`
- `trek-ads` 5.6.4：SDK 預設不再寫 logcat（`TrekAds.setLogLevel(TrekLogLevel)`，預設 `NONE`）；Open Measurement SDK 升到 1.6.9

### 2026/08/28 - Mediation `5.6.3`
- mediation-only，搭配 `trek-ads` 5.6.2
- 修正 5.6.2 迴歸：原生廣告版型沒有 `MediaView` 時，曝光與可視度量測失效；有 `MediaView` 的版型不受影響
- Next-Gen SDK：自己繪製主圖的版型改用 `registerNativeAd(ad, null)`，不要註冊隱形的 `MediaView`
- 新增 `COMPATIBILITY.md`

### 2026/08/21 - Mediation `5.6.2`
- 搭配 `trek-ads` 5.6.2
- AdMob、Ad Manager adapter 支援 GMA Next-Gen SDK（`com.google.android.libraries.ads.mobile.sdk:ads-mobile-sdk`），Next-Gen 需要 `minSdkVersion 24`；5.6.1 以前在 Next-Gen 上原生廣告會 `NoClassDefFoundError`，banner 不受影響
- 新增 Next-Gen demo（`admob-nextgen`）

### 2026/08/19 - Mediation `5.6.1`
- 搭配 `trek-ads` 5.6.1
- adapter 會回報初始化完成，`MobileAds.initialize()` 不再等滿 30 秒 timeout
- 原生廣告 extras 新增 `adSizeWidth`／`adSizeHeight`
- `trek-ads` 5.6.1：影片廣告不再強制 16:9，依伺服器回報的素材尺寸

### 2026/08/17 - Mediation `5.6.0`
- 搭配 `trek-ads` 5.6.0
- ⚠️ 改以 Google Mobile Ads SDK 25.x 建置，app 需要 `minSdkVersion 23`；還在 GMA 21.x–24.x 的 app 請留在 `5.0.9`
- 修正回報給 AdMob／Ad Manager 的 media aspect ratio 方向；版型若依 `mediaContent.aspectRatio` 計算尺寸，升級後請重新確認

# 版本表
| Mediation version | trek-ads version | minSdkVersion | Release Date |
| :---------------: | :--------------: | :-----------: | ------------ |
| 5.6.6 | 5.6.6 | 23 | 2026/11/17 |
| 5.6.5 | 5.6.5 | 23 | 2026/11/05 |
| 5.6.4 | 5.6.4 | 23 | 2026/10/22 |
| 5.6.3 | 5.6.2 | 23 | 2026/08/28 |
| 5.6.2 | 5.6.2 | 23 | 2026/08/21 |
| 5.6.1 | 5.6.1 | 23 | 2026/08/19 |
| 5.6.0 | 5.6.0 | 23 | 2026/08/17 |
