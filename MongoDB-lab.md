### Installation

Refer to the [Installation Guide](http://docs.mongodb.org/manual/installation/) for installing mongonDB on different OSs.

### Basic Operations
* [Getting Started](http://docs.mongodb.org/manual/tutorial/getting-started/) - Connecting to a database, Creating a collection and inserting documents, Querying on collections and documents.
* [CRUD Operations](http://docs.mongodb.org/manual/crud/) - Create, Read, Update, Delete

### Hands-on Practice
1.Download the JSON format test data [sales.json](http://pages.iu.edu/~miaochen/z604_fall2014/sales.json)  (sales data for customers)  
Data example:
```js
{ "_id" : { "$oid" : "52f82a4c9162206f8f618fb7" }, 
	"cust_name" : "Liu", 
	"ord_date" : { "$date" : 1321246800000 }, 
	"price" : 25, 
	"items" : [ 
		{ "itemID" : "mmm", "qty" : 5, "price" : 2.5 }, 
		{ "itemID" : "nnn", "qty" : 5, "price" : 2.5 } ] 
}
```
Note that `"items"` is embedded documents.  

2.Download the CVS format test data [flight.csv](http://pages.iu.edu/~miaochen/z604_fall2014/flight.csv)   (flight delay dataset, with header)  

Data example
```js
"ORIGIN_AIRPORT_ID","ORIGIN_AIRPORT_SEQ_ID","ORIGIN_CITY_MARKET_ID","DEST_AIRPORT_ID","DEST_AIRPORT_SEQ_ID","DEST_CITY_MARKET_ID","DEP_DELAY_NEW",
10135,1013503,30135,11433,1143302,31295,0.00,
10135,1013503,30135,11433,1143302,31295,132.00,
```
`DEP_DELAY_NEW`: minutes the flight delay from the `"ORIGIN_AIRPORT_ID"` to `"DEST_AIRPORT_ID"`. (0 means on time)

3.Start MongoDB with commend from MongoDB folder (you need to create a DB folder):  
```bash
bin/mongod --dbpath DB/
```
You may need 
```bash
sudo bin/mongod --dbpath DB/
```
Refer [here](http://docs.mongodb.org/manual/reference/configuration-options/#storage.dbPath) for where mongodb stores your data by default. <br>
4.Open another terminal. Start Mongo: 
```
bin/mongo
```

5.In mongo terminal, 
```
“show dbs” #show existing DBs

local	0.078125GB
```

6.Create and switch to a new database newDB
```
use newDB
```
Then `show dbs` again. You should find the new database. 

7.Open another terminal to import two datasets to newDB:  
a.Import `sales.json`: 
```
bin/mongoimport -d newDB -c sales --type json --file sales.json
#create a new collection “sales” in the DB “newDB”
```
b.Import `flight.csv` with headline 
```
bin/mongoimport -d newDB -c flight --type csv --file flight.csv --headerline
#create a new collection “flight” in the DB “newDB”
```

8.Switch back to the mongo terminal, and show the existing collections  
```
show collections
``` 
(new sales and flight collections should be there.)

9.Show DB statistics.  
```js
db.stats()

{
	"db" : "newDB",
	"collections" : 11,
	"objects" : 512771,
	"avgObjSize" : 208.1734341450667,
	"dataSize" : 106745300,
	"storageSize" : 132329472,
	"numExtents" : 24,
	"indexes" : 9,
	"indexSize" : 16711744,
	"fileSize" : 469762048,
	"nsSizeMB" : 16,
	"dataFileVersion" : {
		"major" : 4,
		"minor" : 5
	},
	"ok" : 1
}
```
10.Show (search) the content (documents) of the sales collection.  

First query, returns all the documents in sales collection:   
```js
db.sales.find()

{ "_id" : ObjectId("52f82a4c9162206f8f618fb7"), "cust_name" : "Liu", "ord_date" : ISODate("2011-11-14T05:00:00Z"), "price" : 25, "items" : [ 	{ 	"itemID" : "mmm", 	"qty" : 5, 	"price" : 2.5 }, 	{ 	"itemID" : "nnn", 	"qty" : 5, 	"price" : 2.5 } ] }
{ "_id" : ObjectId("52f82a4f9162206f8f618fb8"), "cust_name" : "Miao", "ord_date" : ISODate("2011-11-02T04:00:00Z"), "price" : 16, "items" : [ 	{ 	"itemID" : "aaa", 	"qty" : 3, 	"price" : 2 }, 	{ 	"itemID" : "nnn", 	"qty" : 4, 	"price" : 2.5 } ] }
{ "_id" : ObjectId("52f82a519162206f8f618fb9"), "cust_name" : "Liu", "ord_date" : ISODate("2012-12-14T05:00:00Z"), "price" : 50, "items" : [ 	{ 	"itemID" : "mmm", 	"qty" : 10, 	"price" : 2.5 }, 	{ 	"itemID" : "nnn", 	"qty" : 10, 	"price" : 2.5 } ] }
{ "_id" : ObjectId("52f82a539162206f8f618fba"), "cust_name" : "Miao", "ord_date" : ISODate("2011-01-01T05:00:00Z"), "price" : 18.5, "items" : [ 	{ 	"itemID" : "mmm", 	"qty" : 1, "price" : 2.5 }, 	{ 	"itemID" : "jjj", 	"qty" : 2, 	"price" : 8 } ] }
{ "_id" : ObjectId("52f82a569162206f8f618fbb"), "cust_name" : "Liu", "ord_date" : ISODate("2010-09-20T04:00:00Z"), "price" : 29, "items" : [ 	{ 	"itemID" : "jjj", 	"qty" : 3, 	"price" : 8 }, 	{ 	"itemID" : "nnn", 	"qty" : 2, 	"price" : 2.5 } ] }

```
Second query, returns all the documents in sales collection where cust_name = “Miao”:
```js
db.sales.find({cust_name: "Miao"})

{ "_id" : ObjectId("52f82a4f9162206f8f618fb8"), "cust_name" : "Miao", "ord_date" : ISODate("2011-11-02T04:00:00Z"), "price" : 16, "items" : [ 	{ 	"itemID" : "aaa", 	"qty" : 3, 	"price" : 2 }, 	{ 	"itemID" : "nnn", 	"qty" : 4, 	"price" : 2.5 } ] }
{ "_id" : ObjectId("52f82a539162206f8f618fba"), "cust_name" : "Miao", "ord_date" : ISODate("2011-01-01T05:00:00Z"), "price" : 18.5, "items" : [ 	{ 	"itemID" : "mmm", 	"qty" : 1, "price" : 2.5 }, 	{ 	"itemID" : "jjj", 	"qty" : 2, 	"price" : 8 } ] }

```
Third query, returns all the documents in sales collection where cust_name = “Liu” and price larger than $25; result sort by price descending: 
```js
db.sales.find({cust_name: "Liu", price: {$gt: 25}}).sort({price: -1})

{ "_id" : ObjectId("52f82a519162206f8f618fb9"), "cust_name" : "Liu", "ord_date" : ISODate("2012-12-14T05:00:00Z"), "price" : 50, "items" : [ 	{ 	"itemID" : "mmm", 	"qty" : 10, 	"price" : 2.5 }, 	{ 	"itemID" : "nnn", 	"qty" : 10, 	"price" : 2.5 } ] }
{ "_id" : ObjectId("52f82a569162206f8f618fbb"), "cust_name" : "Liu", "ord_date" : ISODate("2010-09-20T04:00:00Z"), "price" : 29, "items" : [ 	{ 	"itemID" : "jjj", 	"qty" : 3, 	"price" : 8 }, 	{ 	"itemID" : "nnn", 	"qty" : 2, 	"price" : 2.5 } ] }

```
11.Print customer name, order data, and total price (sum) for all the sales where order data > 01/01/2011  
```js
db.sales.group ( {
                   key: { cust_name: 1, ord_date: 1 },
                   cond: { ord_date: { $gt: new Date( '01/01/2011' ) } },
                   reduce: function ( curr, result ) {
                               result.total += curr.price;
                           },
                   initial: { total : 0 }
                } )

[
	{
		"cust_name" : "Liu",
		"ord_date" : ISODate("2011-11-14T05:00:00Z"),
		"total" : 25
	},
	{
		"cust_name" : "Miao",
		"ord_date" : ISODate("2011-11-02T04:00:00Z"),
		"total" : 16
	},
	{
		"cust_name" : "Liu",
		"ord_date" : ISODate("2012-12-14T05:00:00Z"),
		"total" : 50
	}
]

```

12.For sales collection, aggregate price (to sum) for each order date, where cust_name = “Liu”  
```js
db.sales.aggregate (
 { $match : { cust_name: "Liu" }},
 { $group : { _id: "$ord_date", total: { $sum: "$price"}}}
 )

{
	"result" : [
		{
			"_id" : ISODate("2010-09-20T04:00:00Z"),
			"total" : 29
		},
		{
			"_id" : ISODate("2012-12-14T05:00:00Z"),
			"total" : 50
		},
		{
			"_id" : ISODate("2011-11-14T05:00:00Z"),
			"total" : 25
		}
	],
	"ok" : 1
}

```
Please interpret this result.  

13.Experience MapReduce with MongoDB. Map function key = customer name; value = price. Reduce sum prices for each customer. Result will be printed in a new collection named `customers_total`. 
```js
db.sales.mapReduce (
		function() { emit( this.cust_name, this.price )},
		function(key, values) { return Array.sum(values) },
		{
			out: "customers_total"
		}
	       )

{
	"result" : "customers_total",
	"timeMillis" : 9,
	"counts" : {
		"input" : 5,
		"emit" : 5,
		"reduce" : 2,
		"output" : 2
	},
	"ok" : 1,
}

```
Question: what the result means? Interpret please… 
	Access result by:
```js
db.customers_total.find()

{ "_id" : "Liu", "value" : 104 }
{ "_id" : "Miao", "value" : 34.5 }

```
14.For flight collection, group by `ORIGIN_AIRPORT_ID`, and show distinct `ORIGIN_AIRPORT_ID` list:
```js
db.flight.distinct("ORIGIN_AIRPORT_ID")

[
	10135,
	10136,
	10140,
	10141,
	10146,
	10155,
	……
]
```
15.Explain the following query: 
```js
db.flight.group( {
 	key: {DEST_AIRPORT_ID:1},
 	cond:{ORIGIN_AIRPORT_ID:10135, DEP_DELAY_NEW:{$gt: 0}},
 	reduce: function(cur, result) {result.total_delay += cur.DEP_DELAY_NEW},
 	initial:{total_delay:0},
 })

[
	{
		"DEST_AIRPORT_ID" : 11433,
		"total_delay" : 1218
	},
	{
		"DEST_AIRPORT_ID" : 10397,
		"total_delay" : 589
	},
	{
		"DEST_AIRPORT_ID" : 13930,
		"total_delay" : 1169
	},
	{
		"DEST_AIRPORT_ID" : 12264,
		"total_delay" : 6
	},
	{
		"DEST_AIRPORT_ID" : 13204,
		"total_delay" : 74
	},
	{
		"DEST_AIRPORT_ID" : 11057,
		"total_delay" : 258
	}
]

```
16.Test Index.  
First, we will search the flight collection with the following query:
```js
db.flight.find({ORIGIN_AIRPORT_ID: 10135})
```

You will get a large number of results.
Let’s ask MongoDB to explain this query for us:
```js
db.flight.find({ORIGIN_AIRPORT_ID: 10135}).explain()
{
	"cursor" : "BasicCursor",
	"isMultiKey" : false,
	"n" : 300,
	"nscannedObjects" : 509519,
	"nscanned" : 509519,
	"nscannedObjectsAllPlans" : 509519,
	"nscannedAllPlans" : 509519,
	"scanAndOrder" : false,
	"indexOnly" : false,
	"nYields" : 0,
	"nChunkSkips" : 0,
	"millis" : 229,
	"indexBounds" : {
		
	},
	"server" : "slistechs-MacBook.local:27017"
}

```
You should get the above result. Which means, we are using “BasicCusor” to search the flight collection. While we get 300 results from this query, the actual number of search is 509,519 (nscannedObjects, all the documents in the flight collection). The total time for executing this query (in my machine) is 229 millis. 

Let’s try to improve the search performance by creating an index for field `ORIGIN_AIRPORT_ID`:
```js
db.flight.ensureIndex({ORIGIN_AIRPORT_ID: 1})
```

Then, please test the same query again:
```js
db.flight.find({ORIGIN_AIRPORT_ID: 10135}).explain()

{
	"cursor" : "BtreeCursor ORIGIN_AIRPORT_ID_1",
	"isMultiKey" : false,
	"n" : 300,
	"nscannedObjects" : 300,
	"nscanned" : 300,
	"nscannedObjectsAllPlans" : 300,
	"nscannedAllPlans" : 300,
	"scanAndOrder" : false,
	"indexOnly" : false,
	"nYields" : 0,
	"nChunkSkips" : 0,
	"millis" : 0,
	"indexBounds" : {
		"ORIGIN_AIRPORT_ID" : [
			[
				10135,
				10135
			]
		]
	},
	"server" : "slistechs-MacBook.local:27017"
}

```
Please tell the difference by using this updated result. 