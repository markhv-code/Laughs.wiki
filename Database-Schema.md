Schema for PostgreSQL using SQLAlchemy ORM

![Schema Image](./l-db-schema.png)

## `Users`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`username` | string | not null, unique
`email` | string | not null, unique
`hashedPassword` | binary string | not null
`imgURL` | string | not null
`member_since` | date | not null

* SQLAlchemy `One to Many` assocation with `Jokes` 
* SQLAlchemy `One to Many` assocation with `Threads` 
* SQLAlchemy `One to Many` assocation with `Messages` 
* SQLAlchemy `One to Many` assocation with `Likes` 
* SQLAlchemy `Many to Many` assocation with `Followers` 


## `Jokes`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`userId` | integer | not null, foreign key
`joke` | string | not null
`imgURL` | string | not null
`jokeType` | string | not null
`threadId` | integer | not null, foreign key
`timestamp` | datetime | not null

* SQLAlchemy `Many to One` association with `User` 
* SQLAlchemy `One to Many` association with `Threads` 
* SQLAlchemy `One to Many` association with `Likes` 

## `Messages`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`senderId` | integer | not null, foreign key
`recieverId` | integer | not null, foreign key
`message` | string | not null
`timestamp` | datetime | not null


* SQLAlchemy `Many to One` association with `Users` with each message connected to exactly two users, one sender and one reciever.  

## `Followers`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`userId` | integer | not null, foreign key
`followerid` | integer | not null, foreign key


* SQLAlchemy `Many to Many` association with `Users`

## `Likes`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`userId` | integer | not null, foreign key
`jokeid` | integer | not null, foreign key


* SQLAlchemy `Many to One` association with `Users`
* SQLAlchemy `Many to One` association with `Jokes`

## `Threads`

Column Name | Data Type | Details
----------- | --------- | -------
`id` | integer | not null, primary key
`userId` | integer | not null, foreign key
`comment` | string | not null


* SQLAlchemy `One to Many` association with `Users`
* SQLAlchemy `One to One` association with `Jokes`


