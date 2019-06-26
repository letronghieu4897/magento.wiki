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
### [Go Header](#system)
```php
1. Install Migrate tool of Magento

2. Check version of Magento 1. Choose exactly version folder on vender/magento/data-migration-tool/etc/opensource-to-opensource/

3. cp folder found above to your extension /etc : Example Netpower/Base/etc

4. cp settings.xml, class-map.xml to folder in STEP 3

5. Edit file config.xml on above folder

6. Add information error to map.xml to fix

7. Delete field with error FK

8. Change name class in class-map.xml to fix class name error

9. Run

```


# Footer
### [Go Header](#system)
