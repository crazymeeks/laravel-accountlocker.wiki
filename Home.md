### Requirements
* Laravel 5+
* PHP 5.4+

### Installation
* Open terminal and paste this code: `composer require crazymeeks/accountlocker dev-master`
* If this command fails, add this line to autoload section of your composer.json: `"crazymeeks/accountlocker": "dev-master"`

### Configuration
* Add this code in config/app.php under `providers`: `Crazymeeks\AccountLocker\AccountLockerServiceProvider::class,`
* Add this code in config/app.php under `aliases`: `'AccountLocker' => Crazymeeks\AccountLocker\Facade\AccountLocker::class,`
* Add these fields in your `users` table and in `fillable` array of your `User model`:  
``` 
     `Field name`                 `Data Type`                  `Default value`  
     `status`                        `int`                          `1`  
     `login_attempts`                `int`                          `0`  
     `lock_time_started`            `varchar(20)`                   `0`  
     `end_lock_time`                `varchar(20)`                   `0`  
``` 
* Publish the configuration: `php artisan vendor:publish`. This command will create file in config called `accountlocker.php`

You can set your own field name in config/accountlocker.php
### Usage
**Dependency Injection**  

    <?php namespace App\Http\Controllers;

    use Crazymeeks\AccountLocker\AccountLocker;

    class LoginController extends Controller{
     protected $acloker;
     // Constructor Injection
     public function __construct(AccountLocker $aclocker){
          $this->aclocker = $aclocker;
     }


     public function postLogin(Request $request){
           try{
                 // check user account status
                 if($this->aclocker->user_is('locked', $request)){
                      return response()->json(['User is still lock'], 423);
                 }
                 // your code here if login failed/account mismatch. Replace this code with your actual code
                 if($login_failed){
                      // count the number of login attempts
                      $this->aclocker->addAttempts($request);
                 }else{
                     // You might want also to check if the user is inactive
                     // before allowing them to login
                     if($this->aclocker->user_is('inactive')){
                          return response()->json(['Sorry, you account is inactive.'], 401);
                     }

                     // successful login, reset the user status and login attempts
                     // and continue
                     $this->aclocker->reset($request);
                 }
           }catch(\Crazymeeks\AccountLocker\Exceptions\ParameterCannotBeNullException $e){
                 return response()->json(['Invalid parameter.'], $e->getStatusCode());
           }catch(\Crazymeeks\AccountLocker\Exceptions\CannotLockUserException $e){
                 return response()->json(['Error while trying to lock the user. Please try again.'], $e->getStatusCode());
           }catch(\Crazymeeks\AccountLocker\Exceptions\FieldNotFoundException $e){
                 return response()->json(['status field in your table not found'], $e->getStatusCode());
           }catch(\Crazymeeks\AccountLocker\Exceptions\UserNotFoundException $e){
                 return response()->json(['user not found'], $e->getStatusCode());
           }
     }

> You can also pass the user's email in replacement of variable $request in these methods:  
`$this->aclocker->reset($request);`  // user status  
`$this->aclocker->addAttempts($request);`  count the failed login attempts  
`$this->aclocker->user_is('active', $request);`  // check user account status. Options are active, inactive, locked, deleted  
Example:  
`$this->aclocker->user_is('active', $request);`  
to  
`$this->aclocker->user_is('active', 'johndoe@gmail.com');`  
  
`$this->aclocker->lock($request);` // to lock the user  
**Note:**  
You can also add 2nd parameter to lock() method. The second parameter should be the role name(i.e role of authorized user).  
This is useful if e.g superadmin manually lock the account of account.  
**Example:**  
// This indicates that the superadmin will manually lock the user  
`$this->aclocker->lock($request, 'superadmin');`  
  
If you want other user to lock the account, you should add them in `config/accountlocker.php` in `canlockedby` key of the array.  

**Facade.** You ca also use facade. Make sure you added `'AccountLocker' => Crazymeeks\AccountLocker\Facade\AccountLocker::class,` in alias of your config/app.php Then use AccountLocker; in your class.  
Example:  

     use AccountLocker;  

     public function postLogin(Request $request){
              AccountLocker::addAttempts($request);
     }