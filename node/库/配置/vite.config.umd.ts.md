```typescript
import { defineConfig } from "vite";  
import { fileURLToPath } from "node:url";  
  
const r = (p: string) => fileURLToPath(new URL(p, import.meta.url));  
  
export default defineConfig({  
  build: {  
    outDir: "dist",  
    emptyOutDir: false,  
    target: "es2020",  
    minify: "oxc",  
    sourcemap: true,  
    lib: {  
      entry: r("src/index.ts"),  
      name: "PangjuUtils",  
      formats: ["umd"],  
      fileName: () => "index.umd.js",  
    },  
  },  
});
```