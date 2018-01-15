本节来用 vuex 的 action 读取 api 。

### 用 json-server 搭建 API

```
npm i -g json-server
atom db.json
json-server --watch db.json -p 3008
```

db.json 内容

```
{
  "comments": [
    { "id": "1",
      "text": "fooo"
    },
    { "id": "2",
      "text": "barr"
    }
  ]
}
```
