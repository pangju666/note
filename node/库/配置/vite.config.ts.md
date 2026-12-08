```typescript
import { defineConfig } from "vite";  
import { fileURLToPath } from "node:url";  
import { globSync, readFileSync } from "node:fs";  
import { isAbsolute, relative, resolve, sep } from "node:path";  
import dts from "unplugin-dts/vite";  
  
const r = (p: string) => fileURLToPath(new URL(p, import.meta.url));  
  
const pkg = JSON.parse(readFileSync(r("./package.json"), "utf8")) as {  
  dependencies?: Record<string, string>;  
};  
  
const external = [  
  /^node:/,  
  ...Object.keys(pkg.dependencies ?? {}).map(  
    (name) => new RegExp(`^${name}(/|$)`),  
  ),  
];  
  
const SRC_DIR = r("src");  
  
const toEntryName = (file: string): string => {  
  const abs = isAbsolute(file) ? file : resolve(file);  
  return relative(SRC_DIR, abs).split(sep).join("/").replace(/\.ts$/, "");  
};  
  
const entries = Object.fromEntries(  
  globSync("src/**/*.ts", { exclude: ["**/*.test.ts", "**/*.spec.ts"] }).map(  
    (file) => [toEntryName(file), r(file)],  
  ),  
);  
  
export default defineConfig({  
  plugins: [  
    dts({  
      include: ["src"],  
      exclude: ["**/*.test.ts", "**/*.spec.ts"],  
      outDirs: "dist/types",  
      tsconfigPath: "./tsconfig.build.json",  
    }),  
  ],  
  build: {  
    outDir: "dist",  
    emptyOutDir: true,  
    target: "es2022",  
    minify: false,  
    sourcemap: true,  
    lib: {  
      entry: entries,  
      formats: ["es", "cjs"],  
      fileName: (format, entryName) =>  
        format === "es" ? `${entryName}.js` : `${entryName}.cjs`,  
    },  
    rollupOptions: {  
      external,  
      output: {  
        preserveModules: true,  
        preserveModulesRoot: "src",  
        exports: "named",  
      },  
    },  
  },  
});
```


**vite.config.umd.ts**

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