Schema for PostgreSQL using Sequelize ORM


[[/wiki-images/remorph_app.jpg|ALT TEXT]]


## `Users`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|string|not null, indexed, primary key|
|`first_name`|string(30)|not null|
|`last_name`|string(30)|not null|
|`email`|string(255)|not null, unique|
|`username`|string(30)|not null, unique|
|`hashedPassword`|binary|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|


## `Campaigns`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`userId`|integer|not null|
|`title` |string(50)|not null|
|`description` |textarea|not null|
|`media_url` |string(255)|not null|
|`categoryId`|integer|not null|
|`locationId`|integer|not null|
|`account_type` |string(20)|not null|
|`goal_amount` |integer|not null|
|`amount_generated` |integer|not null|
|`location` |string(30)|not null|
|`duration` |datetime|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Sequelize `belongsTo` `users` association
* Sequelize `belongsTo` `categories` association
* Sequelize `belongsTo` `Locations` association

## `Contributions`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`userId`|integer|not null|
|`campaignId`|integer|not null|
|`rewardId`|integer|not null|
|`amount`|integer|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|


* Sequelize `belongsTo` `users` association 
* Sequelize `belongsTo` `campaigns`association
* Sequelize `hasMany` `rewards`association


## `Rewards`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`userId`|integer|not null|
|`campaignId`|integer|not null|
|`name`|string(30)|not null|
|`description`|Text|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Sequelize `belongsTo` `users` association 
* Sequelize `belongsTo` `campaigns` association


## `Categories`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`name`|string(30)|not null|

## `Locations`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`name`|string(30)|not null|


## `follows`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`userId`|integer|not null|
|`campaignId`|integer|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Sequelize `belongsTo` `users` association
* Sequelize `hasMany` `campaigns` association



## `bankAccounts`

|**column name**|**data type**|**details**|
|-|-|-|
|`id`|integer|not null, primary key|
|`userId`|integer|not null|
|`bank_name`|string(20)|not null|
|`bank_location`|string(20)|not null|
|`rounting_number`|integer|not null|
|`account_number`|integer|not null|
|`createdAt`|datetime|not null|
|`updatedAt`|datetime|not null|

* Sequelize `belongsTo` `users` association 
* To be implemented in the future as bonus feature