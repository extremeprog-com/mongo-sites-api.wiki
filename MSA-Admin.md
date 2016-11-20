MSA Admin is an admin panel for managing data from mongodb. Why don't we use something like default mongo admin interface? Because it's rather inconvenient and does not allow you to create and run customary mongo requests. Also we added a plugins for UI customization of the admin panel so you can present your data in the way you like it.

## How to install MSA Admin?
MSA starts running automatically once you launch the MSA server. You just need to go by the link http://{site-name}.yourdomain.com.

## How to use it?
To login to the panel you need to have the user with admin rights. If you don't already have them just use the `add_admin_user` script (documentation is [here](https://github.com/extremeprog-com/mongo-sites-api/wiki/Administration#add_admin_user)).

## Customization with plugins
Plugin is just an object with the _type Plugin. With plugins you can customize the appearance of the admin and set custom permissions per each type of user to allow or suppress an access to the particular data types.

### Plugin Object Fields

**listTemplates** is an array that contains templates that describe the appearance of your data.

``` javascript

{
   "htmlTemplate": "<div></div>", // html code (also can contain styles)
   "title": "Form", // name of the current type of view
   "type": "Car" // type of the object
}

```

### Plugin Object Example

``` javascript

{
  "_id": "578c0efddfa51c002448bdf5",
  "_modified": 1470390776,
  "_originated": 1468796669,
  "_type": "Plugin",
  "listTemplates": [
    {
      "htmlTemplate": "<style>\n.msa-elo-list { padding: 10px; box-sizing: border-box; }\n.msa-elo-list-item { padding: 20px 10px; border: 1px solid #000; margin-top: -1px; cursor: pointer;}\n.msa-elo-list-item:hover { background-color: #e6e6e6;  }\n.msa-elo-list-control { float: right; }\n.msa-elo-list-item-words { margin-left: 0.5em; }\n</style>\n<div ng-repeat=\"object in objects\" class=\"msa-elo-list\">\n    <div class='msa-elo-list-item' ng-click=\"state.shouldShowEditJSONModal = [{ code: object }]\"><b>{{object.template}} ({{object.settings.focus}})</b>\n<span class='msa-elo-list-item-words'>\n<span ng-repeat=\"step in object.steps\">{{step.settings.word._word.word_text}}, </span>\n</span>\n</div>\n</div>",
      "title": "Form",
      "type": "Exercise"
    },
    {
      "htmlTemplate": "<style>\n.msa-elo-list { padding: 10px; box-sizing: border-box; }\n.msa-elo-list-item { padding: 20px 10px; border: 1px solid #000; margin-top: -1px; cursor: pointer;}\n.msa-elo-list-item:hover { background-color: #e6e6e6;  }\n.msa-elo-list-item-words { margin-left: 0.5em; }\n</style>\n<div ng-repeat=\"object in objects\" class=\"msa-elo-list\">\n    <div class='msa-elo-list-item' ng-click=\"state.shouldShowEditJSONModal = [{ code: object }]\"><b>{{object.group_name}}</b>\n<span class='msa-elo-list-item-words'>\n<span ng-repeat=\"step in object.students\">{{step}}, </span>\n</span>\n</div>\n</div>",
      "title": "Form",
      "type": "UserGroup"
    },
    {
      "htmlTemplate": "<style>\n.msa-elo-list { padding: 10px; box-sizing: border-box; }\n.msa-elo-list-item { padding: 20px 10px; border: 1px solid #000; margin-top: -1px; cursor: pointer;}\n.msa-elo-list-item:hover { background-color: #e6e6e6;  }\n.msa-elo-list-item-words { margin-left: 0.5em; }\n</style>\n<div ng-repeat=\"object in objects\" class=\"msa-elo-list\">\n    <div class='msa-elo-list-item' ng-click=\"state.shouldShowEditJSONModal = [{ code: object }]\"><b>{{object._id}}</b> <span ng-show=\"object.type.length\">[{{object.type.join(', ')}}]</span>\n</div>\n</div>",
      "title": "Form",
      "type": "Users"
    }
  ],
  "name": "Default Admin Interface"
}

```

