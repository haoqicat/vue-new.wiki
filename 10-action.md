# 使用 Vuex 的 action

参考：https://vuex.vuejs.org/zh-cn/actions.html



modules/comment.js 写成下面这样

```js
const actions = {
  addComment ({ commit }, { comment }) {
    commit('addComment', comment)
  }
}

export default {
  state,
  mutations,
  actions
}
```

CommentBox.vue

```js
        this.$store.dispatch({ type: 'addComment', comment })
```

触发 action 就不用 commit 了，而是用 dispatch 。
