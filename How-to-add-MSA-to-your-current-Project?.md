## a. I have a server and I will use a Docker container
On this server you need to have already installed docker service.

### Prepare server

There are two different options. You can install and run a "naked" MSA container and set up everything manually. Or you can use pre-configured Docker container just not to waist a lot of time on configurations.

#### Naked container
This command pulls the image extremeprog/mongo-sites-api and runs container with name msa on your server.

```bash
$ docker run -d -it --restart=always --name=msa \
 -v /var/lib/mongo-sites-api/mongodb:/var/lib/mongodb \
 -p 8080:80 extremeprog/mongo-sites-api
```

#### Pre-configured container

There is already configured site with name "msa" and admin user with credentials admin@msa.com/admin in the pre-configured container. Simply use the following command.

```bash
$ docker run -d -it --restart=always --name=msa \
 -v /var/lib/mongo-sites-api/mongodb:/var/lib/mongodb \
 -p 8080:80 extremeprog/mongo-sites-api:pack
```

### Set up site and admin user

To simply set up a new site run ```./msa init``` and answer all required questions. As a result you will get a record in the _mongo-sites_ database with your site in _sites collection:

```
[
   {
      _id: 'site-name-1',
      free_register: true,
      names: [ 'site1.com', 'www.site1.com' ,'app.site1.com', 'admin.site1.com'],
      hash_key: 'e89jrwr90w...',
      crypto_key: '7qy3hw9i30...',
   }
]
```

And if you specified the admin user, the record in the database in site-{site-name}-users collection:
```
[
    {
        _id: "admin@site.com",
        _originated: 1239345973,
        passwordHash: 'dj4dfsdf...'
    }
]
```

### Add msa javascript interface to your site page

```html
<script src='http://hostname:8080/mongoSitesApi.js?site=name'></script>
```

## b. I will install msa locally using git repo
Just run

```
$ git clone git@github.com:extremeprog-com/mongo-sites-api.git
$ npm update
```

Start the database instance. Make sure you have already installed mongodb on your working machine.

```
$ npm run startdb
```

Run server

```
$ PORT=8080 node msa-http-layer/server.js
```

## d. I don't have a server. Just make it work!
Proceed to our web-site https://msa.extremeprog.com, register and use msa in three clicks.


## Further steps
Now MSA is up and running. So you can start adding objects and use other features of it. Refer to [API documentation](https://github.com/extremeprog-com/mongo-sites-api/wiki/API-Documentation).