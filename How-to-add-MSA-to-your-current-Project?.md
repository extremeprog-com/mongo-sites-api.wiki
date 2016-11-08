## Installation via Docker container
Take for now the following: your project name is Finger.

### Prepare server
This command pulls the image extremeprog/mongo-sites-api and runs container with name msa on your server.
```bash
$ docker run -d -it --restart=always --name=msa \
 -v /var/lib/mongo-sites-api/mongodb:/var/lib/mongodb \
 -p 8080:80 extremeprog/mongo-sites-api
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

## Installation via git repo

## Further steps
Now MSA is up and running. So you can start adding objects and use other features of it. Refer to [API documentation](https://github.com/extremeprog-com/mongo-sites-api/wiki/API-Documentation).