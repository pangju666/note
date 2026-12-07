```json
{  
  "name": "test",  
  "private": true,  
  "version": "0.0.0",  
  "author": "pangju666",  
  "description": "test",  
  "main": "./src-electron/main.js",  
  "scripts": {  
    "dev": "vite",  
    "build": "vite build",  
    "tauri-dev": "tauri dev",  
    "tauri:build": "tauri build --no-bundle"  
  },  
  "dependencies": {  
    "@tauri-apps/api": "^2",  
    "@tauri-apps/plugin-dialog": "^2.8.4",  
    "@tauri-apps/plugin-opener": "^2",  
    "@vicons/ionicons5": "^0.13.0",  
    "date-fns": "^4.4.0",  
    "es-toolkit": "^1.53.2",  
    "naive-ui": "^2.45.3",  
    "vue": "^3.5.45",  
    "vue-router": "^5.5.1"  
  },  
  "devDependencies": {  
    "@tauri-apps/cli": "^2",  
    "@vitejs/plugin-vue": "^6.0.11",  
    "less": "^4.9.1",  
    "unplugin-auto-import": "^21.1.0",  
    "unplugin-vue-components": "^32.1.0",  
    "vite": "^8.3.8",  
    "vite-plugin-compression": "^0.5.1",  
    "vite-plugin-remove-console": "^2.2.0"  
  }  
}
```