## prepare_site

Prepare basic settings for your site like site name, domain names, free_register option, etc.

For docker-based deployments:

**help**

```docker exec -it {msa-container-name} bash -c './prepare_site -h'```

**show sites configuration**

```docker exec -it {msa-container-name} bash -c './prepare_site --show'```

Example output:

```
[
   {
      _id: 'site-name-1',
      free_register: true,
      names: [ 'site1.com', 'www.site1.com' ,'app.site1.com', 'admin.site1.com'],
      hash_key: 'e89jrwr90w...',
      crypto_key: '7qy3hw9i30...',
   },
   {
      _id: 'site-name-2',
      names: [ 'site1.com', 'www.site2.com' ]
   }
]
```

Options are:

* _id – site name
* free_register – any user can register on that site
* names – domain names for that site
* hash_key – secret key for password hashing
* crypto_key – secret key for encrypting sessions


**create/update site**

```
docker exec -it msa-container-name bash -c './prepare_site \
     --site-name=site-name-1 \
     --domain-name=site1.com \
     --domain-name=www.site1.com \
     --domain-name=app.site1.com \
     --domain-name=admin.site1.com \
     --free-register=true'
```

## add_admin_user
When you want to add the first admin user to your system you can just use add_admin_user.js script. It will guide you for each step.

``` node msa-config-layer/add_admin_user.js```

If you have several sites it will ask you a site name to which you need to add your admin user.