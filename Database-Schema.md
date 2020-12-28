![](https://github.com/Sbutler8/solo_project/blob/master/dbSchema.png)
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
|`description` | text| not null|
|`code` | text| not null|
|`robotPicURL` | string(1000) | not null, unique|
|`createdAt`| datetime| not null |
|`updatedAt`| datetime| not null|
|`userId`| integer | not null, foreign key|

*  `userId` references `Users`
*  `Projects` hasMany `AddedFunctionalities`
*  `Projects` belongsToMany `Categories`

# Categories
|column name| data type | details|
-------|----------|--------
|`id` | integer | not null, primary key|
|`name`| string | not null, unique|
*  `Categories` belongsToMany `Projects`

# AddedFunctionalities
|column name| data type | details|
-------|----------|--------
|`id` | integer | not null, primary key|
|`name`| string | not null, unique|
|`vidPic`| blob | null |
|`projectId`| integer | not null, foreign key|
*  `projectId` references `Projects`

# CategoriesAndProjects
|column name| data type | details|
-------|----------|--------
|`id` | integer | not null, primary key|
|`categoryId` | integer | not null, foreign key|
|`projectId`| integer | not null,  foreign key|

*  `categoryId` references `Categories`
*  `projectId` references `Projects`