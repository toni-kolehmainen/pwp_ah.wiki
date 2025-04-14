# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---
![Database diagram](uploads/448d6edbd82d4784e9aff04dcbb1c60c/database_diagram.png)
:pencil2: *The table can have the following structure*
User Obejct
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|Id|Int|Auto created|Automaticly created primary key.|Increment|Primary key|
|Name|varchar(100)|Not null|Name of the user|Required|-| 
|Nickname|varchar(20)|Optional|User's chosen nickname|Optional, Short text|-| 
|email|Varchar(50)|Unique, Not null|User's email address|Unique, Required|-| 
|phone|Varchar(20)|Not null|User's phone number|Required|-| 
|password|Text|Not Null|Hashed password for authentication|Sensitive data, Hashed|-|

Bids Obejct
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|Id|Int|Auto created|Automatically created primary key| Increment| Primary key|
|auction id|Int| Int value from Auction table, can't be null|Reference to the auction being bid on|Foreign key | Foreign key -> Auction(id)|
|buyer id|Int| Int value (user id), can't be null|Reference to the user placing the bid|Foreign key|Foreign key -> Users(id)|
|amount|Decimal(10,2)|must be positive|Bid amount in currency|Not null|-|
|buy time|Timestamp|Defaults to current time|Time when the bid was placed|Not null|-|

Item Obejct
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|Int|Auto created|Automatically created primary key|Increment|Primary key|
|name|Varchar(100)|Not null|Name of the item|Unique, required|-|
|description|Text|Optional|Detailed description of the item|Long text storage|-|
|seller id|Int|Values from Users.id|Reference to the user selling the item| Foreign key|Foreign key -> Users(id)|
|category id|Int|Values from Categories.id|Reference to the item's category|Foreign key| Foreign key -> Categories(id)|

Auction Obejct
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|Id|Int|Auto created|Automatically created primary key|Increment|Primary key|
|description|Text|Optional|Short description of the auction|Long text storage|-|
|item id|Int|Values from Item.id|Reference to the item being auctioned|Foreign key|Foreign key -> Item(id)|
|seller id|Int|Values from Users.id| Reference to the seller| Foreign key| Foreign key -> Users(id)|
|start time|Timestamp|Not null|Start time of the auction|Not null|-|
|end time|Timestamp|Not null|End time of the auction|Not null|-|
|start price|Decimal(10,2)|Must be positive|Initial price set by the seller|Not null|-|
|current price|Decimal(10,2)|Defaults to starting price|Current highest bid price|Not null, Default 0.00|-|

Categories Obejct
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|Int|Auto created|Automatically created primary key|Increment|Primary key|
|name|Varchar(100)|Unique, Not null|Name of the category|Unique, required|-|
|description|Text|Optional|Detailed description of the category|Long text storage|-|

:pencil2: *Do not forget to include a diagram presenting the relations*

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Code the models, instructions, little bit of database impletation.|Toni Kolehmainen|4h| 
|Planning of database implementation |Md Mobusshar Islam|2h| 
|||| 
|||| 
|||| 