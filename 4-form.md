# 提交评论

来完成表单提交评论的功能。

 ### 事件处理

可以参考官方事件处理的文档：https://cn.vuejs.org/v2/guide/events.html

CommentBox.vue

```js
    methods: {
      submitComment () {
        console.log('submitComment')
      }
    }
```

到 script 下，跟 data 和 computed 平级，添加 methods 也就是“方法”这一项。值是一个对象，里面就可以定义函数了。submitComment 中，暂时只打印一个字符串。


```js
    <button @click="submitComment">提交</button>
```

模板中，添加一个按钮 button ，添加事件可以用 v-on: ，或者用 at 符，后面跟上事件名，这里是 click 。等号后面的双引号中，添加方法名。

浏览器中，点按钮，发现 submitComment 确实可以执行。


### 获取表单中填写的内容

 主要参考表单文档 https://cn.vuejs.org/v2/guide/forms.html 采用 v-model 的形式来获取。
