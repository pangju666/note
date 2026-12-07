```json
{  
  "extends": "@vue/tsconfig/tsconfig.json",  
  "compilerOptions": {  
    "types": ["node", "vite/client"],  
    "paths": {  
      "@/*": ["./src/*"]  
    }  
  },  
  "include": ["src/**/*", "src/**/*.vue", "types/**/*", "vite.config.ts"]  
}
```