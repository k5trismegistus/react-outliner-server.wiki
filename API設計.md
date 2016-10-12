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
  "rootNode": <UUID0>,
  "nodes": [
    { "id : <UUID0>, "content": "content", "childrenIds": [<UUID1>, <UUID3>], "collapsed": true }
    { "id": <UUID1>, "content": "content", "childrenIds": [<UUID2>], "collapsed": true },
    { "id": <UUID2>, "content": "content", "childrenIds": [], "collapsed": true },
    { "id": <UUID3>, "content": "content", "childrenIds": [], "collapsed": true },
  ]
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
  "nodes": [
    { "id": <UUID1>, "content": "content", "childrenIds": [...], "collapsed": true },
    { "id": <UUID2>, "content": "content", "childrenIds": [...], "collapsed": true },
    { "id": <UUID3>, "content": "content", "childrenIds": [...], "collapsed": true },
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
