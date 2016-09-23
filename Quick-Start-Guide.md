## 1. Introduction
## 2. Installation
Installation via npm.
```bash
$ npm install mongo-sites-api
```

Checking out github repo.
```bash
$ git clone git@github.com:extremeprog-com/mongo-sites-api.git
$ npm update
```

## 3. Preparing Environment
Install mongodb on your local machine (also you can use the mongo instance remotely). Refer official MongoDB page [Install MongoDB](https://docs.mongodb.com/manual/installation/).

#### Start mongodb
```bash
$ npm run startdb
```

Once you've started mongodb service run ```prepare_site``` to prepare your mongodb. It will set up db collections for your site, default admin user and domain name of your project.
```bash
$ prepare_site --site-name=site --domain-name=site.com --free-register=true
```

#### Run server
```bash
$ npm start
```

## 4. Hello World
## 5. Further readings