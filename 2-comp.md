# 添加 Vue 组件

本节来添加两个 Vue 组件进来。

打开项目，看到文件虽然多，但是需要我们自己修改的内容都在 src 下， src 是 source 的缩写，意思是源码。

到 src 下，看到 main.js ，它是整个程序的入口。打开 main.js ，里面看到导入了 App 组件，并且挂载到了 id 为 app 的 html 节点上。

类似于 App 这样的 vue 组件都是以 .vue 为后缀的，里面内容分三类：

- 模板， template 标签内
- JS 代码， script 标签内
- CSS ，写到 style 标签内

可以看到 App 中内容不少，关键是导入了另外一个组件 HelloWorld 。

App.js

```js
<template>
  <div>
    HelloWorld
  </div>
</template>
```

我先来写一个 Hello World ，把 script 和 style 的内容全部删除，。然后在 App.vue 的 templete 里面写一个 div 标签，里面写 hello world 字符串。

把 src 下的 components 和 assets 文件夹也删除

```
rm -rf components assets
```

### 导入组件

下面来把 HelloWorld 字符串，独立抽出成一个组件来使用。



components/HelloWorld.vue


```js
<template>
  <h1>Hello</h1>
</template>

<script>
  export default {
    name: 'HelloWorld' 
  }
</script>
```

要显示的内容 Hello 放到 template 标签下。现在还缺少组件名，所以到 script 标签下，export default 导出一个对象，里面 name 属性就用来指定组件名，这里给一个字符串， HelloWorld ，这个就是当前组件名了。

```js
<template>
  <div>
    <HelloWorld />
  </div>
</template>

<script>
  import HelloWorld from './components/HelloWorld'
  export default {
    components: {
      HelloWorld
    }
  }
</script>
```

到 App.js 中，使用组件就是用标签包裹组件名即可。但是 script 标签内要进行导入。导入 HelloWorld ，export default 后面跟的对象中，这次用 components 属性，来声明一下当前组件都会使用哪些子组件。components 的值是一个对象，现在先添加一项  HelloWorld 。

这样，定义，导入，使用的代码都有了。

到浏览器中，看到 HelloWorld 组件正确的显示出来了。

### 写两个组件

把 HelloWorld.vue 改名为 Post.vue ，用来显示一篇文章。


App.vue

```js
<template>
  <div class="home">
    <Post />
  </div>
</template>

<script>
import Post from './components/Post'

export default {
  name: 'app',
  components: {
    Post
  }
}
```

到 App.vue 中，把各个 HelloWorld 的地方，都改成 Post 。

Post.vue

```js
@@ -0,0 +1,19 @@
<template>
  <div>
    <PostBody />
    <CommentBox />
  </div>
</template>

<script>
  import PostBody from './PostBody'
  import CommentBox from './CommentBox'
  
  export default {
    name: 'Post',
    components: {
      PostBody,
      CommentBox
    }
  }
</script>
```

PostBody.vue

```js
<template>
  <h1>PostBody</h1>
</template>

<script>
  export default {
    name: 'PostBody'
  }
</script>
```

CommentBox.vue

```js
<template>
  <h1>CommentBox</h1>
</template>

<script>
  export default {
    name: 'CommentBox'
  }
</script>
```

### 调整 CSS


Post.vue

```html
<style scoped>
  .post {
    background-color: #00bcd4;
  }
</style>
```

每一个 vue 组件中的 `<style>` 都可以加上 `scoped` 修饰符，这样，保证了本文件的 css 不会影响其他文件。这个非常符合我自己的使用习惯，也很可惜 create-react-app 中默认就没有这个功能。


App.vue

```
<style>
  body {
    margin: 0;
  }
  
</style>
```


那么全局的 css 写到哪里呢？参考 [官方的 vue-hackernews](https://github.com/vuejs/vue-hackernews-2.0/blob/master/src/App.vue)，写到 App.vue 文件中。
