```json
{
	"main": "./src-electron/main.js",  
	"scripts": {  
	  "dev": "vite",  
	  "electron:build": "vite build && electron-builder"  
	},  
	"dependencies": {  
	  "@vicons/ionicons5": "^0.13.0",  
	  "better-sqlite3": "^13.2.0",  
	  "date-fns": "^4.4.0",  
	  "naive-ui": "^2.45.3",  
	  "vue": "^3.5.45",  
	  "vue-router": "^5.5.1"  
	},  
	"devDependencies": {  
	  "@vitejs/plugin-vue": "^6.0.11",  
	  "electron": "45.3.4",  
	  "electron-builder": "^26.18.0",  
	  "electron-builder-squirrel-windows": "^26.18.0",  
	  "electron-devtools-installer": "^4.0.0",  
	  "electron-rebuild": "^3.2.9",  
	  "less": "^4.9.1",  
	  "unplugin-auto-import": "^21.1.0",  
	  "unplugin-vue-components": "^32.1.0",  
	  "vite": "^8.3.8",  
	  "vite-plugin-compression": "^0.5.1",  
	  "vite-plugin-electron": "^1.2.0",  
	  "vite-plugin-remove-console": "^2.2.0"
	},  
	"build": {  
	  "productName": "shenshi-repository",  
	  "appId": "io.github.pangju666",  
	  "directories": {  
	    "output": "release/"  
	  },  
	  "win": {  
	    "target": [  
	      {  
	        "target": "portable",  
	        "arch": [  
	          "x64"  
	        ]  
	      }  
	    ]  
	  }  
	}
}
```