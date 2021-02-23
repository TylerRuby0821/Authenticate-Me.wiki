Schema for PostgresQL using Sequelize ORM


***

# Users
| column name   | data type | details
|---------------|-----------|----------|
|id	        | integer   |not null, primary key
|username       | string    |not null, indexed, unique
|email	        | string    |not null, indexed, unique
|hashedPassword | string    |not null
|blogName       | string    |not null, unique
|createdAt	| datetime  |not null
|updatedAt	| datetime  |not null

* Unique index on Username
* Unique index on Email
* Sequelize hasMany Posts association
* Sequelize hasMany Likes association
* Sequelize belongsToMany Posts through Likes as LikedPosts association
* Sequelize hasMany Follows association

# Posts
| column name   | data type | details
|---------------|-----------|----------|
|id	        | integer   |not null, primary key
|content        | string    |not null
|userId         | integer   |not null, indexed, foreign key
|blogId         | integer   |not null, indexed, foreign key
|createdAt	| datetime  |not null
|updatedAt	| datetime  |not null

* userId references Users table
* index on userId
* Sequelize belongsTo Users association
* Sequelize hasMany Likes association
* Sequelize belongsToMany Users through Likes as LikedUsers association
* Sequelize belongsTo Blogs association

# Likes
| column name   | data type | details
|---------------|-----------|----------|
|id	        | integer   |not null, primary key
|userId         | integer   |not null, indexed, foreign key
|postId         | integer   |not null, indexed, foreign key
|createdAt	| datetime  |not null
|updatedAt	| datetime  |not null

* userId references Users table
* postId references Posts table
* unique index on [postId, userId]
* Sequelize belongsTo Users association
* Sequelize belongsTo Posts association

# Follows
| column name   | data type | details
|---------------|-----------|----------|
|id	        | integer   |not null, primary key
|userId         | integer   |not null, indexed, foreign key
|followedUser   | integer   |not null, indexed, foreign key
|createdAt	| datetime  |not null
|updatedAt	| datetime  |not null

* userId references Users table
* followedUser references Users table
* Sequelize belongsTo Users association

# Blogs
| column name   | data type | details
|---------------|-----------|----------|
|id	        | integer   |not null, primary key
|name           | string    |not null
|userId         | integer   |not null, indexed, foreign key
|createdAt	| datetime  |not null
|updatedAt	| datetime  |not null

* userId references Users table
* Sequelize belongsTo User association
* Sequelize hasMany Posts association