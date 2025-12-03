

## ⚠️ Security Warning

**The examples below use deprecated/insecure practices for demonstration purposes only:**
- MD5 for key derivation (INSECURE - use PBKDF2, bcrypt, or Argon2)
- mcrypt library (DEPRECATED - removed in PHP 7.2, use OpenSSL)
- Fixed IV (INSECURE - always use random IV)

**For production, use proper key derivation functions and OpenSSL (see PHP-mcrypt.md for secure alternatives).**

## Fixed IV (INSECURE - For Legacy Compatibility Only)

```php
// WARNING: This is INSECURE. Do not use in production!
$data = "Hello World!";
$privateKey = md5('Hello World!');          // INSECURE: Use proper KDF
$iv = substr($privateKey, 0, 16);           // INSECURE: Never reuse IV
$encrypted = mcrypt_encrypt(MCRYPT_RIJNDAEL_128, $privateKey, $data, MCRYPT_MODE_CBC, $iv);
echo base64_encode($iv);
echo base64_encode($encrypted);     // +2CmhIpgxooVp9/7Q0YB2A==
```

```js
// WARNING: This is INSECURE. Do not use in production!
var key = CryptoJS.enc.Utf8.parse(CryptoJS.MD5('Hello World!'));
var iv  = CryptoJS.enc.Utf8.parse('ed076287532e86365');
var data = '+2CmhIpgxooVp9/7Q0YB2A==';
CryptoJS.AES.decrypt(data, key, {iv: iv, padding:CryptoJS.pad.ZeroPadding}).toString(CryptoJS.enc.Utf8);
```

## Random IV (Better, but still uses deprecated mcrypt)

```php
// WARNING: mcrypt is deprecated. Use OpenSSL instead.
$data = "Hello World!";
$privateKey = md5('Hello World!');          // INSECURE: Use proper KDF
$iv = random_bytes(16);                      // Good: Random IV
$encrypted = mcrypt_encrypt(MCRYPT_RIJNDAEL_128, $privateKey, $data, MCRYPT_MODE_CBC, $iv);
echo base64_encode($iv);
echo base64_encode($encrypted);
```

```js
var key = CryptoJS.enc.Utf8.parse(CryptoJS.MD5('Hello World!'));
var iv  = CryptoJS.enc.Base64.parse('cHKN155JLe9q+yDg2NOPow==');
var data = 'q1OC7DfkCmqzw1Vwen+Y0Q==';
CryptoJS.AES.decrypt(data, key, {iv: iv, padding:CryptoJS.pad.ZeroPadding}).toString(CryptoJS.enc.Utf8);
```
