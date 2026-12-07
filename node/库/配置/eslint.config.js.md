```javascript
import js from "@eslint/js";  
import tseslint from "typescript-eslint";  
import { defineConfig, globalIgnores } from "eslint/config";  
import prettier from "eslint-config-prettier";  
import globals from "globals";  
  
export default defineConfig([  
  globalIgnores(["dist"]),  
  {  
    extends: [js.configs.recommended, tseslint.configs.recommended, prettier],  
    languageOptions: {  
      globals: {  
        ...globals.browser,  
        //...globals.node,  
      },  
    },  
    linterOptions: {  
      reportUnusedDisableDirectives: true,  
    },  
  },  
  {  
    files: ["**/*.test.ts"],  
    rules: {  
      "@typescript-eslint/no-explicit-any": "off",  
      "no-console": "off",  
    },  
  },  
]);
```