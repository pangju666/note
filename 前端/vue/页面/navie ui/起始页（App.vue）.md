```vue
<template>  
  <n-config-provider
    :date-locale="dateZhCN"
    :locale="zhCN"
    :theme-overrides="{ common: { fontWeightStrong: '600' } }"
    class="full-size"
  >
    <n-message-provider>
      <n-notification-provider>
        <n-dialog-provider>
          <router-view v-slot="{ Component }">
            <keep-alive>
              <component :is="Component" />
            </keep-alive>
          </router-view>
        </n-dialog-provider>
      </n-notification-provider>
    </n-message-provider>
  </n-config-provider>
</template>  
  
<script setup> 
import { dateZhCN, zhCN } from "naive-ui";
</script>  
  
<style>  
* {  
  padding: 0;  
  margin: 0;  
  box-sizing: border-box;  
}  
  
html,  
body,  
#app {  
  width: 100%;  
  height: 100%;  
}  
</style>
```