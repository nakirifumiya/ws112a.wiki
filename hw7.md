*app.js
```js
import { Application, Router, send } from "https://deno.land/x/oak/mod.ts";
import { DB } from "https://deno.land/x/sqlite/mod.ts";

const app = new Application()

const db = new DB("blog.db");
db.query("CREATE TABLE IF NOT EXISTS posts (id INTEGER PRIMARY KEY AUTOINCREMENT, username TEXT, title TEXT, body TEXT)");

const posts = [
  {id: 0, title: 'aaa', body: '0900000000'}, 
  {id: 1, title: 'bbb', body: '0911111111'}
]

const router = new Router()

router.get('/', (ctx)=>ctx.response.redirect('/public/index.html'))
  .get('/list', list)
  .get('/post/:id', show)
  .post('/post', create)
  .get('/public/(.*)', pub)

app.use(router.routes())
app.use(router.allowedMethods())

async function pub(ctx) {
  console.log('path=', ctx.request.url.pathname)
  await send(ctx, ctx.request.url.pathname, {
    root: `${Deno.cwd()}/`,
    index: "index.html",
  })
}

async function list (ctx) {
  ctx.response.type = 'application/json'
  ctx.response.body = posts
}

async function show (ctx) {
  const id = ctx.params.id
  const post = posts[id]
  if (!post) ctx.throw(404, 'invalid post id')
  ctx.response.type = 'application/json'
  ctx.response.body = post
}

async function create (ctx) {
  // var post = ctx.request.body
  const body = ctx.request.body(); // content type automatically detected
  console.log('body = ', body)
  if (body.type === "json") {
    let post = await body.value
    post.id = posts.length
    posts.push(post)
    ctx.response.body = 'success'
    console.log('create:save=>', post)
  }
}

console.log('Server run at http://127.0.0.1:8001')
await app.listen({ port: 8001 })
```
*index.html
```html
<html>
  <head>
    <title></title>
    <link rel="stylesheet" type="text/css" href="main.css"/>
  </head>
  <body>
    <section id="content">
    </section>
    <script src="main.js"></script>
  </body>
</html>
```

*main.css
```css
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
```

*main.js
```js
var R = {}

window.onhashchange = async function () {
  var r
  var tokens = window.location.hash.split('/')
  console.log('tokens=', tokens)
  switch (tokens[0]) {
    case '#show':
      r = await window.fetch('/post/' + tokens[1])
      let post = await r.json()
      R.show(post)
      break
    case '#new':
      R.new()
      break
    default:
      r = await window.fetch('/list')
      let posts = await r.json()
      R.list(posts)
      break
  }
}

window.onload = function () {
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
  <h1>contact</h1>
  <p>You have<strong>${posts.length}</strong>contacts!</p>
  <p><a id="createPost" href="#new">create new contact</a></p>
  <ul id="posts">
    ${list.join('\n')}
  </ul>
  `
  return R.layout('Posts', content)
}

R.new = function () {
  return R.layout('New Post', `
  <h1>new contact</h1>
  <p>create a new contact</p>
  <form>
    <p><input id="title" type="text" placeholder="max" name="name"></p>
    <p><textarea id="body" placeholder="=number" name="body"></textarea></p>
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

R.savePost = async function () {
  let title = document.querySelector('#title').value
  let body = document.querySelector('#body').value
  let r = await window.fetch('/post', {
    body: JSON.stringify({title: title, body: body}),
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    }
  })
  window.location.hash = '#list'
  return r
}
```
*參考自網路文章，閱讀完作者編寫的code之後臨摹學習