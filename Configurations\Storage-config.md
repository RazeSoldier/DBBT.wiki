The storage configurations determines the behavior of DBBT storage module.

First configure `$gStorageType`, storage type, it allow `local` and `remote`.

## If $gStorageType = 'local'
If $gStorageType set to 'local', please configure:
```php
$gStoragePath = ''; // The path to you want to save
```
## If $gStorageType = 'remote'
If $gStorageType set to 'remote', please configure:
```php
$gRemoteType = ''; // Remote type (Allow value: 'qcloud')
```
If you set `$gRemoteType` to `qcloud`, see also [it](https://github.com/RazeSoldier/DBBT/wiki/Configurations%5CStorage-config%5CQCloud-COS).