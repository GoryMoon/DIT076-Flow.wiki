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
	poster INT NOT NULL REFERENCES user(id),
	userGroup INT NOT NULL REFERENCES userGroup(id)
);

CREATE TABLE comment (
	id INT PRIMARY KEY AUTO_INCREMENT,
	text VARCHAR(255) NOT NULL,
	post INT NOT NULL REFERENCES post(id),
	commenter INT NOT NULL REFERENCES user(id),
	status INT NOT NULL, -- Currently: 0 - normal, 1 - censored (Show as "Removed")
	time DATETIME NOT NULL
);

CREATE TABLE groupMembership (
	userId INT REFERENCES user(id),
	groupId INT REFERENCES userGroup(id),
	status INT NOT NULL, -- Currently: 0 - owner, 1 - active member, 2 - invited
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