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

**mongoSitesApi.mgoInterface.aggregate()**
***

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