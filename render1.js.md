```js
export function layout(title, content) {
    return `
    <html>
    <head>
      <title>${title}</title>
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
    
        input[type=text],input[type=password],
        textarea {
          border: 1px solid #eee;
          border-top-color: #ddd;
          border-left-color: #ddd;
          border-radius: 2px;
          padding: 15px;
          font-size: .8em;
        }
    
        input[type=text],input[type=password] {
          width: 500px;
        }
      </style>
    </head>
    <body>
      <section id="content">
        ${content}
      </section>
    </body>
    </html>
    `
  }
  
  export function loginUi() {
    return layout('Login', `
    <h1>login</h1>
    <form action="/login" method="post">
      <p><input type="text" placeholder="user name" name="username"></p>
      <p><input type="password" placeholder="password" name="password"></p>
      <p><input type="submit" value="login"></p>
      <p>new user? <a href="/signup">create new acc</p>
    </form>
    `)
  }
  
  export function signupUi() {
    return layout('Signup', `
    <h1>sign up</h1>
    <form action="/signup" method="post">
      <p><input type="text" placeholder="user name" name="username"></p>
      <p><input type="password" placeholder="password" name="password"></p>
      <p><input type="text" placeholder="Email" name="email"></p>
      <p><input type="submit" value="sign up"></p>
    </form>
    `)
  }
  
  export function success() {
    return layout('Success', `
    <h1>success!</h1>
    You can <a href="/">check all the contacts</a> / <a href="/login">login again</a>!
    `)
  }
  
  export function fail() {
    return layout('Fail', `
    <h1>Fail!</h1>
    You may <a href="/">read all Post</a> or <a href="JavaScript:window.history.back()">go back</a> !
    `)
  }
  
  export function list(posts, user) {
    console.log('list: user=', user)
    let list = []
    for (let post of posts) {
      list.push(`
      <li>
        <h2>${ post.title } -- by ${post.username}</h2>
        <p><a href="/post/${post.id}">check contacts</a></p>
      </li>
      `)
    }
    let content = `
    <h1>diretcory</h1>
    <p>${(user==null)?'<a href="/login">login</a> to add contacts!':'Welcome '+user.username+', You may <a href="/post/new">Create a Post</a> or <a href="/logout">Logout</a> !'}</p>
    <p>You have <strong>${posts.length}</strong> contacts</p>
    <ul id="posts">
      ${list.join('\n')}
    </ul>
    `
    return layout('Posts', content)
  }
  
  export function newPost() {
    return layout('New Post', `
    <h1>new contacts</h1>
    <p>create new contact</p>
    <form action="/post" method="post">
      <p><input type="text" placeholder="name" name="title"></p>
      <p><textarea placeholder="number" name="body"></textarea></p>
      <p><input type="submit" value="add"></p>
    </form>
    `)
  }
  
  export function show(post) {
    return layout(post.title, `
      <h1>${post.title} -- by ${post.username}</h1>
      <p>${post.body}</p>
    `)
  }
  
```
*參考自網路文章，閱讀完作者編寫的code之後臨摹學習