```javascript
import { defineConfig } from "vite";
import vue from "@vitejs/plugin-vue";
import AutoImport from "unplugin-auto-import/vite";
import Components from "unplugin-vue-components/vite";
import { resolve } from "node:path";
import { NaiveUiResolver } from "unplugin-vue-components/resolvers";
import { compression } from "vite-plugin-compression2";

export default defineConfig({
  resolve: {
    alias: {
      "~": fileURLToPath(new URL("./", import.meta.url)),
      "@": fileURLToPath(new URL("./src", import.meta.url)),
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
  plugins: [
    vue({
      template: {
        compilerOptions: {
          isCustomElement: (tag) => tag.startsWith("babylon-"),
        },
      },
    }),
    AutoImport({
      dts: false,
      imports: [
        "vue",
        { 
          "naive-ui": ["useMessage", "useDialog", "useNotification", "useLoadingBar"], 
        },
      ],
    }),
    Components({
      dts: false,
      resolvers: [NaiveUiResolver()],
    }),
    compression({ algorithms: ["gzip", "brotliCompress"] }),
  ],
  server: { 
    host: true, 
    port: 5173, 
    proxy: { 
      "/api": { 
        target: "http://localhost:8080", 
        changeOrigin: true, 
      }, 
    }, 
  },
  build: {
    minify: 'oxc',
    cssMinify: "lightningcss",
    sourcemap: false,
    chunkSizeWarningLimit: 1500,
    rolldownOptions: { 
      output: { 
        advancedChunks: { 
          groups: [ 
            { name: "vue", test: /[\\/]node_modules[\\/](vue|@vue|vue-router|pinia)[\\/]/ }, 
            { name: "naive", test: /[\\/]node_modules[\\/]naive-ui[\\/]/ }, 
          ], 
        }, 
      }, 
    }
  },
  optimizeDeps: { include: ["vue", "vue-router", "pinia", "naive-ui"], },
});
```