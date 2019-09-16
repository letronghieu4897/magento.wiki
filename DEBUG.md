![DEBUG](https://ak0.picdn.net/shutterstock/videos/23914660/thumb/12.jpg)
# DEBUG
### [Go Footer](#footer)
### **[1. Collection dump sql select](#1collection-dump-sql-select)**
### **[2. Collection filter value on column](#2collection-filter-value-on-column)**
### **[3. Add extension Netpower Base to show block/container on inspect](#3add-extension-netpower-base)**
### **[4. getData from Repository class](#4getdata-from-repository-class)**
***

## **1**.Collection dump sql select
### [Go Header](#debug)
```php
1. Use for CollectionFactory value. 

EXAMPLE : collectionFactory $collection;

2. var_dump($collection->getSelect()->__toString()); // dump sql select collection on database. 

3. Copy sql dumped above to run query.

```
## **2**.Collection filter value on column
### [Go Header](#debug)
```php
1. Filter value of collection.

2. $collection->addFieldToFilter('column','value');
```
## **3**.Add extension Netpower Base
### [Go Header](#debug)
```php
1. copy folder Netpower/Base into app/code/

2. php bin/magento setup:upgrade
```

## 4.getData from Repository class
### [Go Header](#debug)
```php
$products = \Magento\Framework\App\ObjectManager::getInstance();

$attribute = $products->get('\Magento\Catalog\Model\Product\Attribute\Repository')->get($attributeCodeItem)->getData();

var_dump($attribute);
```
# Footer
### [Go Header](#debug)