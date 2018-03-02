```Server Client protocol
Current HTTP Port configuration: 8080

// Register user
POST .../api/user/register
input: json '{"email": "x@x.x", "nick": "xnick", "password":"xpass"}'
output: json [{"id":id}] och status: 200 OK
	eller status: 400 Bad request
	eller status: 409 Forbidden 

// Login user
POST .../api/user/login
input: json '{"email": "x@x.x", "password":"xspass"}'
output: json [{"id":id}] och status: 200 OK
	eller status: 400 Bad request
	eller status: 409 Forbidden 

// Retrieve posts (Testversion som helt enkelt hämtar samtliga anslag för närvarande)
GET .../api/post/
input: -
output: json [{"id":id,"title":title,"text":text,"time":time}, ...] och status: 200 OK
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