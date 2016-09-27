# APIガイド

ネームスペース
/api/v1

## GET /nodes
ノード一覧、リレーション一覧を取得

**リクエスト**  
認証情報

**レスポンス**
```
{
  "nodes": {
    "rootNode": <UUID0>,
    "nodes": [
      { "id": <UUID1>, "content": "content", "collapsed": true },
      { "id": <UUID2>, "content": "content", "collapsed": true },
      { "id": <UUID3>, "content": "content", "collapsed": true },
    ]
  },
  "relations": {
    "relations": [
      { "id": <UUID0>, "childrenIds": [<UUID1>, <UUID3>] },
      { "id": <UUID1>, "childrenIds": [<UUID2>] },
      { "id": <UUID2>, "childrenIds": [] },
      { "id": <UUID3>, "childrenIds": [] }
    ]
  }
}
```

## POST /nodes
ノードを追加

**リクエスト**
```
{
  "node": { "content": "content },
  "parentId": <UUID>,
  "position": 0 
}
```

**レスポンス**

`201 CREATED`

## PATCH /nodes
ノードを変更

**リクエスト**  
```
{
  "node": { "id": <UUID>, "content": "content", "collapsed": true },
  "relations": [
    { "id": <UUID>, "childrenIds": [...] },
    { "id": <UUID>, "childrenIds": [...] }
  ]
}
```

**レスポンス**  
`200 OK`

## DELETE /nodes/:id

**リクエスト**　　
特になし

**レスポンス**  
`200 OK`
