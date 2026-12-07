```typescript
import {defineConfig} from 'vite'  
import vue from '@vitejs/plugin-vue'  
import AutoImport from "unplugin-auto-import/vite";  
import Components from "unplugin-vue-components/vite";  
import {NaiveUiResolver} from "unplugin-vue-components/resolvers";  
import viteCompression from "vite-plugin-compression";  
import removeConsole from "vite-plugin-remove-console";  
import * as path from "path";  
  
// https://vite.dev/config/  
export default defineConfig({  
    base: "./",  
    resolve: {  
        alias: {  
            // eslint-disable-next-line no-undef  
            "@": path.resolve(import.meta.dirname, "./src"),  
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
            'data.db-shm',  
            'data.db-wal',  
        ]  
    },  
    clearScreen: false,  
    server: {  
        port: 1420,  
        strictPort: true,  
        host: "127.0.0.1",  
        hmr: {  
                protocol: "ws",  
                host: "127.0.0.1",  
                port: 1421,  
        },  
        watch: {  
            ignored: ["**/src-tauri/**"],  
        },  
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
    ],  
    sourceMap: false,  
})
```