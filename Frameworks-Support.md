At this time we support Angular framework. There is a directive **$mgoInterface** which you can use to simplify the work with MSA in the Angular context. Also it is very useful in the templates. See examples below.

### Add $msaInterface into your project page
```html
<script src="http://hostname:8080/mongoSitesApi.angular.js?site=msa"></script>
```

```javascript
var yourProject = angular.module('yourProject', ['mongoSitesApi']);
```
Note please that a site param is your site name, that you've used in the db.

### msaLoad directive
You can use MSA requests right in the angular templates. See the example below

```html
<div msa-load="buildings = mgoInterface.find({_type: 'building'})"></div>

<ul class="buildings-wrapper">
  <li ng-repeat="building in buildings track by $index">{{building.name}}</li>
</ul>
```
