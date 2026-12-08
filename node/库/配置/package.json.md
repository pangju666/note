```json
{  
  "name": "@pangju666/utils",  
  "private": false,  
  "version": "1.0.0",  
  "author": "pangju666",  
  "description": "胖橘 js 工具库",  
  "license": "Apache-2.0",  
  "type": "module",  
  "main": "./dist/index.cjs",  
  "module": "./dist/index.js",  
  "unpkg": "./dist/index.umd.js",  
  "jsdelivr": "./dist/index.umd.js",  
  "types": "./dist/types/index.d.ts",  
  "exports": {  
    ".": {  
      "types": "./dist/types/index.d.ts",  
      "import": "./dist/index.js",  
      "require": "./dist/index.cjs",  
      "default": "./dist/index.js"  
    },  
    "./package.json": "./package.json",  
    "./*": {  
      "types": "./dist/types/*.d.ts",  
      "import": "./dist/*.js",  
      "require": "./dist/*.cjs",  
      "default": "./dist/*.js"  
    }  
  },  
  "files": [  
    "dist",  
    "README.md",  
    "LICENSE"  
  ],  
  "sideEffects": false,  
  "engines": {  
    "node": ">=22.12.0" 
  },  
  "publishConfig": {  
    "access": "public"  
  },  
  "keywords": [  
    "utils",  
    "tools"  
  ],  
  "homepage": "https://github.com/pangju666/js-utils#readme",  
  "repository": {  
    "type": "git",  
    "url": "git+https://github.com/pangju666/js-utils.git"  
  },  
  "bugs": {  
    "url": "https://github.com/pangju666/js-utils/issues"  
  },  
  "scripts": {  
    "prepare": "husky",  
    "build": "vite build && vite build --config vite.config.umd.ts",  
    "test": "vitest run",  
    "test:coverage": "vitest run --coverage",  
    "eslint": "eslint . --fix",  
    "prettier": "prettier --write .",  
    "prepublishOnly": "pnpm run build && pnpm run test"  
  },  
  "dependencies": {  
    "@noble/hashes": "^2.4.0",  
    "base64-js": "^1.5.1",  
    "date-fns": "^4.4.0",  
    "es-toolkit": "^1.53.2",  
    "file-type": "^22.3.0",  
    "node-forge": "^1.4.4"  
  },  
  "devDependencies": {  
    "@eslint/js": "^10.0.1",  
    "@types/node": "^26.6.11",  
    "@types/node-forge": "^1.3.14",  
    "@vitest/coverage-v8": "^5.1.2",  
    "eslint": "^10.16.0",  
    "eslint-config-prettier": "^10.1.9",  
    "globals": "^17.15.0",  
    "husky": "^9.1.7",  
    "jsdom": "^31.0.1",  
    "lint-staged": "^17.6.3",  
    "prettier": "^3.10.2",  
    "typescript": "^5.9.3",  
    "typescript-eslint": "^8.74.0",  
    "unplugin-dts": "^1.1.2",  
    "vite": "^8.4.1",  
    "vitest": "^5.1.2"  
  },  
  "lint-staged": {  
    "*.{js,ts}": [  
      "eslint --fix --max-warnings=0"  
    ],  
    "*.{js,ts,json,md}": [  
      "prettier --write"  
    ]  
  }  
}
```