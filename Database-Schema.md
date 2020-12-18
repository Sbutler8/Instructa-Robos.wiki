# Users
|column name| data type | details|
-------|----------|--------
|`id` | integer serial | not null, primary key|
|`username`| string | not null, unique|
|`email`| string| not null, unique|
|`hashedPassword` | bytea| not null|
|`createdAt`| datetime| not null |
|`updatedAt`| datetime| not null|

*  `Users` hasMany `Projects`

# Projects
|column name| data type | details|
-------|----------|--------
|`id` | integer serial | not null, primary key|
|`name`| string | not null, unique|
|`description` | textarea| not null|
|`code` | textarea| not null|
|`createdAt`| datetime| not null |
|`updatedAt`| datetime| not null|
|`userId`| integer | not null, foreign key|
|`categoryId`| integer| not null, foreign key|

*  `userId` references `Users`
*  `categoryId` references `Categories`

# Categories
|column name| data type | details|
-------|----------|--------
|`id` | integer | not null, primary key|
|`name`| string| not null|
|`projectId`| integer| not null, foreign key|

*  `projectId` references `Projects`
*  `Categories` hasMany `Projects`