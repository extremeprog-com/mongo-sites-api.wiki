## General Requests

**mongoSitesApi.mgoInterface.find(query, projection)**
***
Finds and returns documents in the collection. **query** specifies the selection filter, **projection** specifies the fields of selected data to return. Returns Promise object.

```javascript
mongoSitesApi.mgoInterface
    .find({ "_type": "Car", "country": "Belgium" }, { "limit": 5 })
    .then(function(res) {
        // your code here
    })
```

**mongoSitesApi.mgoInterface.findOne(query, projection)**
***
Finds and returns the first document in the collection according to **query**, that specifies the selection filter. **projection** specifies the fields of selected data to return. Returns Promise object.

```javascript
mongoSitesApi.mgoInterface
    .findOne({ "_type": "Car", "country": { "$in": ["France", "Germany"] }}, { "model": 0 })
    .then(function(res) {
        // your code here
    })
```

**mongoSitesApi.mgoInterface.aggregate([stage1, stage2, stage3, ...])**
***
Performs Mongo stage-based aggregation operations. Method accepts an array of stages for aggregation. Returns Promise object.

```javascript
mongoSitesApi.mgoInterface
    .aggregate([
        { "$match": { "_type": "Car", "country": "Germany" } },
        { "$group": { "year": "2014" } },
        { "$project": { "_id": "$model", "year": "$year" } }
        { "$limit": 15 }
    ])
    .then(function(res) {
        // your code here
    })
```

**mongoSitesApi.mgoInterface.insert([{}])**
***
Inserts the document or a set of document into a collection. Accepts one document or an array of documents. Returns Promise object.

```javascript
mongoSitesApi.mgoInterface
    .insert([{ "_type": "Car", "country": "France", "manufacturer": "Bugatti" }])
    .then(function(res) {
        // your code here
    })
```

**mongoSitesApi.mgoInterface.update(query, update, params)**
***
Updates a document or a set of documents in the collection defined by **query** param. **update** param defines the modifications to apply. **params** is an optional object with additional parameters for update (upsert, multi, writeConcern). Returns Promise object.

```javascript
mongoSitesApi.mgoInterface
    .update(
        { "_type": "Car", "country": "France", "manufacturer": "Bugatti" },
        { "$addToSet": { flags: { last_version: true } } },
        { "multi": true }
    )
    .then(function(res) {
        // your code here
    })
```

**mongoSitesApi.mgoInterface.mapReduce()**
***
Performs map-reduce aggregation operations over a collection. Returns Promise object.

**mongoSitesApi.mgoInterface.remove(query, params)**
***
Remove a document or a set of documents defined by **query** in the collection. **params** is an object with the fields: (justOne, writeConcern). Returns Promise object.

```javascript
mongoSitesApi.mgoInterface
    .remove({ "_id": "98234jfsdf7864hf9sdss"})
    .then(function(res) {
        // your code here
    })
```

## Auth Requests

**mongoSitesApi.auth**
***
**mongoSitesApi.auth_register**
***
**mongoSitesApi.auth_users**
***
**mongoSitesApi.auth_check**
***
**mongoSitesApi.auth_logout**
***
**mongoSitesApi.auth_update**
***
**mongoSitesApi.auth_delete**
***


## Complex Requests