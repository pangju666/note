```json
{
  "name": "@pangju666/file-viewer",
  "private": false,
  "version": "1.0.0",
  "scripts": {
    "dev": "vite --host --force",
    "build": "vite build",
    "preview": "vite preview --outDir dist",
    "eslint": "eslint . --fix",  
    "prettier": "prettier --write ./**/*.{html,vue,js,ts,json,md}",  
    "stylelint": "stylelint ./**/*.{css,less,vue,html} --fix",
  },
  "type": "module",
  "license": "Apache-2.0",
  "bugs": {
    "url": "https://github.com/pangju666/file-viewer/issues"
  },
  "homepage": "https://github.com/pangju666/file-viewer",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/pangju666/file-viewer.git"
  },
  "dependencies": {
    "@vicons/ionicons5": "^0.13.0",
    "naive-ui": "^2.44.1",
    "vue": "^3.5.29",
    "vue-router": "^5.0.3"
  },
  "devDependencies": {
    "@eslint/js": "^10.0.1",
    "@stylistic/eslint-plugin": "^6.0.0",
    "@vitejs/plugin-vue": "^6.0.4",
    "eslint": "^10.0.2",
    "eslint-config-prettier": "^10.1.8",
    "eslint-plugin-vue": "^10.8.0",
    "globals": "^17.4.0",
    "less": "^4.5.1",
    "prettier": "^3.8.1",
    "stylelint": "^17.0.0",
    "stylelint-config-recommended-less": "^4.0.1",
    "stylelint-config-standard": "^40.0.0",
    "stylelint-config-standard-vue": "^1.0.0",
    "stylelint-order": "^7.0.1",
    "unplugin-auto-import": "^21.0.0",
    "unplugin-vue-components": "^31.0.0",
    "vite": "^8.0.5",
    "vite-plugin-compression2": "^2.5.4",
    "vue-eslint-parser": "^10.4.0"
  },
  "lint-staged": {  
    "*.{js,ts,vue}": [  
      "eslint --fix --max-warnings=0"  
    ],  
    "*.{css,less,vue,html}": [  
      "stylelint --fix"  
    ],  
    "*.{js,ts,vue,json,md,html,css,less}": [  
      "prettier --write"  
    ]  
  }
}
```