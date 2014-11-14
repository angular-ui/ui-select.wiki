The `ui-select` directive is the main directive of the module.

### Themes

ui-select has the following themes:

- `bootstrap` inspired from the popular [bootstrap framework](http://getbootstrap.com/).
- `select2` inspired from [select2](http://ivaynberg.github.io/select2/) jQuery widget
- `selectize` inspired from [selectize](http://brianreavis.github.io/selectize.js/) jQuery widget

You must include the theme asset from the project in order to utilize the theme.

    <link rel="stylesheet" href="http://netdna.bootstrapcdn.com/bootstrap/3.1.1/css/bootstrap.css">
    <link rel="stylesheet" href="http://cdnjs.cloudflare.com/ajax/libs/select2/3.4.5/select2.css">
    <link rel="stylesheet" href="http://cdnjs.cloudflare.com/ajax/libs/selectize.js/0.8.5/css/selectize.default.css">

Themes can be set at a global level using a provider:

    var app = angular.module('app', ['ui-select']);

    app.config(function(uiSelectConfig) {
      uiSelectConfig.theme = 'bootstrap';
    });
    
or as a property on the select element like:

    <ui-select ng-model="animal.id" theme="bootstrap">
        ...
    </ui-select>

### Global Config Options

You can set some options at the global level using the `uiSelectConfig` constant like:

    app.config(function(uiSelectConfig) {
      uiSelectConfig.theme = 'bootstrap';
      uiSelectConfig.resetSearchInput = true;
    });


### Attributes

| option | description | value |
|---|---|---|
| `ng-disabled` | Control is disabled | boolean |
| `search-enabled` | Search is enabled | boolean |
| `reset-search-input` | Clears the search box after selecting an option | boolean |
| `theme` | Style of control, see themes section | string |
| `ng-model` | Object bound to control | string,number,array |

### Events

| event name | description | example |
|---|---|---|
| `on-remove` | Occurs when an item was removed | `on-remove="someFunction($item, $model)"` |
| `on-select` | Occurs when an item was selected | `on-select="someFunction($item, $model)"` |

    
### Examples: Multiple Selection

Multi selection allows the user to select multiple values.  To enable it add the the `multiple` attribute to your select element; example:

     <ui-select multiple ng-model="animal.id">
        ...
     </ui-select>
     
in the `ui-select-match` element you need to change your naming to match your selected item like:

    <ui-select-match placeholder="Select person...">
        {{$item.name}} &lt;{{$item.email}}&gt;
    </ui-select-match>

note the `$item` usage instead of `$select.selected.name` like in a our single item implementation.

### Examples: Async

     <ui-select-choices repeat="address in addresses track by $index"
             refresh="refreshAddresses($select.search)"
             refresh-delay="0">