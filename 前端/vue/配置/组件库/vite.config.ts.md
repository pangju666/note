```typescript
import { defineConfig } from "vite";  
import vue from "@vitejs/plugin-vue";  
import dts from "unplugin-dts/vite";  
import { createRequire } from "node:module";  
import { fileURLToPath } from "node:url";  
  
const pkg = createRequire(import.meta.url)("./package.json") as {  
  dependencies?: Record<string, string>;  
  peerDependencies?: Record<string, string>;  
};  
  
const path = (p: string) => fileURLToPath(new URL(p, import.meta.url));  
  
const externalPkgs = [  
  ...Object.keys(pkg.dependencies ?? {}),  
  ...Object.keys(pkg.peerDependencies ?? {}),  
];  
  
const external = (id: string) => {  
  if (/^node:/.test(id)) return true;  
  return externalPkgs.some((p) => id === p || id.startsWith(`${p}/`));  
};  
  
export default defineConfig({  
  resolve: {  
    alias: {  
      "@": path("./src"),  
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
    dts({  
      tsconfigPath: "./tsconfig.build.json",  
      include: ["src"],  
      entryRoot: "src",  
      outDirs: "dist/types",  
    }),  
  ],  
  build: {  
    target: "esnext",  
    outDir: "dist",  
    emptyOutDir: true,  
    lib: {  
      entry: path("./src/index.ts"),  
      fileName: (format) => (format === "es" ? "index.js" : "index.cjs"),  
      formats: ["es", "cjs"],  
      cssFileName: "file-viewer",  
    },  
    rolldownOptions: {  
      external,  
    },  
    minify: false,  
    sourcemap: true,  
  },  
});
```