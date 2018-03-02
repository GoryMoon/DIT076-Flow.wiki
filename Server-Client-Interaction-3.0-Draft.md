``` SERVER CLIENT PROTOCOL
Current HTTP Port configuration: 8080
INPUT PROTOCOL: JSON
(null parameter means IGNORE)

OUTPUT PROTOCOL: JSON
:::::::::::::::::
For posts in global space, user group GLOBAL with id 0. (or null as id and server should interpret as 0)
If parameter is not implemented then any value other then null will result in 401 Not Implemented
```
``` as
##################################################
##########  GET ALL POST(S)       (DEV) ##########
##################################################
GET localhost:8080/api/post/
input: -
output: json [{
		"ownerid":"123",	// id of user who posted
		"groupid":"123",	// id of group the post was posted in
		"id":"123",		// id of post
		"nick":"abc",		// nick of owner
		"title":"abc",		// title of post
		"text":"abc",		// text of post
		"time":timestamp	// timestamp of when it was posted
	}, ...] och status: 200 OK
##################################################

##################################################
##########  GET POST(S)  (RELEASE) V1.0 ##########
##################################################
GET localhost:8080/api/post/get/
input:	json '{
		"userid":"123",		// userid must be valid user			- 401 Not Implemented
		"ownerid":"123",	// ownerid of post must match completely	- 401 Not Implemented
		"groupid":"123",	// post must be in this group			- 401 Not Implemented
		"nick":"xnick",		// nick of poster must contain this string	- 401 Not Implemented
		"id":"123",		// id of post must match completely		- 401 Not Implemented
		"title":"abc",		// title of post must contain this string	- 401 Not Implemented
		"text":"abc",		// text of post must contain this string	- 401 Not Implemented
		"before":timestamp},	// get posts at or before			- 401 Not Implemented
		"after":timestamp},	// get posts at or after			- 401 Not Implemented
		"count":"10"		// Max amount to get				- 401 Not Implemented
	}'
output:	json [{
		"ownerid":"123",	// id of user who posted
		"groupid":"123",	// id of group the post was posted in
		"id":"123",		// id of post
		"nick":"abc",		// Nick of owner
		"title":"abc",		// title of post
		"text":"abc",		// text of post
		"time":timestamp 	// timestamp
	}, ...]
	status: 200 OK
##################################################

##################################################
##########  PUT POST     (RELEASE) V1.0 ##########
##################################################
GET localhost:8080/api/post/put/
input:	json '{
		"userid":"123",		// userid must be valid user and have authority	- 401 Not Implemented
		"id":"123",		// id of post to modify				- 401 Not Implemented
		"title":"abc",		// title of post will be this string		- 401 Not Implemented
		"text":"abc",		// text of post will be this string		- 401 Not Implemented
		"status":"hidden"	// status the post will have			- 401 Not Implemented
	}'
output:	json '{
		"ownerid":"123",	// id of user who posted
		"groupid":"123",	// id of group the post was posted in
		"id":"123",		// id of post
		"nick":"abc",		// Nick of owner
		"title":"abc",		// title of post
		"text":"abc",		// text of post
		"time":timestamp 	// timestamp
	}'
	status: 200 OK
##################################################

##################################################
##########  POST POST    (RELEASE) V1.0 ##########
##################################################
GET localhost:8080/api/post/post/
input:	json '{
		"userid":"123",		// userid must be valid user			- 401 Not Implemented
		"groupid":"123",	// id of group the post will be posted in	- 401 Not Implemented
		"title":"abc",		// title of post				- 401 Not Implemented
		"text":"abc",		// text of post					- 401 Not Implemented
		"status":"visible"	// status the post will have			- 401 Not Implemented
	}'
output:	json '{
		"ownerid":"123",	// id of user who posted
		"groupid":"123",	// id of group the post was posted in
		"id":"123",		// id of post
		"nick":"abc",		// Nick of owner
		"title":"abc",		// title of post
		"text":"abc",		// text of post
		"time":timestamp	// timestamp of when it was posted
	}'
	status: 200 OK
##################################################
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

// Create post
POST .../post/create
input: URL Encoding ?title=x title&text=x text&usergroupId=(num)&posterId=(num)
output: 201 Created
	eller status: 403 Forbidden

// Retrieve comments (Testversion som helt enkelt hämtar samtliga kommentarer)
GET .../api/comment
input: -
output: json [{"id":id,"text":text,"status":status,"time":time}, ...] och status: 200 OK 
// id - comment id
// text - Text body of comment
// status - status of comment, int
// time - creation timestamp of comment, java.util.Date

// Retrieve comments for post id
POST .../api/comment
input: URL Encoding ?postId=(num)
output: json [{"id":id,"nick":nick,"text":text,"status":status,"time":time}, ...] och status: 200 OK
	eller status: 400 Bad request


// Create comment
POST .../api/comment/create
input: URL Encoding ?text=x text&postId=(num)&posterId=(mum)
output: 201 Created
	eller status: 403 Forbidden

// Retrieve groups (Testversion som helt enkelt hämtar samtliga grupper)
GET .../api/group/
input: -
output: json [{"id":id,"name":name,"time":time}
// id - id of group
// name - name of group
// time - creation timestamp of group, java.util.Date


// Create group
POST .../api/group
input: URL Encoding ?name=x name&ownerId=(num)
// name : name of the group
// ownerid - user id of the creator and owner of the group
output: 201 Created
	eller status: 403 Forbidden
```