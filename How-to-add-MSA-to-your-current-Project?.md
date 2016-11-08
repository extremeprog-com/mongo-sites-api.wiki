Take for now the following: your project name is Finger.

## a. You have a server and you will use a Docker container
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
Run ```prepare_site``` script that will set up db collections for your site, default admin user and domain name of your project.
```bash
$ prepare_site --site-name=finger --domain-name=finger.com --default-admin=my.email@gmail.com
```

Sign up at the admin panel with the default admin email, that you've specified earlier. This is done in order to control the admin access to the site. So the first user registered at the system will be an admin. And others - not.

### Add msa javascript interface to your site page

```html
<script src='http://hostname:8080/mongoSitesApi.js?site=finger'></script>
```

## b. You will install msa locally using git repo
Just run

```
$ git clone git@github.com:extremeprog-com/mongo-sites-api.git
$ npm update
```

## d. You don't have a server. Just make it work!
Proceed to our web-site, register and use msa in three clicks.


## Further steps
Now MSA is up and running. So you can start adding objects and use other features of it. Refer to [API documentation](https://github.com/extremeprog-com/mongo-sites-api/wiki/API-Documentation).