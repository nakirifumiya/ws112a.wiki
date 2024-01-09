*app.js
```js
import { Application, send } from "https://deno.land/x/oak/mod.ts";
import { WebSocketServer } from "https://deno.land/x/websocket/mod.ts";

const app = new Application()

const posts = [{id: 0, title: 'aaa', body: 'aaaaa'}, {id: 1, title: 'bbb', body: 'bbbbb'}]

const wss = new WebSocketServer(8080);

wss.on("connection", function (ws) {
	ws.on("message", function (message) {
    var id, post, msg = JSON.parse(message)
		console.log('msg=', msg);
    switch (msg.type) {
      case 'list':
        ws.send(JSON.stringify({type: 'list', posts}))
        break
      case 'show':
        id = msg.post.id
        post = posts[id]
        ws.send(JSON.stringify({type: 'show', post}))
        break
      case 'create':
        post = msg.post
        id = posts.push(post) - 1
        post.created_at = new Date()
        post.id = id
        ws.send(JSON.stringify({type: 'create', post}))
        break
    }
	});
});

app.use(async (ctx, next) => {
  await next()
  console.log('path=', ctx.request.url.pathname)
  await send(ctx, ctx.request.url.pathname, {
    root: `${Deno.cwd()}/public/`,
    index: "index.html",
  })
})

console.log('Server run at http://127.0.0.1:8002')
await app.listen({ port: 8002 })
```
*index.html
```html
<html>
  <head>
    <title></title>
    <style>
      body {
        padding: 80px;
        font: 16px Helvetica, Arial;
      }
  
      h1 {
        font-size: 2em;
      }
  
      h2 {
        font-size: 1.2em;
      }
  
      #posts {
        margin: 0;
        padding: 0;
      }
  
      #posts li {
        margin: 40px 0;
        padding: 0;
        padding-bottom: 20px;
        border-bottom: 1px solid #eee;
        list-style: none;
      }
  
      #posts li:last-child {
        border-bottom: none;
      }
  
      textarea {
        width: 500px;
        height: 300px;
      }
  
      input[type=text],
      textarea {
        border: 1px solid #eee;
        border-top-color: #ddd;
        border-left-color: #ddd;
        border-radius: 2px;
        padding: 15px;
        font-size: .8em;
      }
  
      input[type=text] {
        width: 500px;
      }
    </style>
  </head>
  <body>
    <section id="content">
    </section>
    <script src="main.js"></script>
  </body>
</html>
```
*main.js
```js
var R = {}

var socket = new WebSocket("ws://"+window.location.hostname+":8080")

socket.onopen = function (event) {
  console.log('socket:onopen()...')
}

function send(o) {
  if (socket.readyState==1) {
    socket.send(JSON.stringify(o))
  } else {
    setTimeout(function() {
      send(o)
    }, 1000)
  }
}

window.onhashchange = async function () {
  var tokens = window.location.hash.split('/')
  console.log('tokens=', tokens)
  switch (tokens[0]) {
    case '#show':
      send({type:'show', post:{id: parseInt(tokens[1])}})
      break
    case '#new':
      R.new()
      break
    default:
      send({type:'list'})
      break
  }
}

socket.onmessage = function(event){
  var msg = JSON.parse(event.data);
  console.log('onmessage: msg=', msg);
  switch (msg.type) {
    case 'show': 
      R.show(msg.post)
      break
    case 'list':
      R.list(msg.posts)
      break
  }
}

window.onload = function () {
  console.log('onload')
  window.location.href = "#list"
  window.onhashchange()
}

R.layout = function (title, content) {
  document.querySelector('title').innerText = title
  document.querySelector('#content').innerHTML = content
}

R.list = function (posts) {
  let list = []
  for (let post of posts) {
    list.push(`
    <li>
      <h2>${post.title}</h2>
      <p><a id="show${post.id}" href="#show/${post.id}">check contacts</a></p>
    </li>
    `)
  }
  let content = `
  <h1>contacts</h1>
  <p>You have<strong>${posts.length}</strong> contacts!</p>
  <p><a id="createPost" href="#new">create new contact</a></p>
  <ul id="posts">
    ${list.join('\n')}
  </ul>
  `
  return R.layout('Posts', content)
}

R.new = function () {
  return R.layout('New Post', `
  <h1>new contacts</h1>
  <p>create a new contact</p>
  <form>
    <p><input id="title" type="text" placeholder="max" name="name"></p>
    <p><textarea id="body" placeholder="number" name="body"></textarea></p>
    <p><input id="savePost" type="button" onclick="R.savePost()" value="create"></p>
  </form>
  `)
}

R.show = function (post) {
  return R.layout(post.title, `
    <h1>${post.title}</h1>
    <p>${post.body}</p>
  `)
}

R.savePost = function () {
  let title = document.querySelector('#title').value
  let body = document.querySelector('#body').value
  send({type:'create', post:{title: title, body: body}})
  window.location.hash = '#list'
}
```
*參考自網路文章，閱讀完作者編寫的code之後臨摹學習