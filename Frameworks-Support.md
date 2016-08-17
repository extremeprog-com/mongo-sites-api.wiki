At this time we support Angular framework. There is a directive **$mgoInterface** which you can use to simplify the work with MSA in the Angular context. Also it is very useful in the templates. See examples below.

### msa-load directive
You can use MSA requests right in the angular templates. See the example below

```html
<div msa-load="buildings = mgoInterface.find({_type: 'building'})"></div>

<ul class="buildings-wrapper">
  <li ng-repeat="building in buildings track by $index">{{building.name}} | {{building.size}}</li>
</ul>
```
