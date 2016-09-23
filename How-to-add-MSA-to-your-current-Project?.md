## Installation
Install MSA on your server. To prepare your environment install Docker on your server.
Take for now the following: your project name is Finger, so it will be the name os the _site_.

This command pulls the image extremeprog/mongo-sites-api and runs container with name msa on your server.
```bash
$: docker run -d -it --restart=always --name=msa \
 -v /var/lib/mongo-sites-api/mongodb:/var/lib/mongodb \
 -p 8080:80 extremeprog/mongo-sites-api
```

Run prepare_site script that will set up db collections for your site.
```bash
$: prepare_site finger
```