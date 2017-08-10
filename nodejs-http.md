# node.jsでhttpサーバー

httpリクエストがあった場合、空文字（真っ白のページ）を返す
```js
var app = require('http').createServer(handler);
app.listen(3000);

/**
 * httpリクエストがあった場合
 * @param req
 * @param res
 */
function handler (req, res) {
  // 空文字表示
  res.writeHead(200, {'Content-Type': 'text/plain'});
  res.end('');
}
```

## node.jsで実行

```
$ node app.js
```

## ブラウザで確認

http://localhost:3000/

