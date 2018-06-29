This page explains how to configure other required configs if $gRemoteType set to `qcloud`.

## Example config
```php
$gRemoteAuth = [
    'region' => '', // The bucket location
    'appId' => '', // Your APPID
    'secretId' => '', // Your secretId
    'secretKey' => '' // Your secretKey
];
$RemoteConfig = [
    'bucket', // The bucket name
    'uploadPath' // Relative path in the bucket, the dump file will be save to it
];
```

## How to get there values?
Please login to Tencent Cloud's console.