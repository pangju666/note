```json
{  
  "$schema": "https://schema.tauri.app/config/2",  
  "productName": "test",  
  "version": "0.1.0",  
  "identifier": "io.github.pangju666.test",  
  "build": {  
    "beforeDevCommand": "pnpm run dev",  
    "devUrl": "http://127.0.0.1:1420",  
    "beforeBuildCommand": "pnpm run build",  
    "frontendDist": "../dist"  
  },  
  "app": {  
    "windows": [  
      {  
        "title": "test",  
        "width": 800,  
        "height": 600,  
        "maximized": true,  
        "fullscreen": false,  
        "noRedirectionBitmap": true  
      }  
    ],  
    "security": {  
      "csp": {  
        "default-src": ["'self'"],  
        "style-src": ["'self'", "'unsafe-inline'"],  
        "img-src": ["'self'", "asset:", "http://asset.localhost", "https://asset.localhost", "data:", "blob:"],  
        "font-src": ["'self'", "asset:", "http://asset.localhost", "https://asset.localhost"]  
      },  
      "assetProtocol": {  
        "enable": true,  
        "scope": ["**"]  
      }  
    }  
  },  
  "bundle": {  
    "active": true,  
    "targets": [],  
    "icon": [  
      "icons/icon.ico"  
    ]  
  }  
}
```