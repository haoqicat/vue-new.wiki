本节来用 [json-server](https://github.com/typicode/json-server) 来搭建测试 API 。

### 用 json-server 搭建 API

```
npm i -g json-server
```

全局安装 json-server 。



atom db.json
json-server --watch db.json -p 3008


/api/db.json

```json
{
  "comments": [
    {
      "id": "1",
      "body": "评论1"
    },
    {
      "id": "2",
      "body": "评论2"
    }
  ]
}
```

Json 的一大特点就是属性名都用双引号包裹，属性值基本上也都用双引号，不要用单引号。

### 启动 api 服务器


```
cd api/
json-server --watch db.json -p 3008
```

进入 db.json 所在的文件夹，启动 json-server ，--watch 之后跟 db.json 文件名，然后 -p 之后跟端口号，这里使用3008做端口号。

浏览器中，访问 localhost:3008/comments 能够显示评论数组，访问 localhost:3008/comments/1 能够显示 id 为 1 的评论对象。这样表示 api server 就搭建好了。


### 加载 api 数据

来用 api 提供的 comments 数组填充 vuex store 。

```
npm i axios
```

App.vue

```js
  created: function () {
    this.$store.dispatch({ type: 'loadComments' })
  }
```


modules/comments.js

```js
@@ -1,26 +1,31 @@
import axios from 'axios'

const state = {
  all: []
}

const mutations = {
  loadComments(state, comments) {
    state.all = comments
  }
}

const actions = {
  loadComments({ commit }) {
    const uri = 'http://localhost:3008/comments'
    axios.get(uri)
      .then(
        res => {
          let comments = res.data
          commit('loadComments', comments)
        }
      )
  }
}
```
