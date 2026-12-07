```js
import {defineConfig} from 'vite'  
import vue from '@vitejs/plugin-vue'  
import electron from 'vite-plugin-electron'  
import AutoImport from "unplugin-auto-import/vite";  
import Components from "unplugin-vue-components/vite";  
import {NaiveUiResolver} from "unplugin-vue-components/resolvers";  
import viteCompression from "vite-plugin-compression";  
import removeConsole from "vite-plugin-remove-console";  
import * as path from "path";  
  
// https://vite.dev/config/  
export default defineConfig({  
    resolve: {  
        alias: {  
            // eslint-disable-next-line no-undef  
            "@": path.resolve(__dirname, "./src"),  
        },  
    },  
    css: {  
        preprocessorOptions: {  
            less: {  
                javascriptEnabled: true,  
                math: "always",  
            },  
        },  
    },  
    build: {  
        exclude: [  
            'data.db',  
            "config.json"  
        ]  
    },  
    plugins: [  
        AutoImport({  
            imports: [  
                "vue",  
                {  
                    "naive-ui": ["useMessage"],  
                },  
            ],  
        }),  
        Components({  
            resolvers: [NaiveUiResolver()],  
        }),  
        viteCompression(),  
        removeConsole(),  
        vue(),  
        electron({  
            // 主进程入口文件  
            entry: './src-electron/main.js'  
        }),  
  
    ],  
    sourceMap: false,  
})
```