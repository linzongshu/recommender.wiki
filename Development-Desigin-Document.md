# 1 Architecture

# 2 Database

### 2.1 Tag Management

**my_tag**

* Description: stores tag details
* Data size: 100,000~10,000,000,000
* Segmentation: table (`id` range)
* Access business
  * Management list (pagination, search [`active`, `name`, `category`, `type`, `submitter`], order [`count`, `time_created`])
  * AJAX - search (`name`)
  * Script - collection (insert [`id`, `name`])
  * AJAX - analytize the count (`count`)
  * Foreign key (`id`)
* Table details
  * Engine type: Merge (MyISAM)
  * Key: `name`, `submitter`, `category`

|Description|Name|Type|Default|More|
|:---------:|:--:|:--:|:-----:|:--:|
|Unique ID|id|int(10)|0|Primary, auto increment, not null|
|Tag name|name|varchar(32)|' '|Not null|
|Marked count|count|int(10)|0|Not null|
|Category|category|int(10)|0|Not null|
|Active|active|tinyint(1)|0|Not null|
|Tag type|type|enum('core', 'user')|user|Not null|
|Submitter|uid|int(10)|0|Not null|
|Item counts include it|item_count|int(10)|0|Not null|
|Created time|time_created|int(10)|0|Not null|

**my_tag_category (Under consideration)**

* Description: tag category
* Data size: 100~10,000
* Segmentation: no
* Access business
  * Foreign key (`id`)
* Table details
  * Engine type: MyISAM

|Description|Name|Type|Default|More|
|:---------:|:--:|:--:|:-----:|:--:|
|Unique ID|id|int(10)|0|Primary, auto increment, not null|
|Left side|left|int(10)|0|Not null|
|Right side|right|int(10)|0|Not null|
|Depth|depth|int(10)|0|Not null|
|Category name|name|varchar(255)|' '|Not null|

**my_tag_relevancy**

* Description: tag model, stores relevancy between tags
* Data size: 1000,000~100,000,000,000
* Segmentation: table (`tid` range), partition if necessary
* Access business
  * Management list (pagination, search [`tid`, `rtid`, `source`], order [`relevancy`])
  * AJAX - search (`tid`, `rtid`)
  * Script - calculate relevancy
* Table details
  * Engine type: MyISAM
  * Unique key: `tid`-`rtid`

|Description|Name|Type|Default|More|
|:---------:|:--:|:--:|:-----:|:--:|
|Unique ID|id|int(10)|0|Primary, auto increment, not null|
|Tag ID|tid|int(10)|0|Not null|
|Related tag ID|rtid|int(10)|0|Not null|
|Value source|source|enum('editor','script')|editor|Not null|
|Relevancy|relevancy|float(2,6)|0|Not null|

### 2.2 User Management

**my_user**

* Description: user details
* Data size: 1,000,000~10,000,000
* Segmentation: partition (`uid` range)
* Access business
  * Management list (pagination, search [`uid`])
  * Foreign key (`uid`)
* Table details
  * Engine type: MyISAM

|Description|Name|Type|Default|More|
|:---------:|:--:|:--:|:-----:|:--:|
|Unique ID|id|int(10)|0|Primary, auto increment, not null|
|Username|username|varchar(32)|' '|Not null|
|Nick name|name|varchar(255)|' '|Not null|

**my_user_meta**

* Description: user meta data (such as user tags marked by self, machine script and other users)
* Data size: 1,000,000~10,000,000
* Segmentation: partition (`uid` range)
* Access business
  * Foreign key (`uid`)
* Table details
  * Engine type: MyISAM

|Description|Name|Type|Default|More|
|:---------:|:--:|:--:|:-----:|:--:|
|User ID|uid|int(10)|0|Not null|
|Meta|meta|text|null||

