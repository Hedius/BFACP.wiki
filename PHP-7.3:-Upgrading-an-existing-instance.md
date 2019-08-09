### Backup your site and database!
We will change the encryption cipher for cookies and RCON passwords! Therefore:
- All users will have to delete their cookies after the upgrade!
- You will have to save RCON passwords again after the upgrade!
***

## 1. Update configuration:
### app/config/app.php
- Change line 77: from MCRYPT_RIJNDAEL_256 to AES-256-CBC
  * `'cipher' => 'AES-256-CBC',`
- Change line 99: old mcrypt EncryptionProvider to the new AES EncryptionProvider
  * from `'Illuminate\Encryption\EncryptionServiceProvider',`
  * to `'Tomgrohl\Laravel\Encryption\EncryptionServiceProvider',`

## 2. Remove mcrypt check
### bootstrap/start.php
- Change line 72: remove: `!extension_loaded('mcrypt') ||`

## 3. Update framework
### If you have CLI access to your BFACP installation:
#### a. Upgrade packages to the newest version:
**confirm all requests of composer with yes!**
- Plesk: `/opt/plesk/php/7.3/bin/php /usr/lib/plesk-9.0/composer.phar upgrade`
- else: `composer upgrade`
#### b. Install the package: **Laravel 4.2 Encrypter for PHP 7.1+**
[GitHub](https://github.com/tomgrohl/laravel4-php71-encrypter)
- Plesk: `/opt/plesk/php/7.3/bin/php /usr/lib/plesk-9.0/composer.phar require tomgrohl/laravel4-php71-encrypter`
- else `composer require tomgrohl/laravel4-php71-encrypter`
### If you do not have CLI access:
- Replace the vendor folder of your installation with an updated one: [vendor_7_3.zip](https://github.com/Hedius/BFACP/releases/tag/v2.0.3.1)


## 4. Bypass compact() and count() warnings
Compact and count throw warnings since 7.3 if one of their parameters in a function call is undefined or not countable. Therefore, we have to bypass those warnings by setting an empty error handler before the function call and restoring the previous error handler after the call of the function.

1. add before the function call:
   * `set_error_handler(function() { /* ignore errors */ });`
2. add after the function call:
   * `restore_error_handler();`

#### app/bfacp/Http/Controllers/HomeController.php (needed for live scoreboard)
~ Line 75
```
set_error_handler(function() { /* ignore errors */ });
$adminview = View::make('partials.scoreboard.admin.admin',
compact('validPermissions', 'presetMessages'))->render();
restore_error_handler();
```

### The following fixes are within the vendor folder
The zip includes these fixes.

#### vendor/laravel/framework/src/Illuminate/Database/Query/Builder.php
1. ~ Line 632
```
set_error_handler(function() { /* ignore errors */ });
if (count($query->wheres))
{
	$type = 'Nested';

	$this->wheres[] = compact('type', 'query', 'boolean');

	$this->mergeBindings($query);
}
restore_error_handler();
```
2. Add a custom error handler to all calls of compact() in the file. 

## 5. Remove everything related to mcrypt.
#### vendor/laravel/framework/src/Illuminate/Encryption/Encrypter.php
- change line 20 to: `protected $cipher = 'AES-256-CBC';`
- change line 27 to: `protected $mode = 'AES-256-CBC';`

#### vendor/laravel/framework/src/Illuminate/Foundation/start.php
- remove the whole if block after line 27 (check for mcrypt)

