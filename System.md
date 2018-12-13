![System](https://atlassianblog.wpengine.com/wp-content/uploads/2018/04/welcome-to-stride-7.png)
# System
- **1**. Set mode
- **2**. Clear cache
- **3**. Indexer

***
# System 
## **1**. Set mode : 
```sh

$ php bin/magento deploy:mode:show

$ php bin/magento deploy:mode:set developer

$ php bin/magento deploy:mode:set production

``` 

## **2**. Clear cache :
```sh

$ php bin/magento cache:status

$ php bin/magento cache:clean

$ php bin/magento cache:flush

$ php bin/magento cache:disable CACHE_TYPE

$ php bin/magento cache:enable CACHE_TYPE

``` 

## **3**. Indexer : 
```sh

$ php bin/magento indexer:info

$ php bin/magento indexer:status [indexer]

$ php bin/magento indexer:reindex [indexer]

``` 
