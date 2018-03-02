``` SERVER CLIENT PROTOCOL
Current HTTP Port configuration: 8080
INPUT PROTOCOL: JSON
(null parameter means IGNORE)

OUTPUT PROTOCOL: JSON
:::::::::::::::::
For posts in global space, user group GLOBAL with id 0. (or null as id and server should interpret as 0)
If parameter is not implemented then any value other then null will result in 401 Not Implemented
```

<br>[PROTOCOL ACCOUNT](https://github.com/GoryMoon/DIT076-Flow/wiki/Protocol---Account)
<br>[PROTOCOL POST](https://github.com/GoryMoon/DIT076-Flow/wiki/Protocol---Post)

```

``` ACCOUNT PROTOCOL
// Register
POST localhost:8080/api/user/register
input: json '{"email": "x@x.x", "nick": "xnick", "password":"xpass"}'
output: json [{"id":"123", "nick":"xnick"}] och status: 200 OK
	eller status: 400 Bad request
	eller status: 409 Forbidden 
	eller status: 501 Not Implemented

// Login
GET .../api/user/login
input: json '{"email": "x@x.x", "password":"xspass"}'
output: json [{"id":"123", "nick":"xnick"}] och status: 200 OK
	eller status: 400 Bad request
	eller status: 409 Forbidden 
	eller status: 501 Not Implemented
```

``` POST PROTOCOL
// GET ALL POSTS / TEMPORARY
GET .../api/post/
input: -
output: json [{
"userid":"123",	// id of user who posted
"id":id,	// id of post
"title":title,	// title of post
"text":text,	// text of post
"time":time}, 	// 
...] och status: 200 OK

// id - id of post,
// title - title of this post
// text - Text body of post
// time - creation timestamp of post, java.util.Date

// GET SOME POSTS
GET .../api/post/get
input: json '{"requesterid", "userid":"123", "id":id,"title":title,"text":text,"time":time}'
output: json [{"userid":"123", "id":id,"title":title,"text":text,"time":time}, ...] och status: 200 OK
// requesterid - id of user calling get
// userid - id of user who posted
// id - id of post,
// title - title of this post
// text - Text body of post
// time - creation timestamp of post, java.util.Date

// Create group
POST .../group/create
input: URL Encoding ?name=example group name&ownerId=(num)
output: 201 Created
	eller status: 403 Forbidden