[Reference](https://github.com/eefocus/tag/wiki/User-Model)

**my_user_relevancy**

* Description: stores relevancy between users
* Data size: 10,000,000~100,000,000
* Segmentation: table (`uid` range)
* Access business
  * Foreign key (`uid`)
* Table details
  * Engine type: MyISAM
  * Unique key: `uid`-`ruid`

|Description|Name|Type|Default|More|
|:---------:|:--:|:--:|:-----:|:--:|
|Unique ID|id|int(10)|0|Primary, auto increment, not null|
|User ID|uid|int(10)|0|Not null|
|Related user ID|ruid|int(10)|0|Not null|
|Relevancy|relevancy|float(2,6)|0|Not null|

### 2.3 Item Management

**my_item**

* Description: item details
* Data size: 1,000,000~10,000,000
* Segmentation: vertical (`business`), table if neccessary (`item_id` range)
* Access business
  * Management list (pagination, search [`title`,`item_id`,`business`], order [`item_id`])
  * Foreign key (`item_id`)
* Table details
  * Engine type: MyISAM
  * Key: `item_id`

|Description|Name|Type|Default|More|
|:---------:|:--:|:--:|:-----:|:--:|
|Unique ID|id|int(10)|0|Primary, auto increment, not null|
|Item ID|item_id|int(10)|0|Not null|
|Business|business|tinyint(1)|0|Not null|
|Title|title|varchar(255)|' '|Not null|
|URL|url|varchar(255)|' '|Not null|

**my_item_meta (under consideration)**

* Description: item meta data (such as item keywords, title tags, content tags)
* Data size: 1,000,000~10,000,000
* Segmentation: vertical (`business`), table if neccessary (`item_id` range)
* Access business
  * Management list (`item_id`)
* Table details
  * Engine type: MyISAM

|Description|Name|Type|Default|More|
|:---------:|:--:|:--:|:-----:|:--:|
|Item ID|item_id|int(10)|0|Not null|
|Business|business|tinyint(1)|0|Not null|
|Meta|meta|text|null||

**my_item_relevancy**

* Description: stores relevancy between users
* Data size: 10,000,000~100,000,000
* Segmentation: vertical (`business`), table if neccessary (`item_id` range)
* Access business
  * Management list
  * AJAX - get related items
* Table details
  * Engine type: MyISAM
  * Unique key: `item_id`-`rid`

|Description|Name|Type|Default|More|
|:---------:|:--:|:--:|:-----:|:--:|
|Unique ID|id|int(10)|0|Primary, auto increment, not null|
|Item ID|item_id|int(10)|0|Not null|
|Related item ID|rid|int(10)|0|Not null|
|Relevancy|relevancy|float(2,6)|0|Not null|

**my_item_tag**

* Description: stores relevancy between items and tags
* Data size: 10,000,000~100,000,000
* Segmentation: vertical (`business`), table if neccessary (`item_id` range)
* Access business
  * Management list
  * AJAX - get related items
  * AJAX - get item tags
* Table details
  * Engine type: MyISAM
  * Key: `item_id`, `tid`

|Description|Name|Type|Default|More|
|:---------:|:--:|:--:|:-----:|:--:|
|Unique ID|id|int(10)|0|Primary, auto increment, not null|
|Item ID|item_id|int(10)|0|Not null|
|Tag ID|tid|int(10)|0|Not null|
|Source|source|enum('sok','sos','mark')|sok|Not null|
|Mark count|count|int(10)|0|Not null|

* sok: means self marked or item keyword
* sos: means statistics or segmentation (the title)
* mark: means marked by other users

### 2.4 Stats log

**my_tag_marker**

* Description: stores users who mark tags to items or other users
* Data size: 10,000,000~100,000,000
* Segmentation: vertical (`business`), table if neccessary (`item_id` range)
* Access business
  * Analytize
* Table details
  * Engine type: MyISAM
  * Unique key: `item_id`

|Description|Name|Type|Default|More|
|:---------:|:--:|:--:|:-----:|:--:|
|Unique ID|id|int(10)|0|Primary, auto increment, not null|
|Item ID|item_id|int(10)|0|Not null|
|Tag ID|tid|int(10)|0|Not null|
|Marker|marker|int(10)|0|Not null|
|Time marked|time|int(10)|0|Not null|

**my_user_ratings**

* Description: stores scores a user show to an item
* Data size: 10,000,000~100,000,000
* Segmentation: vertical (`business`), table if neccessary (`item_id` range)
* Access business
  * Analytize
* Table details
  * Engine type: MyISAM
  * Key: `uid,source`, `item`

|Description|Name|Type|Default|More|
|:---------:|:--:|:--:|:-----:|:--:|
|Unique ID|id|int(10)|0|Primary, auto increment, not null|
|User ID|uid|int(10)|0|Not null|
|Item|item|int(10)|0|Not null|
|Business|business|int(10)|0|Not null|
|Rating|rating|int(10)|0|Not null|
|Raw data|raw_data|text|Null| |

**my_feedback**

* Description: whether a recommendation is useful
* Data size: 10,000,000~100,000,000
* Segmentation: vertical (`business`), table if neccessary (`item_id` range)
* Access business
  * Analytize
* Table details
  * Engine type: MyISAM
  * Key: `item,source`

|Description|Name|Type|Default|More|
|:---------:|:--:|:--:|:-----:|:--:|
|Unique ID|id|int(10)|0|Primary, auto increment, not null|
|User ID|uid|int(10)|0|Not null|
|Item viewed|item|int(10)|0|Not null|
|Item recommend|recommend|int(10)|0|Not null|
|Item source|source|int(10)|0|Not null|
|Useful|useful|tinyint(1)|0|Not null, 0 - unuseful, 1 - useful|
