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

**mongoSitesApi.auth(login, password)**
***
Authorizes the user at the system. Returns Promise object.

```javascript
mongoSitesApi
    .auth("user@msa.com", "sdfj38D$hd")
    .then(function(res) {
        // your code here
    })
```

**mongoSitesApi.auth_register(params)**
***
Registers a new user at the system. **params** is an object with user details and auth data. Returns Promise object.

```javascript
mongoSitesApi
    .auth_register({email: "new_user@msa.com", password: "mgJ8$fgG"})
    .then(function(res) {
        // your code here
    })
```

**mongoSitesApi.auth_users()**
***
Retrieves all users of the system. Returns Promise object.

```javascript
mongoSitesApi
    .auth_users()
    .then(function(res) {
        // your code here
    })
```

**mongoSitesApi.auth_check()**
***
Checks if the user is logged in the system. Returns Promise object.

```javascript
mongoSitesApi
    .auth_check()
    .then(function(res) {
        // your code here
    })
```

**mongoSitesApi.auth_logout()**
***
Unauthorizes the user at the system. Returns Promise object.

```javascript
mongoSitesApi
    .auth_logout()
    .then(function(res) {
        // your code here
    })
```

**mongoSitesApi.auth_update(params)**
***
Updates a user data. Accepts an object with user data to be updated. Returns Promise object.

```javascript
mongoSitesApi
    .auth_update()
    .then(function(res) {
        // your code here
    })
```

**mongoSitesApi.auth_delete(login || [login1, login2, ...])**
***
Removes a user or a group of users from the system. Accepts a login string or an array of logins. Returns Promise object.

```javascript
mongoSitesApi
    .auth_delete(["user1@msa.com", "user2@msa.com"])
    .then(function(res) {
        // your code here
    })
```


## Misc Requests

**mongoSitesApi.save()**
***
**mongoSitesApi.graph_add()**
***
**mongoSitesApi.graph_search()**
***
**mongoSitesApi.graph_update()**
***
**mongoSitesApi.snapshots()**
***
**mongoSitesApi.snapshots_one()**
***
**mongoSitesApi.snapshots_revert()**
***
**mongoSitesApi.graph_remove()**
***
**mongoSitesApi.listObjectTypes()**
***
**mongoSitesApi.listDataTypes()**
***