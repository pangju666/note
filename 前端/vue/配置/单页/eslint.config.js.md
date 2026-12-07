```javascript
import js from "@eslint/js"; 
import vue from "eslint-plugin-vue"; 
import prettier from "eslint-config-prettier"; 
import globals from "globals"; 
import { defineConfig, globalIgnores } from "eslint/config";

export default defineConfig([ 
  globalIgnores(["dist"]), 
  js.configs.recommended, 
  ...vue.configs["flat/recommended"], 
  { 
    languageOptions: { 
      globals: { ...globals.browser }, 
    }, 
  }, 
  prettier, 
]);
```