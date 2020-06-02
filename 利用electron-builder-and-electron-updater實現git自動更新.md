摸了兩天，在網路上找了好多資料，終於把electron-builder跟electron-updater大概摸到可以自動更新了。
把流程紀錄一下，當作備忘囉。

首先，在自己的github裡面，新增一個repository。
在這邊我叫它autoUpdatePractice。

接下來在專案的根目錄，npm install electron-builder --dev --save 跟 npm install electron-updater --save
藉此來安裝這兩個打包跟自動更新的套件。

然後參照官方提供的
https://github.com/iffy/electron-updater-example
這個頁面裡所描述的步驟
在package.json裡面的script加入打包跟上傳的script  如下

![](https://i.imgur.com/YdoZOnk.jpg)

另外加入publish

![](https://i.imgur.com/dL8wBXZ.jpg)

裡面的provider，因為是使用github，所以一定要填"github"
owner跟repo理論上會從.git裡面抓取，保險起見可以加上去

![](https://i.imgur.com/ldeEDZK.jpg)

buile裡面的屬性，asar = false是因為裡面還包了一層express，所以在child_process.spawn的時候如果是asar檔會有讀取上的問題
nsis的oneClick是一鍵安裝，可以最簡化安裝手續。如果要讓使用者可以自行選擇較細部的安裝選項，則將oneClick跟perMachine都設為false
詳細可以參考https://www.electron.build/generated/nsisoptions

然後參照https://github.com/iffy/electron-updater-example 裡面的main.js跟index.html，
在main.js記得引入autoUpdater
`const { autoUpdater } = require("electron-updater");`
加入autoUpdater的事件監聽器跟設定

![](https://i.imgur.com/9LJhMCw.jpg)

// 更新下載進度事件

![](https://i.imgur.com/VIsVdg9.jpg)

// 透過main程序發送事件給renderer程序，提示更新訊息

![](https://i.imgur.com/jvvHkVf.jpg)

然後在createWindow之後，加上autoUpdater.checkForUpdatesAndNotify()

在app.on("wondow-all-closed")裡面加上
autoUpdater.quitAndInstall()

然後就可以打包了
在根目錄運行npm run build_win
就會開始打包跟放上github
在windows下打包完會有六個檔
![](https://i.imgur.com/eXBZzOb.jpg)
在github上的release頁籤會有draft(草稿)
點進去之後按Publish release

下載並安裝這個exe檔，然後更新package.json裡面的version，再打包一次。再去release頁籤publish release一次。
執行剛才安裝好的執行檔，應該就可以看到自動更新啟動了。

如果需要調整更新檔下載完畢的windows提示訊息，要去node-modules/electron-updater/out/AppUpdater.js修改checkForUpdatesAndNotify()裡面的訊息