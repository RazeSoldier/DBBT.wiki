The backup configurations determines the behavior of DBBT backup module.

First configure `$gBackupType`, backup type, it allow `logical` and `physical`.
## If $gBackupType = 'logical'
If $gBackupType set to 'logical', please configure:
```php
$gDBType = ''; // The database software type (Allow value: 'mysql')
$gDBHost = ''; // The database address
$gDBUsername = ''; // The database username that used to backup
$gDBPassword = ''; // The database password that used to backup
// The databases you want to back up
// Allow value: a single database name, an array that includes multiple database names or 'all' (backup all databases)
$gDBWantDump = '';
```
## If $gBackupType = 'physical'
If $gBackupType set to 'physical', please configure:
```php
$gDBPath = ''; // The path to you want to backup, can be a file or a directory
# If $gDBPath is a directory, please also configure $gCompressType
$gCompressType = ''; // The compress type (Allow value: 'tar.gz', 'zip', '' or null)
```
