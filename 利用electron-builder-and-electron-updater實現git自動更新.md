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
`"scripts": {`
    `"start": ".\\node_modules\\node\\bin\\node.exe start-electron.js",`
    `"pack": "electron-builder --dir",`
    `"dist": "electron-builder",`
    `"build_win": "electron-builder --win --x64 -p always",`
    `"build_mac": "electron-builder --mac --x64 -p always"`
`}`

另外加入publish
`"publish": [`
    `{`
      `"provider": "github",`
      `"owner": "pmcheng99",`
      `"repo": "autoUpdatePracetice"`
    `}`
  `],`
裡面的provider，因為是使用github，所以一定要填"github"
owner跟repo理論上會從.git裡面抓取，保險起見可以加上去

`"build": {`
    `"appId": "com.cilent.app.electronbuild",`
    `"productName": "electron-build",`
    `"asar": false,`
    `"directories": {`
      `"output": "build"`
    `},`
    `"files": [`
      `"**/*",`
      `"!release-builds"`
    `],`
    `"mac": {`
      `"target": [`
        `"dmg",`
        `"zip"`
      `]`
    `},`
    `"win": {`
      `"target": [`
        `"nsis",`
        `"zip"`
      `]`
    `},`
    `"nsis": {`
      `"oneClick": true,`
      `"perMachine": false,`
      `"createDesktopShortcut": true,`
      `"runAfterFinish": true`
    `}`
  `}`
buile裡面的屬性，asar = false是因為裡面還包了一層express，所以在child_process.spawn的時候如果是asar檔會有讀取上的問題
nsis的oneClick是一鍵安裝，可以最簡化安裝手續。如果要讓使用者可以自行選擇較細部的安裝選項，則將oneClick跟perMachine都設為false
詳細可以參考https://www.electron.build/generated/nsisoptions

然後參照https://github.com/iffy/electron-updater-example裡面的main.js跟index.html，
在main.js記得引入autoUpdater
`const { autoUpdater } = require("electron-updater");`
加入autoUpdater的事件監聽器跟設定
`autoUpdater.autoDownload = true;

autoUpdater.on('error', function (error) {
  sendUpdateMessage('Error in auto-updater. ' + error)
});
autoUpdater.on('checking-for-update', function () {
  sendUpdateMessage("Checking for update...")
});
autoUpdater.on('update-available', function (info) {
  sendUpdateMessage('Update available.')
});
autoUpdater.on('update-not-available', function (info) {
  sendUpdateMessage('Update not available.')
});

// 更新下載進度事件

autoUpdater.on('download-progress', function (progressObj) {
  let log_message = "Download speed: " + progressObj.bytesPerSecond;
  log_message = log_message + ' - Downloaded ' + progressObj.percent + '%';
  log_message = log_message + ' (' + progressObj.transferred + "/" + progressObj.total + ')';
  mainWindow.webContents.send(log_message);
})
autoUpdater.on('update-downloaded', (info) => {
  sendUpdateMessage('Update downloaded');
});

// 透過main程序發送事件給renderer程序，提示更新訊息
function sendUpdateMessage(text) {
  mainWindow.webContents.send('message', text)
}`

然後在createWindow之後，加上autoUpdater.checkForUpdatesAndNotify()

在app.on("wondow-all-closed")裡面加上
autoUpdater.quitAndInstall()

切換到index.html
在script標籤裡加上
const { ipcRenderer } = require("electron"),
引用ipcRenderer，讓main.js跟index.html可以溝通
加上
`ipcRenderer.on("message", (event, text) => {`
            `console.log(text);`
            `this.tips = text;`
      `});`
讓message可以印出來

然後就可以打包了
在根目錄運行npm run build_win
就會開始打包跟放上github
在windows下打包完會有六個檔
![](https://i.imgur.com/eXBZzOb.jpg)
在github上的release頁籤會有draft(草稿)
點進去之後按Publish release

下載並安裝這個exe檔，然後更新package.json裡面的version，再打包一次。再去release頁籤publish release一次。
執行剛才安裝好的執行檔，應該就可以看到自動更新啟動了。