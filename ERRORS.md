![Error](https://i.redd.it/p03dr93urrox.png)
# Errors
## [Go Footer](#footer)

### **[1.Constructor Error](#1-constructor-error)**
### **[2.Update Patch SUPEE Error](#2-Update-patch-supee-error)**
### **[3.Fail CSS,JS in Wordspress TOTO](#3-fail-cssjs-in-wordspress-toto)**
### **[4.Error Redirect TOTO](#4-error-redirect-toto)**
### **[5.Error packet bigger than](#5-error-packet-bigger-than)**
### **[6.Frontend is not load theme](#6-frontend-is-not-load-theme)**
### **[7.npm run gulp error](#7-npm-run-gulp-error)**

*******

## 1. Constructor Error 
### [Go Footer](#footer)
```php
1. 2 Type of Construct param is Required and Optional.

2. Error when we add new custom param in extend class.

3. If we put custom param above Optional type => Option type will be become Required => Cause errors.

4. Fix it by the way put Optional params in the lastest constructor.
```

```php
public function __construct(
 \Magento\Quote\Model\Cart\CurrencyFactory $currencyFactory,  // required
    JoinProcessorInterface $extensionAttributesJoinProcessor,    // required
    \Magento\Framework\Model\Resource\AbstractResource $resource = null,       //optional
    \Magento\Framework\Data\Collection\AbstractDb $resourceCollection = null,  //optional
    array $data = [] //optional
)

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

public function __construct(
  \Magento\Quote\Model\Cart\CurrencyFactory $currencyFactory,  // required
    JoinProcessorInterface $extensionAttributesJoinProcessor,    // required
    \Magento\Framework\Model\Resource\AbstractResource $resource = null,       // required (even though it has a default value, because it is followed by parameters that don't have default values)
    int $x, // required
    \Magento\Framework\Data\Collection\AbstractDb $resourceCollection = null,  // optional (still optional because there are no required parameters following it)
    array $data = [] // optional
)
```

## 2. Update Patch SUPEE Error
### [Go Footer](#footer)
```php
1. Check files fail <Show on log>

2. Comment code fail in file patch <file.sh>
```

## 3. Fail CSS,JS in Wordspress TOTO
### [Go Footer](#footer)
```php
Theme > Performance > disable > merge css | merge js
```

## 4. Error Redirect TOTO
### [Go Footer](#footer)
```php
1. Clear cache Magento

2. Disable amasty
```
## 5. Error packet bigger than
```php
1. vim /etc/my.cnf
- - - - - - - - - - - - - - - - - - - - - - - - 
max_allowed_packet=524288000
wait_timeout = 100
log-error=/var/log/mysql/mysql_error.log
- - - - - - - - - - - - - - - - - - - - - - - - 

2. service mysqld restart
```

## 6. Frontend is not load theme
**NOTE : USING PORTO THEME**
```php
admin _______________________________________________________________________
├── PORTO
|    ├── Installation
│    │ 	  ├── Import static blocks
|    |    ├── Import CMS Page
│    │ 	  └── Choose New demos
|    |
|    └── Design Panel 
|         └── Save Config
├── STORE
|    └── Config > General > Web > Choose Porto Demo.
._________________________________________________________________________

```
## 7. npm run gulp error
### [Go Header](#errors)
```php
[1]. Install nvm 
[2]. Install multiple node version. Choose version node v8.3.0
[3]. Copy file package.json from lenspower. 
[4]. npm run gulp
```
# Footer 
### [Go Header](#errors)