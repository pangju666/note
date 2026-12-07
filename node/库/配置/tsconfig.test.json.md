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