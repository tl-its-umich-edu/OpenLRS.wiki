## The MongoDB shell interface

MongoDB includes an interactive interface called `mongo` for use from a shell prompt.  As explained in the `man` page for `mongo`:

>mongo  is  an  interactive JavaScript shell interface to MongoDB, which provides a powerful interface for systems administrators as well  as  a way  for  developers  to  test queries and operations directly with the database. mongo also provides a fully functional JavaScript environment for use with a MongoDB.

## Connecting to the OpenLRS MongoDB

At a shell prompt, enter:

```sh
mongo openlrs
```

Usually, connections to the MongoDB server are made from the OpenLRS server.  This command works from there:

```sh
mongo ip-172-30-0-82.ec2.internal/openlrs
```

## Retrieve a single Caliper event


> ***
> ⚠️
> > > _**WARNING:**_
> > > * JSON objects returned from a simple query of OpenLRS' MongoDB are _**NOT**_ valid Caliper objects.
> > > * Caliper data is contained within the `raw` attribute only.
> > > * Other attributes (e.g., `_id`, `_class`, `eventFormatType`, etc.) are OpenLRS-specific internal metadata that do not pertain to the user actions that caused the Caliper event to be generated.
>
> ⚠️
> ***

The JSON returned by this query:

```javascript
db.event.find().sort({_id:-1}).limit(1);
```

Contains all ten fields of the last document stored in the `event` collection.  Only one of those fields, `raw`, contains the Caliper event JSON.  (Interestingly, one of the fields, `_id`, the MongoDB internal ID, shows values like `ObjectId("570b9d99e4b037b6eb937d7f")`, which is not valid JSON.)

To see only the Caliper event JSON (the value of the `raw` field), a more specific query is required:

```javascript
db.event.find().sort({_id:-1}).limit(1).toArray()[0].raw;
```

The backslashes that escape the quotes within the JSON of the previous example aren't used here, since this is the raw string value.

To display this JSON neatly formatted, add a call to `JSON.parse()`:

```javascript
JSON.parse(db.event.find().sort({_id:-1}).limit(1).toArray()[0].raw);
```

Attributes of the JSON are accessible as they would be in ordinary JavaScript.  For example, to get the timestamp from the most recent Caliper event, use either of the following:

```javascript
JSON.parse(db.event.find().sort({_id:-1}).limit(1).toArray()[0].raw).eventTime;
JSON.parse(db.event.find().sort({_id:-1}).limit(1).toArray()[0].raw)['eventTime'];
```

The second form is useful if the attribute name contains characters that may be interpreted as JavaScript operators.  For example, attribute names like `@context` or `phone-number` should be referenced as an index, not an object attribute.

The JSON formatter and validator at [https://jsonformatter.curiousconcept.com/](https://jsonformatter.curiousconcept.com/) can be very helpful if you don't have a JSON tool installed locally.

## Retrieve an array of Caliper events

To retrieve the twenty most recent Caliper events and assign them to an array named `recentEvents`:

```javascript
recentEvents = db.event.find().sort({_id:-1}).limit(20).toArray().
    map(function(x){return JSON.parse(x.raw)});
```

To print the contents of `recentEvents` as neatly formatted JSON:

```javascript
printjson(recentEvents);

// Alternatively, assign the JSON to a variable for use later
recentEventsJson = tojson(recentEvents);
print(recentEventsJson);
```

> ### Alternate method
>
> Retrieving multiple Caliper events can be done in various ways.  Instead of working with events as native data types and objects, this alternate method demonstrates treating them as strings.  As in the previous example, this method retrieves the twenty most recent Caliper events, but it prints them directly to the console instead of storing them in an array:
>
> ```javascript
> function printRaw(element, index) { 
>    if (index > 0) { 
>      print(','); 
>    } 
>    print(element.raw); 
> } 
>
> db = db.getSiblingDB('openlrs'); // Only necessary if not already connected to DB
> cursor = db.event.find().sort({_id:-1}).limit(20).toArray(); 
>
> print('['); 
> cursor.forEach(printRaw); 
> print (']'); 
> ```
