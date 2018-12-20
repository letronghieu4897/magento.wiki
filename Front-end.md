![Front-end](https://varianto25.com/assets/img/wallpapers/front-end/social.jpg)
# Front-end
- **1**. Override Order Confirmation Email
- **2**. Override block, theme.........
- **3**. Create new tab
- **4**. Create new CMS page and add Css

*** 
## 1.Override Order Confirmation Email
```txt
Marketing > Email Template > Add New Template > Choose New Order > Load
```
```bash
$ OVERRIDE ORDER CONFIRMATION EMAIL
. ________________________________________________________________________________________
├── design
│     └── frontend
|	     └── [Vendor]
|		     └── [Extention]
|			      └── Magento_Sales
|					 └── templates
|						 └── email
|							└── items
|							      └── order
|								     └── default.phtml
. _________________________________________________________________________________________
```
```txt 
Go to registration.php 
\vendor\magento\module-sales\registration.php
```
```php
<?php
/**
 * Copyright © Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */

\Magento\Framework\Component\ComponentRegistrar::register(
    \Magento\Framework\Component\ComponentRegistrar::MODULE,
    'Magento_Sales',
    __DIR__
);

```
```txt
Create folder in 

├── design
│     └── frontend
|	     └── [Vendor]
|		     └── [Extention]

With name is Magento_Sales : get from registration.php

Then create path source same path into file default.phtml [Look at Tree]
```
## 2.Override block, theme.........
```php
1. Go into file registration.php : -> get name of folder : [Netpower_Ghn]
2. Go to design > frontend > [Vendor] > [Theme] > Create folder with name get from [1].
3. Create file name the same with file is overrided [Same path]
```

```xml
Block 
<?xml version="1.0"?>
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <update handle="review_product_form_component"/>
    <body>
        <referenceBlock name="product.info.details">
            <referenceBlock name="reviews.tab" remove="true"/>
             <block class="Magento\Review\Block\Product\Review" name="trustpilot.review.tab" template="Trustpilot_Reviews::review.phtml" />
        </referenceBlock>
    </body>
</page>


1. referenceBlock : Only need the name. [Or referenceContainer]
2. Only reference container contain the block we want to override. 
```
## 3.Create new tab 
```xml
<Example> Review Product </Example>
. ___________________________________________
├── [Vendor]_[Extention]
│            ├── layout
|	     │     └── catalog_product_view.xml
|	     └── templates 
|		   └── review.phtml
. ____________________________________________

<1> Create theme </1>
<2> Create file same name in Core : catelog_product_view.xml</2>
<3> Create new block </3>
<4> Create template file : templates > review.phtml
```
```xml
catalog_product_view.xml

<?xml version="1.0"?>
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <body>
        <referenceBlock name="product.info.details">
            <referenceBlock name="reviews.tab" remove="true"/>
            <block class="Magento\Catalog\Block\Product\View" name="trustpilot.review.tab" as="trustpilot.reviews" template="Trustpilot_Reviews::review.phtml" group="detailed_info">
            	<arguments>
            		<argument translate="true" name="title" xsi:type="string">Review</argument>
            	</arguments>
            </block>
        </referenceBlock>
    </body>
</page>
```
```php
$block : this variable use as Class in block declare above. [Magento\Catalog\Block\Product\View] 

We can you $block as View. 
```

## 4. Create new CMS page and add 
```txt
1
```
- Create forlder follow below tree
```txt
. ________________________________________________________________________________________
├── app
│     └── code
|	     └── design
|		     └── frontend
|			      └── [Vendor Theme]
|					 	└── [Source Theme]
|								  └── web 
|									   └── scss
|											 ├── helper
|											 ├── layout
|											 └── mixins
. __________________________________________________________________________________________
```
```txt
2
```
- Create gulpfile.js in root folder
```javascript
var gulp = require('gulp');
var sass = require('gulp-sass');
var livereload = require('gulp-livereload');
//var sourcemaps = require('gulp-sourcemaps');

gulp.task('sass-porto_child', function(){
  return gulp.src('app/design/frontend/Smartwave/porto_child/web/css/custom.scss')
  	//.pipe(sourcemaps.init())
    .pipe(sass({outputStyle: 'compressed'})) //expanded, nested, compact, compressed
  	//.pipe(sourcemaps.write())
    .pipe(livereload())
    .pipe(gulp.dest('app/design/frontend/Smartwave/porto_child/web/css/'))
    .pipe(gulp.dest('pub/static/frontend/Smartwave/porto_child/nb_NO/css/'));
});

gulp.task('watch', function(){
    livereload.listen();
	  gulp.watch('app/design/frontend/Smartwave/porto_child/web/css/scss/**/*', ['sass-porto_child']);   
});
```
- Change name folder in above file
```txt
3
```
- Create new file package.json
- Copy package.json.sample -> package.json
- Run sudo npm install

