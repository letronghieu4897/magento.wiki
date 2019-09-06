![Extension](https://www.mavenecommerce.com/wp-content/uploads/2017/10/Magento-2-extensions.jpg)
# Extension
### [Go Footer](#footer)

- **[1.GHN](#1-ghn)**
- **[2.Momo](#2-momo)**
- **[3.Alipay](#3-alipay)**
- **[4.Custom Stock Status](#4-custom-stock-status)**
- **[5.Klarna](#5-klarna)**
*****

## [1. GHN](https://bitbucket.org/netpowerweb/magento-2-ghn/src/master/)
### [Go Header](#extension)

### Flow
```php

```

## [2. Momo](https://bitbucket.org/netpowerweb/custom-magento-2-momo/src/master/)
### [Go Header](#extension)

### Flow 
```php

```

## [3. Alipay](https://bitbucket.org/netpowerweb/customer-magento-2-alipay/src)


## 4. Custom Stock Status
```php
1. Using composer to install

2. Commit files 

3. Config extension
```
### 1. Using composer to install
```php
- composer require amasty/stockstatus

- get access key from Amasty to install extension
```

### 2. Commit files
```php
auth.json
composer.json
composer.lock
```

### 3. Config Extension
```php
- To show custom_stock_status_qty_rule => Admin > Stores > Configuration > Amasty > Custom stock status > General > Active Product Group ... 

- Stores > attributes > product > custom_stock_status (id)
```

## 5. Klarna
### 1. Config Shipping method within iframe klarna
```php
Store > Configuration > Sales > Checkout > Klarna > Shipping in Iframe
```

# Footer
### [Go Header](#extension)