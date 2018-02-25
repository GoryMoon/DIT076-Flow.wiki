Suggestion: reformat "DELETE localhost:8080/posts/hide" to "PUT localhost:8080/posts/"

```Server Client protocol
// RegisterAccount
POST localhost:8080/register
input {email:'eXAMPLE', password:'1234', usernick:''}
output { id:'id' } <= Vill vi ha tillbaka id verkligen och inte bara om registrering
			har lyckats eller misslyckats?

// LoginAccount
POST localhost:8080/login
input {email:'eXAMPLE@', password:'1234'}
output { id:'id' }

// RetrievePosts
GET localhost:8080/posts/
input {usedid:'', group:null, from:null, count:null}
// usedid - id of user
// group - id of group to only select from (if null, get from any)
// from - get posts from before or at this timestamp (if null, get from now)
// count - get max this amount of posts (if null, get all)
output [{groupid:'', groupname:'', userid:'', usernick:'', posttitle:'', posttime:'', postid:'', posttext:''}, ...]
// groupid - id of owner group,
// groupname - name of the owner group,
// userid - user id of user who posted this
// usernick - nick of user who posted this
// posttitle - title of this post
// posttime - timestamp of when this was posted
// posttext - Text body of post

// SendPost
POST localhost:8080/posts/
input {userid:'', groupid:null, posttitle:'', posttext: ''}
output {}

// HidePost
DELETE localhost:8080/posts/hide
input {usedid:'', postid: ''}
output {}

// RetrieveComments
GET localhost:8080/comments/
input {userid:'', postid:'', from:null, count:null}
// userid - id of user
// postid - id of post to get comments from
// from - get comments from before or at this timestamp (if null, get from now)
// count - get max this amount of comments (if null, get all)
output [{{postid, userid:'', usernick:'', commenttime:'', commentid:'', comment:''}}, ...]
// postid - post id of owning post
// userid - user id of commenter
// usernick - user nick of commenter
// commenttime - timestamp of when comment was created.
// commentid - id of comment
// comment - body of comment

// SendComments
POST localhost:8080/comments/
input {userid:'', postid:'', commenttext:''}
output {}

// HideComment
DELETE localhost:8080/comments/remove
input {userid:'', commentid: ''}
output {}

// RetrieveGroups
GET localhost:8080/groups/
input {userid:'', search:'', from:null, count:null}
// userid - find groups of which user is member of (if null, ignore group members)
// search - find groups which names match or contain string 'search' (if null, ignore)
output [{id:'', name:'', grouptime:''}, ...]
// id - id of group
// name - name of group
// grouptime - time group was created

// SendGroup
POST localhost:8080/groups/
input {userid:'', groupname:''}
// userid - id of user
// groupname : name of group
output {groupid:''}

// HideGroup
DELETE localhost:8080/groups/
input {}
// 
```




```sql
CREATE TABLE user (
	id INT PRIMARY KEY AUTO_INCREMENT,
	email VARCHAR(255) NOT NULL UNIQUE,
	nick VARCHAR(255) NOT NULL UNIQUE,
	password VARCHAR(255) NOT NULL,
	time DATETIME
);

CREATE TABLE userGroup (
	id INT PRIMARY KEY AUTO_INCREMENT,
	name varchar(255) NOT NULL UNIQUE,
	owner INT REFERENCES user(id),
        time DATETIME
);

CREATE TABLE post (
	id INT PRIMARY KEY AUTO_INCREMENT,	
	title VARCHAR(255) NOT NULL,
	text VARCHAR(255) NOT NULL,
	poster VARCHAR(255) NOT NULL REFERENCES user(id),
	userGroup INT NOT NULL REFERENCES userGroup(id)
);

CREATE TABLE comment (
	id INT PRIMARY KEY AUTO_INCREMENT,
	text VARCHAR(255) NOT NULL,
	post INT NOT NULL REFERENCES post(id),
	status INT NOT NULL, -- Currently: 0 - normal, 1 - censored (Show as "Removed")
	time DATETIME NOT NULL
);

CREATE TABLE groupMembership (
	userId INT REFERENCES user(id),
	groupId INT REFERENCES userGroup(id),
	status INT NOT NULL, -- Currently: 0 - invited, 1 - member
	PRIMARY KEY(userId, groupId)
);

CREATE TABLE hiddenPost (
	userId INT REFERENCES user(id),
	postId INT REFERENCES post(id),
	PRIMARY KEY(userId, postId)
);


////
CREATE TABLE users_in_group (
        user users,
        ...
)

```