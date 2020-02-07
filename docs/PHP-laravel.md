## installation

```
apt install php7.2-zip php-xml
```

## response header


```php
$resp = JsonResponse::create(['data' => $data]);
$resp->header('Cache-Control', 'max-age=3600');
return $resp;
```
