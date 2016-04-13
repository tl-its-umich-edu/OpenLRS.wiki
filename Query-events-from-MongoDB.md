## Mongo caliper event query

The JSON returned by this MongoDB query:

```javascript
db.event.find().sort({_id:-1}).limit(1)
```

Contains all 10 fields of the last document inserted into the `event` collection.  Only one of those fields, `raw`, contains the Caliper event JSON.  Interestingly, one of the fields, `_id`, the MongoDB internal ID, shows values like `ObjectId("570b9d99e4b037b6eb937d7f")`, which is not valid JSON.

To see only the Caliper event JSON (the value of the `raw` field), a more specific query is required:

```javascript
db.event.find().sort({_id:-1}).limit(1).toArray()[0].raw
```

The backslashes that escape the quotes within the JSON are not shown, since this is the raw value.

To display this JSON in a somewhat pretty format, add a call to `JSON.parse()`:

```javascript
JSON.parse(db.event.find().sort({_id:-1}).limit(1).toArray()[0].raw)
```

The JSON formatter and validator at [https://jsonformatter.curiousconcept.com/](https://jsonformatter.curiousconcept.com/) is very helpful you you don't have a JSON tool installed locally.

## Retrieve array of caliper events from MongoDB

Some javascript is required to return multiple raw caliper events. The following script will return a valid json array of the 20 most recent raw caliper events.

```javascript
function printRaw(element, index, array) { 
   if (index>0) { 
     print(","); 
   } 
   print( JSON.parse (tojson(element['raw'])) ); 
} 

db = db.getSiblingDB('openlrs'); 
cursor = db.event.find().sort({_id:-1}).limit(20).toArray(); 

print( "["); 
cursor.forEach(printRaw); 
print ("]"); 
```

