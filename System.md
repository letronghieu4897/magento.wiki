![System](https://atlassianblog.wpengine.com/wp-content/uploads/2018/04/welcome-to-stride-7.png)
# System
### [Go Footer](#footer)

- **[1.Set mode](#1-set-mode)**
- **[2.Clear cache](#2-clear-cache)**
- **[3.Indexer](#3-indexer)**
- **[4.Log](#4-log)**
- **[5.Migrate M1 to M2](#5-migrate-m1-to-m2)** 
***

## 1. Set mode 
### [Go Header](#system)
```sh

$ php bin/magento deploy:mode:show

$ php bin/magento deploy:mode:set developer

$ php bin/magento deploy:mode:set production

``` 

## 2. Clear cache
### [Go Header](#system)
```sh

$ php bin/magento cache:status

$ php bin/magento cache:clean

$ php bin/magento cache:flush

$ php bin/magento cache:disable CACHE_TYPE

$ php bin/magento cache:enable CACHE_TYPE

``` 

## 3. Indexer
### [Go Header](#system)
```sh

$ php bin/magento indexer:info

$ php bin/magento indexer:status [indexer]

$ php bin/magento indexer:reindex [indexer]

``` 

## 4. Log 
### [Go Header](#system)
```php
$writer = new \Zend\Log\Writer\Stream(BP . '/var/log/test.log');
$logger = new \Zend\Log\Logger();
$logger->addWriter($writer);
$logger->info('Your text message');
$logger->info($e->getMessage());
```

```php

$class = get_class($value);
$type = gettype($value);
$print = print_r($value);

$logger->info($class);
$logger->info($type);
$logger->info($print);

```
## 5. Migrate M1 to M2 
LINK WIKI : https://netpower.atlassian.net/wiki/spaces/M2/pages/109608961/Migrations
### [Go Header](#system)
```php
1. Install Migrate tool of Magento
```
LINK DOWNLOAD: https://devdocs.magento.com/guides/v2.3/migration/migration-tool-install.html

```php
2. Check version of Magento 1. Choose exactly version folder on vender/magento/data-migration-tool/etc/opensource-to-opensource/
```
```php
3. cp folder found above to your extension /etc : Example Netpower/Base/etc
```
```php
4. cp settings.xml, class-map.xml to folder in STEP 3
```
```php
5. Edit file config.xml on above folder
```
```xml
    <source>
        <database host="192.168.181.40" name="Magento_1" user="" password="" />
    </source>

    <destination>
        <database host="192.168.181.40" name="Magento_2" user="" password="" />
    </destination>

    <options>
       <map_file>../../../app/code/Netpower/Base/etc/migrate/1.9.2.3/map.xml</map_file> //EXAMPLE LINK FILE
       <settings_map_file>../../../app/code/Netpower/Base/etc/migrate/settings.xml</settings_map_file>
       <class_map>../../../app/code/Netpower/Base/etc/migrate/class-map.xml</class_map>
       <crypt_key> ... crypt key of magento 1 </crypt_key>
    </options>
```
```php
6. Add information error to map.xml to fix
```
```xml
--- ignore document (table) does'nt exist on M1 (exist on M2) => inside source tag
<source>
     ... (example)
    <ignore>
        <document>googleshopping_attributes</document>
     </ignore>
</source>

--- ignore document (table) does'nt exist on M2 (exist on M1) => inside destination tag
<destination>
    ... (example)
     <ignore>
         <document>catalog_product_index_price*</document>
     </ignore>
</destination>

--- COMMON : Define exactly tag error. And put them into right place. 
 + field      :  ignore field
 + document   :  ignore document
```
```php
7. Delete field with error FK
```
```sql
DELETE FROM `customer_address_entity_text` where entity_id not in (select entity_id from customer_address_entity);
 
DELETE FROM `customer_address_entity_int` where entity_id not in (select entity_id from customer_address_entity);
 
DELETE FROM `customer_address_entity_varchar` where entity_id not in (select `entity_id` from `customer_address_entity`);
 
DELETE FROM `wishlist` where customer_id not in (select `entity_id` from `customer_entity`);



MAYBE IN OTHER TABLE.
```
```php
8. Change name class in class-map.xml to fix class name error
```
```xml
   <rename>
        <from>ultramegamenu/category_attribute_helper_dropdown_blocks</from>
        <to/>
    </rename>
    <rename>
        <from>sarp/source_subscription_periods</from>
        <to/>
    </rename>
    <rename>
        <from>sarp/source_customer_groups</from>
        <to/>
    </rename>
    <rename>
        <from>sarp/source_yesnoglobal</from>
        <to/>
    </rename>
    <rename>
        <from>sarp/source_yesnopleaseselect</from>
        <to/>
    </rename>
...
...
```
```php
9. Run
```
```bash
 --- app/code/Netpower/Base/etc/migrate/1.9.2.3/config.xml : path go to config.xml


php72 bin/magento migrate:settings -r app/code/Netpower/Base/etc/migrate/1.9.2.3/config.xml

php72 bin/magento migrate:data -r app/code/Netpower/Base/etc/migrate/1.9.2.3/config.xml    //TEST

php72 bin/magento migrate:delta -r app/code/Netpower/Base/etc/migrate/1.9.2.3/config.xml

```

### DETAIL 

# Footer
### [Go Header](#system)
