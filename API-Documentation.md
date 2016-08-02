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

**mongoSitesApi.mgoInterface.findOne()**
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

**mongoSitesApi.mgoInterface.insert()**
***

**mongoSitesApi.mgoInterface.update()**
***

**mongoSitesApi.mgoInterface.mapReduce()**
***

**mongoSitesApi.mgoInterface.remove()**
***


## Auth Requests

## Complex Requests