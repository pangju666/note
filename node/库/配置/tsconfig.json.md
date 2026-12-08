```json
{  
  "compilerOptions": {  
    // 仅做类型检查，不输出 JS 文件（实际打包交由 Vite 处理）  
    "noEmit": true,  
    // 模块系统设为 ESNext，以支持最新的 ESM 语法（如顶层 await 等）  
    "module": "ESNext",  
    // 编译目标设为 ES2020：库产物里可选链、空值合并直接原生可用，避免降级后与 Vite 的转换结果出现语义差异  
    "target": "ES2020",  
    // 声明运行环境支持 ES2022 语法和浏览器 DOM API；lib 不能低于 target，否则 Object.entries / flat / at 等 API 拿不到类型  
    "lib": ["ES2022", "DOM"],  
    // 使用 bundler 模块解析策略，完美适配 Vite/Rollup 的导入解析规则  
    "moduleResolution": "bundler",  
    // 强制所有文件按模块处理，避免无 import/export 的文件被当成全局脚本污染作用域  
    "moduleDetection": "force",  
    // 允许直接导入 JSON 文件  
    "resolveJsonModule": true,  
    // 禁止隐式的 this 类型，提升代码安全性  
    "noImplicitThis": true,  
    // 开启所有严格的类型检查规则  
    "strict": true,  
    // 强制使用 import type 语法导入纯类型，确保打包时类型代码被完美剔除  
    "verbatimModuleSyntax": true,  
    // 要求每个文件可被单独转译，满足 esbuild / Vite 逐文件编译的前提  
    "isolatedModules": true,  
    // 兼容 CommonJS 依赖的默认导入写法  
    "esModuleInterop": true,  
    // 使用 Object.defineProperty 定义类字段，符合最新的 ECMAScript 标准  
    "useDefineForClassFields": true,  
    // 强制文件名大小写一致，避免跨平台（如 Windows 与 Linux）部署时出现路径报错  
    "forceConsistentCasingInFileNames": true,  
    // 跳过第三方库（node_modules）的类型检查，大幅提升编译速度  
    "skipLibCheck": true,  
    // 构建脚本需要 Node，测试需要 vitest 全局  
    "types": ["node", "vitest/globals"]  
  },  
}
```

**tsconfig.build.json**

```json
{  
  // 继承基础配置，仅覆盖与产物相关的字段  
  "extends": "./tsconfig.json",  
  "compilerOptions": {  
    // 构建时必须允许输出，覆盖基础配置里的 noEmit    "noEmit": false,  
    // 生成 .d.ts 类型声明文件，方便在 IDE 中提供代码提示  
    "declaration": true,  
    // 生成 declarationMap，支持 IDE 中的“跳转到源文件”功能  
    "declarationMap": true,  
    // 只输出声明文件，JS 产物仍然交给 Vite / tsup    "emitDeclarationOnly": true,  
    // 声明文件输出目录，需与 package.json 的 exports 字段一一对应  
    "outDir": "dist",  
    // 声明产物只允许 Web 与 ES 标准库，Node 全局一律不可见  
    "types": []  
  },  
  // 指定需要参与编译的文件目录  
  "include": ["src/**/*.ts"],  
  // 排除测试文件，避免 d.ts 里混入 describe / it 的引用  
  "exclude":["test/**/*"]  
}
```

**tsconfig.test.json**

```json
{  
  // 继承基础配置，仅追加测试与构建脚本需要的全局类型  
  "extends": "./tsconfig.json",  
  "compilerOptions": {  
    "paths": {  
      "@/*": ["./src/*"]  
    }  
  },  
  // 指定需要参与编译的文件目录：源码 + 测试 + 构建配置  
  "include": ["src/**/*", "test/**/*", "vite.config.ts"]  
}
```