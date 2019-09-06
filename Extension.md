![Extension](https://www.mavenecommerce.com/wp-content/uploads/2017/10/Magento-2-extensions.jpg)
# Extension
### [Go Footer](#footer)

- **[1.GHN](#1-ghn)**
- **[2.Momo](#2-momo)**
- **[3.Alipay](#3-alipay)**
- **[4.Custom Stock Status](#4-custom-stock-status)**
- **[5.Klarna](#5-klarna)**
*****

## <img src="https://is3-ssl.mzstatic.com/image/thumb/Purple118/v4/13/c7/cd/13c7cd06-f48a-703c-2200-c4c11b8d06c0/source/512x512bb.jpg" width="30" height="30" alt="GHN">[1. GHN](https://bitbucket.org/netpowerweb/magento-2-ghn/src/master/)
### [Go Header](#extension)

### Flow
```php

```

## <img src="https://lozimom.com/wp-content/uploads/2017/05/momo-logo.jpg" width="30" height="30" alt="momo">[2. Momo](https://bitbucket.org/netpowerweb/custom-magento-2-momo/src/master/)
### [Go Header](#extension)

### Flow 
```php

```

## <img src="https://banner2.kisspng.com/20180629/lyu/kisspng-alipay-logo-alibaba-group-wechat-wechat-pay-5b3664b1b31cf6.5355558115302913777337.jpg" width="30" height="30" alt="alipay">[3. Alipay](https://bitbucket.org/netpowerweb/customer-magento-2-alipay/src)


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