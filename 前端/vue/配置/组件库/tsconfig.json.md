```json
{  
  "extends": "@vue/tsconfig/tsconfig.json",  
  "compilerOptions": {  
    "paths": {  
      "@/*": ["./src/*"]  
    },  
    "types": ["node", "vite/client", "vitest/globals"]  
  },  
  "include": ["src/**/*", "test/**/*", "story/**/*", "vite.config.ts"],  
  "exclude": ["node_modules", "dist", ".histoire", "coverage"]  
}
```

**tsconfig.build.json**

```json
{  
  "extends": "./tsconfig.json",  
  "compilerOptions": {  
    "rootDir": "src",  
    "types": ["vite/client"]  
  },  
  "include": ["src/**/*"],  
  "exclude": [  
    "node_modules",  
    "dist",  
    ".histoire",  
    "coverage",  
    "src/**/*.story.vue"  
  ]  
}
```

**tsconfig.test.json**

```json
{  
  "extends": "./tsconfig.json",  
  "include": ["test/**/*", "vite.config.ts"],  
  "exclude": ["node_modules", "dist", ".histoire", "coverage"]  
}