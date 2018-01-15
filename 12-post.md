# 添加文章数据

本节来实现发布评论到服务器的功能。

```js
const actions = {
  addComment({ commit }, { comment }) {
    const { body } = comment
    axios.post('http://localhost:3008/comments', { body })
      .then(
        res => {
          commit('addComment', comment)
        }
      )
  }
}
```
