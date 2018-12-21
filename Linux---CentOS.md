![CentOS](https://theta.vn/sites/theta.vn/files/user/LangPham/Centos-logo.png)
# Linux Server
 - **1**. Change user
 - **2**. Multiple site 
 - **3**. Command support
 - **4**. Patch Security Upgrade Version 
 - **5**. Multiple PHP version
 - **6**. Upgrade Magento Version
***

## **1**. Change user 
* **chown -R [username].[groupname] /[path]** : chown -R hieunetpower.hieunetpower /var/www/

* Mode to nginx user : **su -s /bin/bash nginx**
## **2**. Multiple site 
* create file in : **/etc/nginx/sites-enabled/[name].conf**
```conf
server {
     listen 80;
     server_name  scanholm.local www.scanholm.local;

     set $MAGE_ROOT /var/www/scanholm; [path of source]
     set $MAGE_MODE developer;
     set $MAGE_RUN_TYPE website;
     include /var/www/scanholm/nginx.conf.sample;
}
```
* **setup env.php** : app/code/etc
```php
Copy from env.php.local 
```
 * **setup upgrade**
 * **enable cache**
* **setup config.php** : app/code/etc
```php
Copy from config.php.sample
```
 ## **3**. Command support 
 ```bash
 1. Find in folder
$ grep -rn "Word_to_need_find" [Folder]/
 ```
 
 ## **4**. Patch Security Upgrade Version
 ```txt
 . _______________________________________________________________________
├── app
|    ├── etc
│    │ 	  ├── local.xml ---------------	[Create new file]	
│    │ 	  └── local.xml.staging -------	[Copy and Paste to local.xml]	
|    └── Mage.php ---------------------	[Check version patch security]
├── var
|    └── cache ------------------------ [Clean cache]
._________________________________________________________________________
 
 1. Download newest version patch security
 2. app > etc > local.xml.staging [Copy]
 3. [Paste] Create new file local.xml in etc.
 4. Check version of Patch Security : Go to file Mage.php 
 5. Copy file patch downloaded to root of source.
 6. Run sh [file].sh
 7. Delete folder cache : Clear cache
 8. Testing Code : Show diff 
 9. Testing Page : Order, Payment, Login, ...
 ```
 ```php
 Mage.php 
 
 PATCH IN HERE : 1901--
 public static function getVersionInfo()
    {
        return array(
            'major'     => '1',
            'minor'     => '9',
            'revision'  => '0',
            'patch'     => '1',
            'stability' => '',
            'number'    => '',
        );
    }
 ```

## **5**. Multiple PHP version
```php
1. Download composer.phar : https://getcomposer.org/composer.phar
2. php72 composer.phar install = composer install (In single php version) **[composer = php composer.phar]**
3. Run php  
	- php72 setup upgrade (On php 7.2) ; php setup:upgrade (On php 7.0)
	- php72 setup:di:compile 
	...
```

## **6**. Upgrade Magento Version : [Link Download](https://magento.com/tech-resources/download)
```php
1. Clone file **local.xml** similar Upgrade Patch Security.
2. Go to Admin site saving Theme to load css
3. Download Magento version that you want to upgrade.
4. Copy all folder downloaded above Paste into Source. 
5. Check code.
6. Test on site.
```