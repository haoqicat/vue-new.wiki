# 使用 vue-router 

参考：https://router.vuejs.org/zh-cn/

### 安装

```
npm i vue-router
```

src/router.js

```js
import Vue from 'vue'
import Router from 'vue-router'
import Home from '@/components/Home'
import Post from '@/components/Post'

Vue.use(Router)

export default new Router({
  routes: [
    {
      path: '/',
      component: Home
    },
    {
      path: '/post',
      component: Post
    }
  ]
})
```

主体内容都写到 src/router.js 中，导入 Vue 导入 router 导入两个页面组件 Home 和 Post ，这里的 at 符，代表 src 文件夹。

Vue.use 加载 Router 中间件。

下面 export 路由配置。每一条路由还是两部分组成，一部分是用户输入的路由是什么，用 path 指定，另一部分就是用户如果输入了这个路由，程序该去执行那个组件，这个由 component 属性指定。

components/Home.vue

```html
<template>
  <h1>Home</h1>
</template>

<script>
export default {
  name: 'Home'
}
</script>
```

Post 组件本来就有了，所以来添加一个 Home 组件。


src/main.js

```js
import router from './router'
/* eslint-disable no-new */
new Vue({
  el: '#app',
  router
```

main.js 中导入配置，并且初始化 Vue 实例的时候来加载它。

App.vue

```html
<template>
  <div>
    <router-view></router-view>
  </div>
</template>
```

还有一个重大的问题没有解决，就是一旦组件要显示，到底要显示到什么位置，于是要到 App.vue 中，添加 router-view ，根据官方的写法，这里不使用自闭和标签。

浏览器中，访问 / 可以看到 Home 组件，访问 /post 可以看到 Post 组件。

### 去掉路由中的 hash

```
mode: 'history',
```

### 使用链接

```
<router-link to="/post/888">Post</router-link>
```

### 读取链接参数

会涉及到前面讲的动态属性。

commit: router

### 视频

http://digicity-1253322599.costj.myqcloud.com/router.mp4
