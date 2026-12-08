```typescript
/// <reference types="vitest" />  
import { defineConfig } from "vitest/config";  
import { fileURLToPath } from "node:url";  
  
const path = (p: string) => fileURLToPath(new URL(p, import.meta.url));  
  
export default defineConfig({  
  resolve: {  
    alias: {  
      "@": path("./src"),  
    },  
  },  
  test: {  
    globals: true,  
    environment: "node",  
    include: ["test/**/*.test.ts"],  
    coverage: {  
      provider: "v8",  
      include: ["src/**/*.ts"],  
      exclude: [  
      ],  
      reporter: ["text", "html"],  
    },  
  },  
});
```