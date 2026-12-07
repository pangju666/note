```js
const {app, ipcMain, dialog, BrowserWindow, protocol, net} = require('electron');  
const path = require('path');  
const {database, initTable} = require('./database');  
// 屏蔽安全警告  
process.env['ELECTRON_DISABLE_SECURITY_WARNINGS'] = 'true';  
  
// 创建浏览器窗口时，调用这个函数。  
const createWindow = () => {  
    const win = new BrowserWindow({  
        show: false,  
        webPreferences: {  
            contextIsolation: false,  
            nodeIntegration: true,  
            webSecurity: false,  
            preload: path.join(__dirname, "preload.js"),  
        },  
    });  
    win.setMenu(null);  
    win.maximize();  
    win.show();  
  
    // development模式  
    if (process.env.VITE_DEV_SERVER_URL) {  
        win.loadURL(process.env.VITE_DEV_SERVER_URL);  
        // 开启调试台  
        win.webContents.openDevTools();  
    } else {  
        win.loadFile(path.join(__dirname, '../dist/index.html'));  
    }  
  
    ipcMain.handle('open-folder-dialog', async (event, defaultPath) => {  
        return dialog.showOpenDialog(win, {  
            title: "选择目录",  
            defaultPath: defaultPath, // 指定打开默认目录  
            properties: ['openDirectory'] // 指定为选择文件夹  
        });  
    });  
  
    ipcMain.handle('open-file-dialog', async (event, defaultPath) => {  
        return dialog.showOpenDialog(win, {  
            title: "选择文件",  
            defaultPath: defaultPath,  
            properties: ['openFile'],  
            filters: [  
                {name: '视频文件', extensions: ['ts', 'avi', 'mp4', 'rmvb', 'mkv']},  
            ]  
        });  
    });  
  
    ipcMain.handle('open-cover-dialog', async (event, defaultPath) => {  
        return dialog.showOpenDialog(win, {  
            title: "选择封面",  
            defaultPath: defaultPath,  
            properties: ['openFile'],  
            filters: [  
                {name: '图像文件', extensions: ['jpg', 'jpeg', 'png', 'webp']},  
            ]  
        });  
    });  
};  
  
// Electron 会在初始化后并准备  
app.whenReady().then(async () => {  
    initTable();  
    createWindow();  
  
    app.on('activate', () => {  
        if (BrowserWindow.getAllWindows().length === 0) {  
            createWindow();  
        }  
    });  
  
    protocol.registerFileProtocol('local', (request, callback) => {  
        const url = request.url.substring(7);  
        callback(decodeURIComponent(url));  
    });  
});  
  
app.on('window-all-closed', () => {  
    database.close();  
    if (process.platform !== 'darwin') {  
        app.quit();  
    }  
});
```