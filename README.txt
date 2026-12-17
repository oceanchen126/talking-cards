每週談天抽卡：獨立版

檔案：
index.html            主程式（最上面要貼 Firebase 設定和兩人的 Email）
firestore.rules       資料庫權限規則（改成你們兩人的 Email，貼到 Firebase）
manifest.webmanifest  讓手機可以「加入主畫面」變成 app
sw.js                 讓 app 可以離線打開
icon-*.png            app 圖示

之後改了 index.html，記得把 sw.js 第一行的 talkcards-v1 改成 v2、v3…，手機上才會更新。
