![Front-end](https://frontendmasters.com/books/front-end-handbook/2018/images/spectrum.png)
# Front-end
### [Go Footer](#footer)
- **[1. Override Order Confirmation Email](#1override-order-confirmation-email)**
- **[2. Override block, theme.........](#2override-block-theme)**
- **[3. Create new tab](#3create-new-tab)**
- **[4. Create new CMS page and add css](#4create-new-cms-page-and-add-css)**
- **[5. Add static block into sidebar left](#5add-static-block-into-sidebar-left)**
- **[6. Add static block into a block](#6add-static-block-into-a-block)**
- **[7. Container and Block](#7container-and-block)**
- **[8. Banner and Slider](#8banner-and-slider)**
- **[9. Multiple languages (Translate Languages)](#9multiple-languages)**
- **[10. Fix layout of theme ](#10fix-layout-of-theme)**
- **[11. Get image from Category Image](#11get-image-from-category-image)**
- **[12. Navigation Attribute](#12navigation-attribute)**
- **[13. Add static block into phtml files](#13add-static-block-into-phtml-files)**
- **[14. Preference in di.xml](#14preference-in-dixml)**
- **[15. Virtual Type](#15virtual-type)**
- **[16. Onestep checkout](#16onestep-checkout)**
- **[17. Animation for add to cart](#17animation-for-add-to-cart)**
- **[18. Override JS magento 2](#18override-js-magento-2)**
- **[19. Add script for magento 2](#19add-script-for-magento-2)**
- **[20. Product Detail](#20product-detail)**
- **[21. KnockoutJS](#21knockoutjs)**
- **[22. Template on JS file](#22template-on-js-file)**
- **[23.Override mage/js file](#23-override-mage-js-file)**
- **[24.Override widget js](#24-override-widget-js)**
- **[25.Get price to show on product list](#25-get-price-to-show-on-product-list)**
- **[26.Show original price on product list of configurable product when apply price rule](#26-show-original-price-on-product-list-of-configurable-product-when-apply-price-rule)**
- **[27.Show label sale price on product list of configurable product when apply price rule](#27-show-label-sale-price-on-product-list-of-configurable-product-when-apply-price-rule)**
- **[28.Show label sale price on product detail AMASTY](#28-show-label-sale-price-on-product-detail-amasty)**
- **[29.Add table field with add more field and multiple select on admin](#29-add-table-field-with-add-more-field-and-multiple-select-on-admin)**
- **[30.Add template into html file by knockoutjs](#30-add-template-into-html-file-by-knockoutjs)**
*** 
## 1.Override Order Confirmation Email
### [Go Header](#front-end)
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
### [Go Header](#front-end)
```php
1. Go into file registration.php : -> get name of folder : [Netpower_Ghn]
2. Go to design > frontend > [Vendor] > [Theme] > Create folder with name get from [Netpower_Ghn] [1].
3. Create file name the same with file is overrided [Same path] (from template/...)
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
### [Go Header](#front-end)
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

## 4.Create new CMS page and add css
### [Go Header](#front-end)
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

```txt
4
```
- Create content for CMS Page 
```html

EXAMPLE

<h1 style="color:#4A4A4A;"><strong>DEKK OG FELG GUIDE</strong></h1>
<p style="width: 484px;">Vi vet det kan vær forrvirende å bestille dekk. Her for du forklaringen som kanskje gjør det litt enkeler. Alle dekk står det et noen tall og bokstav kombinasjoner, som sier noe om type, størrelse og kvaliteten på dekket.</p>
<h2 style="color:#4A4A4A;"><strong>205<span style="color: #b4b4b4;">/55 R 16 87V</span> | SLITEBANE</strong></h2>
<p style="width: 484px;">Det første tallet (205) er bredden på dekkets slitebane i millimeter, her 205 mm.</p>
<h2 style="color:#4A4A4A;"><strong><span style="color: #b4b4b4;">205/</span>55 <span style="color: #b4b4b4;">R 16 87V </span>| PROFIL</strong></h2>
<p style="width: 484px;">Dekkets profil sier noe om dekkets høyde i forhold til bredde. 55 betyr at dekkets høyde er 55 prosent av bredden.</p>
<h2 style="color:#4A4A4A;"><strong><span style="color: #b4b4b4;">205/55</span> R <span style="color: #b4b4b4;">16 87V</span> | KONSTRUKSJON</strong></h2>
<p style="width: 484px;">Indikerer konstruksjonsmåte, i dette tilfellet radialdekk. Kan også være D diagonale (gammel måte).</p>
<h2 style="color:#4A4A4A;"><strong><span style="color: #b4b4b4;">205/55 R</span> 16 <span style="color: #b4b4b4;"> 87V</span> | FELG</strong></h2>
<p style="width: 484px;">Felgens størrelse, diameter målt i tommer.</p>
<h2 style="color:#4A4A4A;"><strong><span style="color: #b4b4b4;">205/55 R 16</span> 87<span style="color: #b4b4b4;">V</span> | BELASTNINGSKLASSE</strong></h2>
<p style="width: 484px;">Belastningsklasse, egen tabel som, 87 = 545 kg. <br> <br> ESK: 545 kg x 4 hjul = 2&nbsp;180 kg totalvekt på bil.</p>
<h2 style="color:#4A4A4A;"><strong><span style="color: #b4b4b4;">205/55 R 16 87</span>V<span style="color: #b4b4b4;"></span> | HASTIGHETSKLASSE</strong></h2>
<p>Belastningsklasse, v = 240 km/h <br><br> Q = 160 km/h, <br><br> R = 170 km/h <br><br> S = 180 km/h <br><br> T = 190 km/h <br><br> H = 210 km/h <br><br> V = 240 km/h <br><br> W = 270 km/h <br><br> Y = 300 km/h</p>
```

```txt
5
```
* Code css 
	- Create file scss in folder layout has been already created above. 
```txt
6
```
- Create file custom.scss in folder scss has been already created above. 

```scss 
Import file scss into this file.
//EXAMPLE
//IMPORT SCSS ONLY, NO CSS HERE
@import "scss/helper/variables";
@import "scss/mixins/media";
@import "scss/mixins/css3-mixins";
@import "scss/mixins/custom";

@import "scss/layout/common";
@import "scss/layout/contact";
@import "scss/layout/cart";
@import "scss/layout/checkout";
@import "scss/layout/header";
@import "scss/layout/footer";
@import "scss/layout/home";
@import "scss/layout/category";
@import "scss/layout/new-product-list";
@import "scss/layout/product";
@import "scss/layout/product-list";
@import "scss/layout/login";
@import "scss/layout/register";
@import "scss/layout/blog";
@import "scss/layout/page";
@import "scss/layout/my-profile";
@import "scss/layout/search";
@import "scss/layout/popup";
@import "scss/layout/quick-add-to-cart";
@import "scss/layout/update-cart";
@import "scss/layout/404";

/*
	Example for media mixins:
	@include phone{
		//content goes here
	}

	Example for css3 mixins:
	@include border-radius(2px 3px 4px 5px);
	
*/

```

```txt
7
```
- Next, We look at the gulpfile.js created before. 

## 5.Add static block into sidebar left
### [Go Header](#front-end)
**1** For only one page specific.
```txt
1. Go to Admin site 
2. Content > Pages > [Your Page] > Edit > Design > Layout Update XML
3. Add to Layout Update XML the below code.
```

```xml
<referenceContainer name="sidebar.additional">
     <block class="Magento\Cms\Block\Block" name="[sidebar_left]">
        <arguments>
            <argument name="block_id" xsi:type="string">[sidebar_left]</argument>
        </arguments>
    </block>
</referenceContainer>
```

**2** For all page 
/app/design/frontend/<Vendor>/<theme>/Magento_Cms/layout/cms_page_view.xml
```txt
. ________________________________________________________________________________________
├── app
|	 └── design
|		   └── frontend
|			      └── [Vendor Theme]
|					 	 └── [Source Theme]
|								  └── Magento_Cms
|									   		└── layout
|											 	   └── cms_page_view.xml
. __________________________________________________________________________________________
```
```xml
<?xml version="1.0"?>
<!--
/**
 * Copyright © 2013-2017 Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */
-->
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <body>
        <referenceContainer name="sidebar.additional">
            <block class="Magento\Cms\Block\Block" name="mycustomstaticblock">
                <arguments>
                    <argument name="block_id" xsi:type="string">static_block_id</argument>
                </arguments>
            </block>
        </referenceContainer>
    </body>
</page>
```
## 6.Add static block into a block 
### [Go Header](#front-end)
```txt
1. Select Block you want to add a other block into it.

2. Insert Widget > Choose block you want to insert. 
```

```xml
CODE LOOK LIKE THIS : 

{{widget type="Magento\Cms\Block\Widget\Block" template="widget/static_block/default.phtml" block_id="135" type_name="CMS Static Block"}}
```

## 7.Container and Block 
### [Go Header](#front-end)
```php
1. Container : referenceContainer is call this container, this container will contain all child. After call that , The container will echo all child. If you want to add container or block into this. CODE BELOW

2. Block : Only ready that block, not convert child of block. This is difference between Block and Container. You want to Overwrite Block. Write referenceBlock to overwrite.
```
```xml
1. Check where is the container you want to reference. 

2. Often registration.php to see name of Folder

3. Create a Folder with name you found above

4. And then , create path the same with path of container you want to reference. With same name file.

5. Add code below
```

```xml
<?xml version="1.0"?>
<!--
/**
 * Copyright © 2018 Porto. All rights reserved.
 */
-->
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" layout="2columns-left" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <body>
        <referenceContainer name="page.top">
            <container name="banner-top-container" htmlTag="div" htmlClass="banner-top" before="-">            
                <container name="banner-top-container-inside">
                    <block class="Magento\Cms\Block\Block" name="banner-top">
                        <arguments>
                            <argument name="block_id" xsi:type="string">category_banner_top</argument>
                        </arguments>
                    </block>
                </container>
            </container>
        </referenceContainer>
    </body>
</page>
```
**Explain**
```txt
<container name="banner-top-container" htmlTag="div" htmlClass="banner-top" before="-">  

1. before="-" 					: Insert container on head.
2. before="<container-name>" 	: Insert container on top of this container name.
3. WITH after is opposite.
```
```txt
1. Inspect to check container or block base on command 
```

### getChildBlock 
```xml
<referenceBlock name="parent">
    <Block name="children" class="..." template="..." />
</referenceBlock>

In block "parent" we can call child block by 

$block->getChildHtml('children'); 
   or
$block->getChildBlock('children');
```

## 8.Banner and Slider
### [Go Header](#front-end)
```txt
1. Load or Copy extension : Banner Slider.

2. Create a banner and add banner to slider.

3. Add banner to page.
```

## 9.Multiple languages
### [Go Header](#front-end)
```txt
. ________________________________________________________________________________________
├── app
|	 └── design
|		   └── frontend
|			      └── [Vendor Theme]
|					 	 └── [Source Theme]
|									└── i18n
|										 └── nb_NO.csv 
. __________________________________________________________________________________________
```

```xml
Translate English to Norway languages

"Add to Cart","LEGG I HANDLEKURV"
```

## 10.Fix layout of theme 
### [Go Header](#front-end)
```php
Example in Bridgestone
. ________________________________________________________________________________________
├── app
|	 └── design
|		   └── frontend
|			      └── Smartwave
|					 	 ├── porto
|						 |	   └── pla pla pla
|						 |				 └── category_filter.phtml
|						 └── porto-child 
|							    └── pla pla pla 
|										  └── category_filter.phtml  
. __________________________________________________________________________________________
```
```php 
1. Create a path the same with folder of theme. 
porto : Parent theme.
porto-child : Theme overwrite.

2. Copy file from porto to porto-child 
```

## 11.Get image from Category Image 
### [Go Header](#front-end)
### *NOTE : WRONG WAY
```phtml
<?php
$objectManager = \Magento\Framework\App\ObjectManager::getInstance();
$storeManager = $objectManager->get('\Magento\Store\Model\StoreManagerInterface');
$mediaUrl =$storeManager->getStore()->getBaseUrl(\Magento\Framework\UrlInterface::URL_TYPE_MEDIA);
$category = $objectManager->get('Magento\Framework\Registry')->registry('current_category'); //Get Current Category
?>
<?php if($category): ?>
<?php 
$subcats = $category->getChildrenCategories();
$_helper = $this->helper('Magento\Catalog\Helper\Output');
    if(count($subcats)>0){
?>
<div class="block-category-list">
    <div class="block-head">
        <p> <?= __('FINN DEKK') ?> </p>
    </div>
    <div class="block-title">
        <img src="<?= $mediaUrl ?>catalog/tmp/category/<?= strtolower(preg_replace('/[^A-Za-z0-9\-]/', '', str_replace(" ", "_", $category->getName())));?>.png"/>
        <strong><?php echo $category->getName() ?></strong>
    </div>
    <div class="block-content">
        <ol class="items">
        <?php
        foreach($subcats as $subcat){ 
        ?>
            <li class="item">
                <img src="<?= $mediaUrl ?>catalog/tmp/category/<?= strtolower(preg_replace('/[^A-Za-z0-9\-]/', '', str_replace(" ", "_", $subcat->getName())));?>.png"/>
                <a href="<?php echo $subcat->getUrl() ?>"><?php echo $subcat->getName() ?></a>
            </li>
        <?php
            }
        ?>
        </ol>
    </div>
    <script type="text/javascript">
    require([
        'jquery'
    ], function ($) {
        $("#layered-filter-block").before($(".block.block-category-list"));
    });
    </script>
</div>
<?php
    }
?>
<?php endif; ?>
```

```phtml
GET MEDIA URL to combine with path image in category.

$storeManager = $objectManager->get('\Magento\Store\Model\StoreManagerInterface');
$mediaUrl =$storeManager->getStore()->getBaseUrl(\Magento\Framework\UrlInterface::URL_TYPE_MEDIA);


```

```phtml

$mediaUrl ?>catalog/tmp/category/<?= strtolower(preg_replace('/[^A-Za-z0-9\-]/', '', str_replace(" ", "_", $category->getName())));

1. $mediaUrl : Above 

2. catalog/tmp/category : Folder contain image in admin categories image

3. strtolower : Transfer to lower words 

4. preg_replace : Remove special letters 

5. str_replace : replace any word you need. 

=> Purpose : Replace name of Category to a lower words without space between words. To specific image name. 

YOU WANT TO CHANGE IMAGE IN MENU LEFT SIDEBAR. 
1. Set the name of image with rule : <nameoficon>. 
2. Load it in specific category.
DONE.
```

### RIGHT WAY 
```phtml
<?php
$objectManager = \Magento\Framework\App\ObjectManager::getInstance();
$storeManager = $objectManager->get('\Magento\Store\Model\StoreManagerInterface');
$mediaUrl =$storeManager->getStore()->getBaseUrl(\Magento\Framework\UrlInterface::URL_TYPE_MEDIA);
$category = $objectManager->get('Magento\Framework\Registry')->registry('current_category'); //Get Current Category
?>
<?php if($category): ?>
<?php 
$subcats = $category->getChildrenCategories();
$_helper = $this->helper('Magento\Catalog\Helper\Output');
    if(count($subcats)>0){
?>
<div class="block-category-list">
    <div class="block-head">
        <p> <?= __('FINN DEKK') ?> </p>
    </div>
    <div class="block-title">
        <div class="container-icon-title">
            <img src="<?= $category->getImageUrl();?>"/>
        </div>
        <strong><?php echo $category->getName(); ?></strong>
    </div>
    <div class="block-content">
        <ol class="items">
        <?php
        foreach($subcats as $subcat){ 
            $_category = $objectManager->create('Magento\Catalog\Model\Category')->load($subcat->getId());
            
        ?>
            <li class="item">
                <div class="container-icon-content">
                    <img src="<?= $_category->getImageUrl();?>"/>
                </div>
                <a href="<?php echo $subcat->getUrl() ?>"><?php echo strtoupper($subcat->getName()) ?></a>
            </li>
        <?php
            }
        ?>
        </ol>
    </div>
    <script type="text/javascript">
    require([
        'jquery'
    ], function ($) {
        $("#layered-filter-block").before($(".block.block-category-list"));
    });
    </script>
</div>
<?php
    }
?>
<?php endif; ?>
```

```html
<img src="<?= $category->getImageUrl();?>"/> 

Get image of Category 
```

```php
<?php
        foreach($subcats as $subcat){ 
           ******** $_category = $objectManager->create('Magento\Catalog\Model\Category')->load($subcat->getId()); ********
        ?>
            <li class="item">
                <div class="container-icon-content">
                    <img src="<?= $_category->getImageUrl();?>"/>
                </div>
                <a href="<?php echo $subcat->getUrl() ?>"><?php echo strtoupper($subcat->getName()) ?></a>
            </li>
        <?php
            }
        ?>

GET IMAGE OF CHILD CATEGORY.
```
## 12.Navigation Attribute
### Hiding Attribute in Navigation
```php
- Store > Product > Choose Attribute > Storefront Properties > Use in Layered Navigation -> NO
```

### Find Attribute
```php
- Go to store > F12 > Check attribute =<"attribute-name">

- Copy attribute-name > Go to Admin site > Store > Product > Search Attribute with attribute-name
```

## 13.Add static block into phtml files
### [Go Header](#front-end)
```php
1. Create static block on admin (get Block ID EXAMPLE === block-id)

2. WAY 1 : insert into XML			

3. WAY 2 : create template files
```

### WAY 1
```xml
layout/local.xml
=====================================================================
EXAMPLE : INSERT STATIC BLOCK INSIDE after_body_start
======================================================================
<reference name="after_body_start">
            <block type="cms/block" name="google_tag_block" before="-">
   				 <action method="setBlockId"><block_id>block-id</block_id></action>
			</block> 
</reference>
```

### WAY 2 
```xml 
<reference name="after_body_start">
    <block type="core/template" before="-" template="page/html/google_code.phtml"/>
</reference>
```
```phtml
page/html/google_code.phtml
=========================================================================================================
<?php echo $this->getLayout()->createBlock('cms/block')->setBlockId('block-id')->toHtml() ?>
```

### WAY 3 
```php
1. Create extend layout file
2. Reference container contain Block you want to add Block
3. Add Block (static)
```
```xml
<block class="Magento\Cms\Block\Block" before="<block-name>"> 
	<arguments>
		<argument name="block-id" xsi:type = string>[id-block]</argument>
	</arguments>
</block>
```

## 14.Preference in di.xml
### [Go Header](#front-end)
```xml
<config>
    <preference for = 'Magento\...\UrlInterface' 
                type = 'Magento\...\Url' />
</config>

# When having request to Magento\...\UrlInterface it will be inject into Magento\...\Url
// DEPENDENCE INJECTION
```

## 15.Virtual Type
### [Go Header](#front-end)
```xml
<virtualType name="Netpower\...\className">
    <argument name="valu" type="object">Netpower\...\TEST</argument>
</virtualType>

--- Block Netpower\...\TEST having mission is pass data into valu. [1]

--- In block Netpower\...\className can get value of argument by : getValu(); [2]

[2] get data from [1]. We can call class Netpower\...\className and use valu as real Block class.

```

## 16.Onestep checkout
### [Go Header](#front-end)
```php
Copy extension OnePageCheckout from BLF or Lenspower from Lenspower.
[Need append more information]
```


## 17.Animation for add to cart
### [Go Header](#front-end)
```php
    app/code/Netpower/Lenspower/view/frontend/web/js/catalog-add-to-cart.js
```

## 18.Override JS magento 2
### [Go Header](#front-end)
**Check file requirejs-config.js of file need to override and copy Name or Path to your module in file requirejs-config.js**
```javascript
var config = {
    map: {
        '*': {
            'Magento_Checkout/js/view/summary/abstract-total':'Netpower_Lenspower/js/view/checkout/summary/abstract-total',
            configurableLens: 'Netpower_Lenspower/js/configurable',
            packageLens: 'Netpower_Lenspower/js/package',
            catalogAddToCart : 'Netpower_Lenspower/js/catalog-add-to-cart', 
            // catalogAddToCart is a name of path for catalog-add-to-cart.js in core module
        }
    }
};
```

## 19.Add script for magento 2
### [Go Header](#front-end)
### Example for Scroll header menu mobile LENSPOWER
**1. Create file Magento_Theme/web/js/custom_header_script.js**

**2. Create file Magento_Theme/templates/html/custom_script.phtml**
```php
<script type="text/x-magento-init">
	{
        "*": {   //======================================== APPLY FOR ALL ELEMENT
           "Magento_Theme/js/custom_script": {}
        }.
        ".page-header" : { //======================================== USE FOR $.widget with this.element = .page-header DOM
            "Magento_Theme/js/custom_header_script" : {}
        }
    }
</script>
```
**3. Write JS for custom_header_script.js**
**NOTE : Using Widget.**
```javascript
define([
        "jquery",
        'mage/translate'
    ],
    function ($, $t) {

        'use strict';

        $.widget('mage.headerScroll', { //============================= Declare a widget
            _create: function () {
                var self = this.element;
                var startPos = $(".slider-container.slider-container-homepage").height() - 60;
                if ($(document).width() < 768) {
                    $(".page-header .header.content .logo").append("<a href='javascript:void(0)' id='stickyMenUSearchBut' class='sticky-menu-search-button'></a>");
                    $("#stickyMenUSearchBut").click(function() {
                        $(".page-header .header .block-search").slideToggle(300);
                    });
                }
                $(window).on('scroll', function() {
                    $('#stickyMenUSearchBut').hide();
                    if ($(window).scrollTop() >= startPos) {
                        $("body").addClass("has-sticky-menu");
                        $(".page-header .header .block-search").hide();
                        $('#stickyMenUSearchBut').show();
                    } else {
                        $('#stickyMenUSearchBut').hide();
                        $("body").removeClass("has-sticky-menu");
                        $(".page-header .header .block-search").show();
                    }
                });

            },
        });

        return $.mage.headerScroll //============================= Return widget was declared
    });

```

## 20.Product Detail
### [Go Header](#front-end)

### 1. Price - Tax - Admin config
```php
app/design/frontend/Smartwave/porto_child/Magento_Catalog/templates/product/price/amount/default.phtml
```
```php
<?php
/**
 * Copyright © Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */

// @codingStandardsIgnoreFile

?>

<?php /** @var \Magento\Framework\Pricing\Render\Amount $block */ ?>
<?php /** @var \Magento\Tax\Helper\Data $_taxHelper */ ?>
<?php $_taxHelper = $this->helper('Magento\Tax\Helper\Data'); ?>
<?php
$labelTax = "";

if ($_taxHelper->displayPriceIncludingTax()) {
    $labelTax = strtolower($block->escapeHtml(__('Incl. Tax')));
}

if ($_taxHelper->displayPriceExcludingTax()) {
    $labelTax = strtolower($block->escapeHtml(__('Excl. Tax')));
}

if ($_taxHelper->displayBothPrices()) {
    $labelTax = strtolower($block->escapeHtml(__('Incl. Tax')));
}
?>

<span class="price-container <?= /* @escapeNotVerified */ $block->getAdjustmentCssClasses() ?>"
    <?= $block->getSchema() ? ' itemprop="offers" itemscope itemtype="http://schema.org/Offer"' : '' ?>>
    <div class="adjustment-price">
        <?php if ($block->hasAdjustmentsHtml()): ?>
            <?= $block->getAdjustmentsHtml() ?>
        <?php endif; ?>
    </div>
    <div class="price">
        <?php if ($labelTax): ?>
            <span class="price-label"><?= /* @escapeNotVerified */ $labelTax ?></span>
        <?php endif; ?>
        <span <?php if ($block->getPriceId()): ?> id="<?= /* @escapeNotVerified */ $block->getPriceId() ?>"<?php endif;?>
            <?= ($block->getPriceDisplayLabel()) ? 'data-label="' . $block->getPriceDisplayLabel() . $block->getPriceDisplayInclExclTaxes() . '"' : '' ?>
            data-price-amount="<?= /* @escapeNotVerified */ $block->getDisplayValue() ?>"
            data-price-type="<?= /* @escapeNotVerified */ $block->getPriceType() ?>"
            class="price-wrapper <?= /* @escapeNotVerified */ $block->getPriceWrapperCss() ?>"
        ><?= /* @escapeNotVerified */ $block->formatCurrency($block->getDisplayValue(), (bool)$block->getIncludeContainer()) ?></span>
        <?php if ($block->getSchema()): ?>
            <meta itemprop="price" content="<?= /* @escapeNotVerified */ $block->getDisplayValue() ?>" />
            <meta itemprop="priceCurrency" content="<?= /* @escapeNotVerified */ $block->getDisplayCurrencyCode() ?>" />
        <?php endif; ?>
    </div>
</span>
```

# 21.KnockoutJS
### [Go Header](#front-end)

### 1.Click event - with Jquery
```javascript
/**
 * Copyright 2019 Netpower, Inc. All rights reserved.
 */

/*global define*/
define([
    'jquery',
    'underscore',
    'Magento_Checkout/js/view/shipping',
    'ko',
    'Magento_Checkout/js/model/quote',
    'Magento_Checkout/js/action/select-shipping-method',
    'Magento_Checkout/js/action/set-shipping-information',
    'Magento_Checkout/js/checkout-data',
    'Magento_Checkout/js/action/get-totals',
    'Magento_Checkout/js/model/address-converter',
    'Magento_Customer/js/model/customer',
    'Magento_Checkout/js/action/select-shipping-address',
    'Magento_Customer/js/model/address-list',
    'Netpower_OnePageCheckout/js/model/payment/is-loading',
    'Netpower_OnePageCheckout/js/action/checkout/select-shipping-method'
], function ($,
             _,
             Component,
             ko,
             quote,
             selectShippingMethodAction,
             setShippingInformationAction,
             checkoutData,
             getTotals,
             addressConverter,
             customer,
             selectShippingAddress,
             addressList,
             paymentIsLoading,
             onepageShippingMethod) {
    'use strict';
    var self;
    return Component.extend({
        defaults: {
            template: 'Netpower_OnePageCheckout/checkout/shipping-method'
        },
        isAddressFormVisible: ko.observable(addressList().length === 0),
        visible: ko.observable(true),
        shippingRateGroup: ko.observable(),
        shippingRate: ko.observable(),
        setupListener: function () {
            $('#onepage-checkout-shipping-method-additional-load').on('change', 'input', function () {
                setShippingInformationAction();
            });
        },

        initialize: function () {
            self = this;
            this._super();
        },

        /**
         * Set shipping information handler
         */
        setShippingInformation: function () {
            if (this.isAddressFormVisible()) {
                var shippingAddress,
                    addressData;
                shippingAddress = quote.shippingAddress();
                addressData = addressConverter.formAddressDataToQuoteAddress(
                    this.source.get('shippingAddress')
                );

                for (var field in addressData) {
                    if (addressData.hasOwnProperty(field) &&
                        shippingAddress.hasOwnProperty(field) &&
                        typeof addressData[field] !== 'function' &&
                        _.isEqual(shippingAddress[field], addressData[field])
                    ) {
                        shippingAddress[field] = addressData[field];
                    } else if (typeof addressData[field] !== 'function' && !_.isEqual(shippingAddress[field], addressData[field])) {
                        shippingAddress = addressData;
                        break;
                    }
                }

                if (customer.isLoggedIn()) {
                    shippingAddress.save_in_address_book = this.saveInAddressBook ? 1 : 0;
                }

                selectShippingAddress(shippingAddress);
                if (customer.isLoggedIn()) {
                    checkoutData.setNewCustomerShippingAddress(shippingAddress);
                }

            }

            if (quote.shippingMethod()) {
                paymentIsLoading.isLoading(true);
                return setShippingInformationAction().always(function () {
                    paymentIsLoading.isLoading(false);
                });
            } else {
                return $.Deferred();
            }
        },

        /**
         * @param {Object} shippingMethod
         * @return {Boolean}
         */
        selectShippingMethod: function (shippingMethod) {
            self.setShippingInformation();
            onepageShippingMethod(shippingMethod);
            return true;
        },
// HERE ====================================================================================
        setHeightForShippingMethod:  function() {
            var self = $(this);
            var setHeightElement = $('#checkout-step-shipping_method').find('.np-checkout-shipping-method').first();
            if($(setHeightElement).hasClass('clear-max-height')) {
                $(setHeightElement).removeClass('clear-max-height');
            }
            else {
                $(setHeightElement).addClass('clear-max-height');
            }
        }
    });
});

```
**Using It**
```html
<div data-bind="click: setHeightForShippingMethod" class="read-more-information" id="js-read-more-information">
    <a>
        <span data-bind="i18n: 'More Shipping'"></span>
    </a>
</div>

```

## 22.Template on JS file
### [Go Header](#front-end)

### 1. Button -,+ on checkout (BLF)
```php
app/code/Netpower/OnePageCheckout/view/frontend/web/js/view/checkout/summary/item/details.js
```
```javascript
/**
 * Copyright 2019 Netpower, Inc. All rights reserved.
 */

define(
    [
        'jquery',
        'uiComponent',
        'mage/storage',
        'Magento_Customer/js/customer-data',
        'Magento_Checkout/js/action/get-totals',
        'Magento_Checkout/js/model/totals',
        'Magento_Checkout/js/model/quote',
        'Netpower_OnePageCheckout/js/action/reload-shipping-method',
        'Magento_Checkout/js/action/get-payment-information',
        'Magento_Ui/js/modal/confirm',
        'Magento_Ui/js/modal/alert',
        'mage/translate',
        'Magento_Catalog/js/price-utils'
    ],
    function (
        $,
        Component,
        storage,
        customerData,
        getTotalsAction,
        totals,
        quote,
        reloadShippingMethod,
        getPaymentInformation,
        confirm,
        alertPopup,
        Translate,
        priceUtils
    ) {
        "use strict";
        return Component.extend({


            params: '',
= = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = 
            defaults: {
                template: 'Netpower_OnePageCheckout/checkout/summary/item/details'
            },
= = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = 
            getIndex: function(index) {
                return index + ' ' + $.mage.__(' pcs.');
            },

            getValue: function(quoteItem) {
                return quoteItem.name;
            },

            addQty: function (data) {
                this.updateQty(data.item_id, 'update', data.qty + 1);
            },

            minusQty: function (data) {
                this.updateQty(data.item_id, 'update', data.qty - 1);
            },

            updateNewQty: function (data) {
                this.updateQty(data.item_id, 'update', data.qty);
            },
            
            deleteItem: function (data) {
                var self = this;
                confirm({
                    content: $.mage.__('Do you want to remove the item from cart?'),
                    actions: {
                        confirm: function () {
                            self.updateQty(data.item_id, 'delete', '');
                        },
                        always: function (event) {
                            event.stopImmediatePropagation();
                        }
                    }
                });

            },

            showOverlay: function () {
                $('body').trigger('processStart');
            },

            hideOverlay: function () {
                $('body').trigger('processStop');
            },

            showPaymentOverlay: function () {
                $('#control_overlay_payment').show();
                $('#ajax-payment').show();
            },

            hidePaymentOverlay: function () {
                $('#control_overlay_payment').hide();
                $('#ajax-payment').hide();
            },

            updateTotal: function(point) {
                var listReward = {
                    '0': 'rewardpoint-earning',
                    '1': 'rewardpoint-spending',
                    '2': 'rewardpoint-use_point'
                };
                totals.isLoading(true);
                $.ajax({
                    url: rewardpointConfig.urlUpdateTotal,
                    type: 'POST',
                    data: {'reward_sales_rule': 'rate', 'reward_sales_point': point},
                    complete: function (data) {
                        var arrDataReward = $.map($.parseJSON(data.responseText), function (value, index) {
                            return [value];
                        });
                        $.dataReward = arrDataReward;
                        var deferred = $.Deferred();
                        getPaymentInformation(deferred);
                        $.when(deferred).done(function () {
                            $.each(listReward, function (key, val) {
                                $('tr.' + val).show();
                                $('tr.' + val + ' td.amount span').text($.dataReward[key]);
                            })
                            totals.isLoading(false);
                        });
                    },
                });
            },

            updateQty: function (itemId, type, qty) {
                var params = {
                    itemId: itemId,
                    qty: qty,
                    updateType: type
                };
                var self = this;
                this.showOverlay();
                storage.post(
                    'onestepcheckout/quote/update',
                    JSON.stringify(params),
                    false
                ).done(
                    function (result) {
                        var miniCart = $('[data-block="minicart"]');
                        miniCart.trigger('contentLoading');
                        customerData.reload('cart', true);
                        miniCart.trigger('contentUpdated');
                    }
                ).fail(
                    function (result) {

                    }
                ).always(
                    function (result) {
                        if (result.error) {
                            alertPopup({
                                content: Translate(result.error),
                                autoOpen: true,
                                clickableOverlay: true,
                                focus: "",
                                actions: {
                                    always: function(){

                                    }
                                }
                            });
                        }

                        if(result.cartEmpty || result.is_virtual){
                            window.location.reload();
                        }else{
                            if (result.rewardpointsEarning) {
                                $('tr.rewardpoint-earning td.amount span').text(result.rewardpointsEarning);
                            }
                            if (result.rewardpointsSpending) {
                                $('tr.rewardpoint-spending td.amount span').text(result.rewardpointsSpending);
                            }
                            if (result.rewardpointsUsePoint) {
                                $('tr.rewardpoint-use_point td.amount span').text(result.rewardpointsUsePoint);
                            }
                            if (result.affiliateDiscount) {
                                $('tr td.amount span').each(function () {
                                    if ($(this).data('th') == Translate('Affiliateplus Discount')) {
                                        if (result.affiliateDiscount) {
                                            $(this).text(priceUtils.formatPrice(result.affiliateDiscount, quote.getPriceFormat()));
                                            $(this).show();
                                        } else {
                                            $(this).hide();
                                        }

                                    }
                                })
                            }
                            if (result.getRulesJson && window.checkoutConfig.isCustomerLoggedIn) {
                                var rewardSliderRules = $.parseJSON(result.getRulesJson).rate;
                                var $range = $("#range_reward_point");
                                var rewardpointConfig = result;
                                rewardpointConfig.checkMaxpoint = parseInt(rewardpointConfig.checkMaxpoint);
                                if(rewardpointConfig.checkMaxpoint){
                                    self.updateTotal(rewardSliderRules.sliderOption.maxPoints);
                                    $('#reward_sales_point').val(rewardSliderRules.sliderOption.maxPoints);
                                }
                                var slider = $range.data("ionRangeSlider");
                                slider.update({
                                    grid:true,
                                    grid_num:((rewardSliderRules.sliderOption.maxPoints<4)?rewardSliderRules.sliderOption.maxPoints:4),
                                    min:rewardSliderRules.sliderOption.minPoints,
                                    max:rewardSliderRules.sliderOption.maxPoints,
                                    step:rewardSliderRules.sliderOption.pointStep,
                                    from:((rewardpointConfig.checkMaxpoint)?rewardSliderRules.sliderOption.maxPoints:rewardpointConfig.usePoint),
                                    onUpdate: function (data) {
                                        if(rewardSliderRules.sliderOption.maxPoints == data.from){
                                            $('#reward_max_points_used').attr('checked','checked');
                                        }else{
                                            $('#reward_max_points_used').removeAttr('checked');
                                        }
                                        $("#reward_sales_point").val(data.from);
                                        self.updateTotal(data.from);
                                    }
                                });
                            }
                            reloadShippingMethod();
                            getPaymentInformation().done(function () {
                                self.hideOverlay();
                            });
                        }

                    }
                );
            }
        });
    }
);

```
**Template file**
```php
app/code/Netpower/OnePageCheckout/view/frontend/web/template/checkout/summary/item/details.html
```
```html
<!--
/**
 * Copyright 2019 Netpower, Inc. All rights reserved.
 */
-->

<div class="before_details">
    <!-- ko foreach: getRegion('before_details') -->
        <!-- ko template: getTemplate() --><!-- /ko -->
    <!-- /ko -->
</div>
<div class="product-item-details">
    <!-- ko foreach: getRegion('top_details') -->
    <!-- ko template: getTemplate() --><!-- /ko -->
    <!-- /ko -->

    <div class="product-item-inner">
        <div class="product-item-name" data-bind="text: $parent.name"></div>
    </div>

    <!-- ko foreach: getRegion('additional_details') -->
    <!-- ko template: getTemplate() --><!-- /ko -->
    <!-- /ko -->

    <!-- ko if: (JSON.parse($parent.options).length > 0)-->
    <div class="product options" data-bind="mageInit: {'collapsible':{'openedState': 'active'}}">
        <span data-role="title" class="toggle"><!-- ko i18n: 'View Details' --><!-- /ko --></span>
        <div data-role="content" class="content">
            <strong class="subtitle"><!-- ko i18n: 'Options Details' --><!-- /ko --></strong>
            <div class="item-options">
                <!--ko foreach: JSON.parse($parent.options)-->
                <dl>
                    <dt class="label" data-bind="text: label"></dt>
                    <!-- ko if: ($data.full_view)-->
                    <dd class="values" data-bind="html: full_view"></dd>
                    <!-- /ko -->
                    <!-- ko ifnot: ($data.full_view)-->
                    <dd class="values" data-bind="html: value"></dd>
                    <!-- /ko -->
                </dl>
                <!-- /ko -->
            </div>
        </div>
    </div>
    <!-- /ko -->

    <!-- ko foreach: getRegion('bottom_details') -->
    <!-- ko template: getTemplate() --><!-- /ko -->
    <!-- /ko -->

</div>

<div class="details-qty">
    <div class="product-item-head">
        <span data-bind="i18n: 'Number of packages'"></span>
    </div>
    <div class="box-qty">
= = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = 
        <!--<select name="qty" data-bind="value: $parent.qty, event :{change: function(){updateNewQty($parent)}}, foreach: new Array(30)">-->
            <!--<option data-bind="text: $parent.getIndex($index()+1), value: $index()+1"></option>-->
        <!--</select>-->
        <div data-change-type="minus" class="osc-minus" data-bind="click: function(){minusQty($parent)}">-</div>
        <input class="qty qty-item-display" data-bind="value: $parent.qty, event :{change: function(){updateNewQty($parent)}}">
        <div data-change-type="add" class="osc-add" data-bind="click: function(){addQty($parent)}">+</div>
    </div>
</div>
= = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = 
<div class="after_details">
    <!-- ko foreach: getRegion('after_details') -->
        <!-- ko template: getTemplate() --><!-- /ko -->
    <!-- /ko -->
</div>

<div class="osc-delete" data-bind="click: function(){deleteItem($parent)}">
    <span data-bind="i18n: 'Delete'"></span>
</div>
```

## 23. Override mage js file
### [Go Header](#front-end)
```php
- Need override on theme (Not override on module)

- /<Vendor>/<THEME>...
```

## 24. Override widget js
### [Go Header](#front-end)
```php
1. Declare on require-js

2. create js file same path on require
```
```javascript
EXAMPLE

define([
'jquery'
], function($){
  'use strict';
  return function () {
     $.widget('mage.validation', $.mage.validation, {
       _listenFormValidate: function() {
          this.element.on('invalid-form.validate', this.listenFormValidateHandler);
       }
     });
     return $.mage.validation;
   };
});
```

## 25. Get price to show on product list
### [Go Header](#front-end)
```php
<?php
/**
* Copyright © Magento, Inc. All rights reserved.
* See COPYING.txt for license details.
*/

// @codingStandardsIgnoreFile

?>

<?php
/** @var \Magento\Catalog\Pricing\Render\FinalPriceBox $block */

/** ex: \Magento\Catalog\Pricing\Price\RegularPrice */
/** @var \Magento\Framework\Pricing\Price\PriceInterface $priceModel */
$priceModel = $block->getPriceType('regular_price');
$productId = $block->getSaleableItem()->getId();
$objectManager = \Magento\Framework\App\ObjectManager::getInstance();

//Load product by product id
$_product = $objectManager->create('Magento\Catalog\Model\Product')->load($productId);

/** ex: \Magento\Catalog\Pricing\Price\FinalPrice */
/** @var \Magento\Framework\Pricing\Price\PriceInterface $finalPriceModel */
$finalPriceModel = $block->getPriceType('final_price');
$idSuffix = $block->getIdSuffix() ? $block->getIdSuffix() : '';
$schema = ($block->getZone() == 'item_view') ? true : false;
==================== HERE ===============================================================
//var_dump($finalPriceModel->getAmount()->getValue());
//var_dump($priceModel->getAmount()->getValue());
//var_dump($this->helper('\Magento\Catalog\Helper\Data')->getTaxPrice($_product, $finalPriceModel->getAmount()->getValue()));
//var_dump($this->helper('\Magento\Catalog\Helper\Data')->getTaxPrice($_product, $priceModel->getAmount()->getValue()));
====================================================================================
?>
<?php if ($block->hasSpecialPrice()): ?>

   <span class="special-price">
       <?php /* @escapeNotVerified */ echo $block->renderAmount($finalPriceModel->getAmount(), [
           'display_label'     => __('Special Price'),
           'price_id'          => $block->getPriceId('product-price-' . $idSuffix),
           'price_type'        => 'finalPrice',
           'include_container' => true,
           'schema' => $schema
       ]); ?>
       <span class="old-price">
           <?php /* @escapeNotVerified */ echo $block->renderAmount($priceModel->getAmount(), [
               'display_label'     => __('Regular Price'),
               'price_id'          => $block->getPriceId('old-price-' . $idSuffix),
               'price_type'        => 'oldPrice',
               'include_container' => true,
               'skip_adjustments'  => true
           ]); ?>
       </span>
   </span>


<?php else: ?>
   <?php /* @escapeNotVerified */ echo $block->renderAmount($finalPriceModel->getAmount(), [
       'price_id'          => $block->getPriceId('product-price-' . $idSuffix),
       'price_type'        => 'finalPrice',
       'include_container' => true,
       'schema' => $schema
   ]); ?>
<?php endif; ?>

<?php if ($block->showMinimalPrice()): ?>
   <?php if ($block->getUseLinkForAsLowAs()):?>
       <a href="<?= /* @escapeNotVerified */ $block->getSaleableItem()->getProductUrl() ?>" class="minimal-price-link">
           <?= /* @escapeNotVerified */ $block->renderAmountMinimal() ?>
       </a>
   <?php else:?>
       <span class="minimal-price-link">
           <?= /* @escapeNotVerified */ $block->renderAmountMinimal() ?>
       </span>
   <?php endif?>
<?php endif; ?>
```

## 26. Show original price on product list of configurable product when apply price rule
### [Go Header](#front-end)
```phtml
Magento_ConfigurableProduct/templates/product/price/final_price.phtml 

<?php
/**
 * Copyright © Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */

// @codingStandardsIgnoreFile

?>

<?php
/** @var \Magento\ConfigurableProduct\Pricing\Render\FinalPriceBox$block */

/** @var \Magento\Framework\Pricing\Price\PriceInterface $priceModel */
$priceModel = $block->getPriceType('regular_price');

/** @var \Magento\Framework\Pricing\Price\PriceInterface $finalPriceModel */
$finalPriceModel = $block->getPriceType('final_price');
$idSuffix = $block->getIdSuffix() ? $block->getIdSuffix() : '';
$schema = ($block->getZone() == 'item_view') ? true : false;
?>
<span class="normal-price">
    <?php
    $arguments = [
        'display_label' => __('As low as'),
        'price_id' => $block->getPriceId('product-price-' . $idSuffix),
        'price_type' => 'finalPrice',
        'include_container' => true,
        'schema' => $schema,
    ];
    /* @noEscape */ echo $block->renderAmount($finalPriceModel->getAmount(), $arguments);
    ?>
</span>

= = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = 
<?php if ($block->hasSpecialPrice()): ?>
    <span class="old-price sly-old-price no-display">
        <?php /* @escapeNotVerified */ echo $block->renderAmount($priceModel->getAmount(), [
            'display_label'     => __('Regular Price'),
            'price_id'          => $block->getPriceId('old-price-' . $idSuffix),
            'price_type'        => 'oldPrice',
            'include_container' => true,
            'skip_adjustments'  => true
        ]); ?>
    </span>
<?php endif; ?>
= = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = 

<?php if ($block->showMinimalPrice()): ?>
    <?php if ($block->getUseLinkForAsLowAs()):?>
        <a href="<?= /* @escapeNotVerified */ $block->getSaleableItem()->getProductUrl() ?>" class="minimal-price-link">
            <?= /* @escapeNotVerified */ $block->renderAmountMinimal() ?>
        </a>
    <?php else:?>
        <span class="minimal-price-link">
            <?= /* @escapeNotVerified */ $block->renderAmountMinimal() ?>
        </span>
    <?php endif?>
<?php endif; ?>

```

## 27. Show label sale price on product list of configurable product when apply price rule
### [Go Header](#front-end)
```phtml
<?php
/**
 * Copyright © Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */

// @codingStandardsIgnoreFile

?>

<?php
$productId = $block->getSaleableItem()->getId();
/** @var \Magento\ConfigurableProduct\Pricing\Render\FinalPriceBox$block */

/** @var \Magento\Framework\Pricing\Price\PriceInterface $priceModel */
$priceModel = $block->getPriceType('regular_price');

/** @var \Magento\Framework\Pricing\Price\PriceInterface $finalPriceModel */
$finalPriceModel = $block->getPriceType('final_price');
$idSuffix = $block->getIdSuffix() ? $block->getIdSuffix() : '';
$schema = ($block->getZone() == 'item_view') ? true : false;
?>
<span class="normal-price">
    <?php
    $arguments = [
        'display_label' => __('As low as'),
        'price_id' => $block->getPriceId('product-price-' . $idSuffix),
        'price_type' => 'finalPrice',
        'include_container' => true,
        'schema' => $schema,
    ];
    /* @noEscape */ echo $block->renderAmount($finalPriceModel->getAmount(), $arguments);
    ?>
</span>

= = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = 
<?php if ($block->hasSpecialPrice()): ?>
    <?php
       $finalPriceSales = $finalPriceModel->getAmount()->getValue();
       $originalPriceSales = $priceModel->getAmount()->getValue();
       $salePricesRule = (100 - round(($finalPriceSales/$originalPriceSales)*100));
       echo $product_labels = '<div class="product-labels configurable price-rule js-configurable-price-rule-label-'.$productId.'" ><div class="product-label sale-label">'.'-'.$salePricesRule.'%'.'</div></div>';

   ?>
= = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = = 
    <span class="old-price sly-old-price no-display">
        <?php /* @escapeNotVerified */ echo $block->renderAmount($priceModel->getAmount(), [
            'display_label'     => __('Regular Price'),
            'price_id'          => $block->getPriceId('old-price-' . $idSuffix),
            'price_type'        => 'oldPrice',
            'include_container' => true,
            'skip_adjustments'  => true
        ]); ?>
    </span>
<?php endif; ?>

<?php if ($block->showMinimalPrice()): ?>
    <?php if ($block->getUseLinkForAsLowAs()):?>
        <a href="<?= /* @escapeNotVerified */ $block->getSaleableItem()->getProductUrl() ?>" class="minimal-price-link">
            <?= /* @escapeNotVerified */ $block->renderAmountMinimal() ?>
        </a>
    <?php else:?>
        <span class="minimal-price-link">
            <?= /* @escapeNotVerified */ $block->renderAmountMinimal() ?>
        </span>
    <?php endif?>
<?php endif; ?>


<script type="text/javascript">
    require(['jquery'],
        function($) {
            var configurableProductSalePriceLabel = ".js-configurable-price-rule-label-" + "<?php echo $productId ?>";
            var $productItemDetail = $(configurableProductSalePriceLabel).parent().parent();
            var $productItemPhoto = $productItemDetail.siblings('.product-item-photo');
            var $productLabelContainer = $productItemPhoto.children('.product-labels');
            console.log($productLabelContainer.children('.product-label').hasClass('new-label'));
            if($productLabelContainer.children('.product-label').hasClass('new-label')) {
                $productLabelContainer.addClass("new-label-active");
            }
        })
</script>
```

## 28. Show label sale price on product detail AMASTY
### [Go Header](#front-end)
```php
INSTALL EXTENSION AMASTY PRODUCT LABEL
```
## 29. Add table field with add more field and multiple select on admin
### [Go Header](#front-end)
**Example on BLF for shipping methods**
```php
app/code/Netpower/Blf/etc/adminhtml/system.xml
```
```xml
<?xml version="1.0" ?>
<!--
/**
 * Copyright 2019 Netpower, Inc. All rights reserved.
 */
-->

<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Config:etc/system_file.xsd">
    <system>
        <tab id="netpower" sortOrder="0" translate="label">
            <label>Netpower</label>
        </tab>
        <section id="blf" showInDefault="1" showInStore="1" showInWebsite="1" sortOrder="1"
                 translate="label">
            <label>Blf</label>
            <resource>Netpower_Blf::config_netpower_settings</resource>
            <tab>netpower</tab>
            <group id="shipping" showInDefault="1" showInStore="1" showInWebsite="1" sortOrder="10" translate="label">
                <label>Shipping</label>
                <field id="shipping_methods_custom_text" translate="label" sortOrder="10" showInDefault="1" showInWebsite="1"
                       showInStore="1">
                    <label>Shipping method and custom text</label>
                    <frontend_model>Netpower\Blf\Block\Adminhtml\System\Config\ShippingMethodTextCustom</frontend_model>
                    <backend_model>Magento\Config\Model\Config\Backend\Serialized\ArraySerialized</backend_model>
                </field>
            </group>
        </section>
    </system>
</config>
```
******
```php
app/code/Netpower/Blf/Block/Adminhtml/System/Config/ShippingMethodTextCustom.php
```
```php
<?php
/**
 *  Copyright 2019 Netpower. All rights reserved.
 */

namespace Netpower\Blf\Block\Adminhtml\System\Config;

use Magento\Config\Block\System\Config\Form\Field\FieldArray\AbstractFieldArray;

/**
 * Class TopAttributes
 * @package Netpower\Lenspower\Block\Adminhtml\System\Config
 */
class ShippingMethodTextCustom extends AbstractFieldArray
{
    protected $_itemRenderer;
    protected $_itemRendererDefault;

    /**
     * @var bool
     */
    protected $_addAfter = TRUE;

    /**
     * @var
     */
    protected $_addButtonLabel;

    /**
     * Prepare to render the columns
     */
    protected function _prepareToRender()
    {
        $this->addColumn(
            'shipping_id',
            [
                'label' => __('Shipping methods'),
                'renderer' => $this->_getShippingMethodRenderer()
            ]
        );

        $this->addColumn(
            'attribute_label',
            ['label' => __('Description')]
        );

        $this->_addAfter = FALSE;
        $this->_addButtonLabel = __('Add');
    }

    /**\
     * @return template
     */
    protected function _getShippingMethodRenderer() {
        if (!$this->_itemRenderer) {
            $this->_itemRenderer = $this->getLayout()->createBlock(
                \Netpower\Blf\Block\Adminhtml\System\Config\Form\Field\shippingMethodsActive::class,
                '',
                [
                    'data' => ['is_render_to_js_template' => true]
                ]
            );
        }
        return $this->_itemRenderer;
    }

    /**\
     * @param \Magento\Framework\DataObject $row
     * @throws \Magento\Framework\Exception\LocalizedException
     */
    protected function _prepareArrayRow(\Magento\Framework\DataObject $row)
    {
        $options = [];

        if ($row->getData('shipping_id')) {
            $options['option_' . $this->_getShippingMethodRenderer()->calcOptionHash($row->getData('shipping_id'))] = 'selected="selected"';
        }
        $row->setData('option_extra_attrs', $options);
    }
}
```
******
```php
app/code/Netpower/Blf/Block/Adminhtml/System/Config/Form/Field/shippingMethodsActive.php
```
```php
<?php
/**
 *  Copyright 2019 Netpower. All rights reserved.
 */

namespace Netpower\Blf\Block\Adminhtml\System\Config\Form\Field;

/**
 * Class Attributes
 * @package Netpower\Lenspower\Block\Adminhtml\System\Config\Form\Field
 */
class shippingMethodsActive extends \Magento\Framework\View\Element\Html\Select
{
    /**
     * @var \Magento\Catalog\Model\ResourceModel\Product\Attribute\CollectionFactory
     */
    protected $collectionFactory;

    /**
     * Attributes constructor.
     * @param \Magento\Framework\View\Element\Context $context
     * @param \Magento\Catalog\Model\ResourceModel\Product\Attribute\CollectionFactory $collectionFactory
     * @param array $data
     */
    public function __construct(
        \Magento\Framework\View\Element\Context $context,
        array $data = []
    )
    {
        parent::__construct(
            $context,
            $data
        );
    }

    /**
     * @return string
     */
    public function _toHtml()
    {
        $objectManager = \Magento\Framework\App\ObjectManager::getInstance();

        $store = $objectManager->create('\Magento\Store\Model\StoreManagerInterface')->getStore();

        /*
         * Code to get list of active shipping methods
         */
        $activeCarriers = $objectManager->create('\Magento\Shipping\Model\Config')->getActiveCarriers($store);
        $shippingMethodsArray = array();
        foreach ($activeCarriers as $shippingCode => $shippingModel) {
//            $shippingTitle = $objectManager->create('\Magento\Framework\App\Config\ScopeConfigInterface')->getValue('carriers/' . $shippingCode . '/title');
            $shippingName = $objectManager->create('\Magento\Framework\App\Config\ScopeConfigInterface')->getValue('carriers/' . $shippingCode . '/name');
            $shippingMethodsArray[$shippingCode] = array(
                'label' => $shippingName,
                'value' => $shippingCode
            );
            $this->addOption($shippingCode,  $shippingName);
        }
        return parent::_toHtml();
    }

    /**
     * @param $value
     * @return mixed
     */
    public function setInputName($value)
    {
        return $this->setName($value);
    }
}
```
## 30. Add template into html file by knockoutjs
### [Go Header](#front-end)
**EXAMPLE OF BLF with Front-end 29. and Back-end 28**

```php
app/code/Netpower/OnePageCheckout/view/frontend/web/template/checkout/shipping-method.html
```
```html
 <div class="custom-description-shipping-method">
      <!-- ko foreach: $parent.getRegion('custom-description-shipping-method') -->
      <!-- ko template: getTemplate() --><!-- /ko -->
      <!-- /ko -->
 </div>
```
******
```php
app/code/Netpower/OnePageCheckout/view/frontend/layout/checkout_onepage_index.xml
```
```php
<item name="shippingAddress" xsi:type="array">
   <item name="children" xsi:type="array">
   ... 
   <item name="custom-description-shipping-method" xsi:type="array">
      <item name="component" xsi:type="string">Netpower_OnePageCheckout/js/view/checkout/shipping-method-custom-description</item>
      <item name="displayArea" xsi:type="string">custom-description-shipping-method</item>
    </item>
</item>

component   : file script contain define template file html 
displayArea : Area to display template
```
******
```php
app/code/Netpower/OnePageCheckout/view/frontend/web/js/view/checkout/shipping-method-custom-description.js
```
```javascript
/**
 * Copyright 2019 Netpower, Inc. All rights reserved.
 */

/*global define*/
define([
    'jquery',
    'underscore',
    'uiComponent',
    'ko',

], function ($,
             _,
             Component,
             ko,
             ) {
    'use strict';
    var self;
    return Component.extend({
        defaults: {
            template: 'Netpower_OnePageCheckout/checkout/shipping/shipping-method-custom-description'
        },
        isAddressFormVisible: ko.observable(addressList().length === 0),
        visible: ko.observable(true),
        shippingRateGroup: ko.observable(),
        shippingRate: ko.observable(),

        initialize: function () {
            self = this;
            this._super();
        },

        getCustomDescription: function(shippingCode) {
            console.log(shippingCode);
            // var shippingCustom = window.checkoutConfig.shipping.shippingMethodsCustomDescription;
            // return shippingCustom[shippingCode];
        }
    });
});
```
******
```php
app/code/Netpower/OnePageCheckout/view/frontend/web/template/checkout/shipping/shipping-method-custom-description.html
```
```html
<div class="">
    <p data-bind="text: getCustomDescription(getMethod())"></p>
</div>
```
# Footer
### [Go Header](#front-end)