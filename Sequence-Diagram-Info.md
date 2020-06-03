"Browser" as browser
"React Controller" as react
"Server/App.js" as server
"Home Router (routes/home.js)" as home_router
"Posts Router (routes/posts.js)" as posts_router
"Home Controller (index)" as home_controller
"Posts Controller (index)" as posts_controller
"View (views/home/index.hbs)" as view_home
"View (views/posts/index.hbs)" as view_posts
"Model (post.js)" as post_model

browser->server: "Get request ('/')"
server->home_router: "Get request ('/')"
home_router->home_controller: "router.get('/', HomeController.Index())"
home_controller->view_home: "res.render()"
view_home-->browser: "index.hbs"

browser->react: "Onload event for posts"
react->server: "Ajax get request to load posts"
server->posts_router: "Get request ('/posts')"
posts_router->posts_controller: "router.get('/posts', PostsController.Index())"
posts_controller->post_model: "Post.find"
post_model-->posts_controller: "Post data being sent"
posts_controller-->react: "Send posts as JSON"
react-->browser: "Displays posts by appending HTML elements to page"