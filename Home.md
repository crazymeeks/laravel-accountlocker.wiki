### Requirements
* Laravel 5 >
* PHP 5.4 >

### Installation
* Open terminal and paste this code: **composer require crazymeeks/accountlocker dev-master**
* If this command fails, add this line to autoload section of your composer.json: **"crazymeeks/accountlocker": "dev-master"**
* Publish the configuration: **php artisan vendor:publish**. This command will create file in config/accountlocker.php

### Configuration
* Add this code in config/app.php under _providers_: **Crazymeeks\AccountLocker\AccountLockerServiceProvider::class,**
* Add this code in config/app.php under _aliases_: **'AccountLocker' => Crazymeeks\AccountLocker\Facade\AccountLocker::class,**

### Usage
Dependency Injection  