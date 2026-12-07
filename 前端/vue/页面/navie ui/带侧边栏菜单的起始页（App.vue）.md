```vue
<template>  
  <n-config-provider      :date-locale="dateZhCN"  
      :locale="zhCN"  
      :theme-overrides="{ common: { fontWeightStrong: '600' } }"  
      class="full-size"  
  >  
    <n-message-provider>      <n-layout class="full-size" has-sider>  
        <n-layout-sider bordered width="150px">  
          <n-menu              v-model:value="activeMenuKey"  
              :options="menuOptions"  
              class="menu h-100 w-100"  
              default-expand-all  
          />  
        </n-layout-sider>        <n-layout-content content-style="padding: 10px;">  
          <router-view v-slot="{ Component }">  
            <keep-alive>              <component :is="Component"/>  
            </keep-alive>          </router-view>        </n-layout-content>      </n-layout>    </n-message-provider>  </n-config-provider></template>  
  
<script setup>  
import {dateZhCN, zhCN} from "naive-ui";  
import {h, onMounted, ref} from "vue";  
import "@/assets/styles/pangju.less";  
import {RouterLink} from "vue-router";  
  
const activeMenuKey = ref('video-animation')  
  
const menuOptions = [  
  {  
    label: '视频',  
    key: 'video',  
    children: [  
      {  
        label: () =>  
            h(  
                RouterLink,  
                {  
                  to: {  
                    path: '/video/index'  
                  }  
                },  
                {default: () => '视频'}  
            ),  
        key: 'video-video',  
      },  
    ],  
  },
];  
</script>  
  
<style lang="less">  
.menu {  
  --n-item-text-color-active-horizontal: #000 !important;  
}  
</style>
```