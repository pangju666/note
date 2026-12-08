```json
{  
  "extends": "@vue/tsconfig/tsconfig.json",  
  "compilerOptions": {  
    "types": ["node", "vite/client", "vitest/globals"],  
    "paths": {  
      "@/*": ["./src/*"]  
    }  
  },  
  "include": ["src/**/*", "types/**/*", "test/**/*", "vite.config.ts"],  
  "exclude": ["node_modules", "dist", ".histoire", "coverage"]  
}
```

**tsconfig.build.json**

```json
{  
  "extends": "./tsconfig.json",  
  "compilerOptions": {  
    "types": ["vite/client"]  
  },  
  "include": ["src/**/*", "types/**/*"],  
  "exclude": ["node_modules", "dist", "src/**/*.story.vue"]  
}
```

**tsconfig.test.json**

```json
{  
  "extends": "./tsconfig.json",  
  "compilerOptions": {  
    "types": ["node", "vite/client", "vitest/globals"]  
  },  
  "include": ["test/**/*", "types/**/*"],  
  "exclude": ["node_modules", "dist", ".histoire", "coverage"]  
}
```