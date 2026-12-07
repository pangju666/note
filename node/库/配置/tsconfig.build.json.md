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
  "exclude": ["src/**/*.test.ts", "src/**/*.spec.ts"]  
}
```