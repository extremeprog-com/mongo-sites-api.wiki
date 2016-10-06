MSA has it's own auth module that can be used for managing users. All users objects are stored in the `site-{site_name}-users` collection.


## Auth User Guide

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

