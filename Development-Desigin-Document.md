# 1 Architecture

# 2 Database

### 2.1 Tag Management

**my_tag**

* Data size: 100,000~10,000,000,000
* Partition: yes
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

* Data size: 100~10,000
* Partition: no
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

**my_tag_relation**

* Data size: 1000,000~100,000,000,000
* Partition: yes
* Access business
  * Management list (pagination, search [`active`, `name`, `category`, `type`, `submitter`], order [`count`, `time_created`])
  * AJAX - search (`name`)
  * Script - collection (insert [`id`, `name`])
  * AJAX - analytize the count (`count`)
  * Foreign key (`id`)
* Table details
  * Engine type: MyISAM

|Description|Name|Type|
|:---------:|:--:|:--:|
|Tags name|tags|array|
|Tags ids|tids|array, reserved|
|Relevancy marked by editor|expt_relevancy|float, between 0 and 1|
|Relevancy obtained by learning|relevancy|float|
