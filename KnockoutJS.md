![KnockoutJS](http://www.bvoke.com/wp-content/uploads/2015/08/knockoutjs.jpg)
# 1.Tree
```txt
KnockoutJS In Magento 2_______________________________________________________________________
├── General Concepts
|	├── Aliases 
|	└── Binding values 	
|
├── Custom Magento bindings 
|	├── after render 
|	├── autoselect
|	├── bindHtml
|	├── collapsible
|	├── datepicker
|	├── fadeVisible
|	├── i18n
|	├── keyboard
|	├── magelnit
|	├── optgroup
|	├── outerClick
|	├── range
|	├── resizable
|	├── scope
|	├── staticChecked
|	├── template
|	└── tooltip
._____________________________________________________________________________________________
```
# 2.General Concepts
## Aliases
* In KnockoutJS use **[data-bind="<binding_name>: <value>"]**
* In Magento 2 use can use alias* 
    * **[<binding_alias>="<value">]**
    * **[<binding_alias> args="<value>"]**

## Custom Magento bindings

### 1.afterRender : 
**WHAT**
```php
binding notifies its subscriber when an associated element is inserted into the DOM.
```
```php
Source : <Magento_Ui_module_dir>/view/base/web/js/lib/knockout/bindings/after-render.js
```
```javascript
define([
    'ko',
    '../template/renderer'
], function (ko, renderer) {
    'use strict';

    ko.bindingHandlers.afterRender = {

        /**
         * Binding init callback.
         */
        init: function (element, valueAccessor, allBindings, viewModel) {
            var callback = valueAccessor();

            if (typeof callback === 'function') {
                callback.call(viewModel, element, viewModel);
            }
        }
    };

    renderer.addAttribute('afterRender');
});
```
```javascript
define([
    'ko',
    '../template/renderer'
], function (ko, renderer){
//set value for param. ko is 'ko' , renderer is '../template/renderer' 
}
```

```javascript
'use_strict'; 
//Can not use undeclared variables
```

```javascript
init: function (element){} || function init(element){}
\\The same meaning
```
**HOW TO USE IT**
```php
<div afterRender="function (target, viewModel) {}"></div>
or
//alias : afterRender
<div afterRender="loginFunction"></div> 
<script>
loginFunction : function(){}
</script>
```
### 2.autoselect
**WHAT**
```php
Auto highlights the text when it gets focus
```
```php
Source : <Magento_Ui_module_dir>/view/base/web/js/lib/knockout/bindings/autoselect.js 
```
```javascript
define([
    'ko',
    'jquery',
    '../template/renderer'
], function (ko, $, renderer) {
    'use strict';

    /**
     * 'Focus' event handler.
     *
     * @param {EventObject} e
     */
    function onFocus(e) {
        e.target.select();
    }

    ko.bindingHandlers.autoselect = {

        /**
         * Adds event handler which automatically
         * selects inputs' element text when field gets focused.
         */
        init: function (element, valueAccessor) {
            var enabled = ko.unwrap(valueAccessor());

            if (enabled !== false) {
                $(element).on('focus', onFocus);
            }
        }
    };

    renderer.addAttribute('autoselect');
});
```
**HOW TO USE IT**
```php
// as an attribute
<input type="text" autoselect/>

// in a standard KO form 
<input type="text" data-bind="autoselect: true"/>
```

### 3.bindHtml
**WHAT**
```php
```

**HOW TO USE IT**