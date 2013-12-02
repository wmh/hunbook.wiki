## mandrillapp.com

```
<?php
try {
  require_once 'src/Mandrill.php';
  $mandrill = new Mandrill('API-KEY');
  $message = array(
    'html' => file_get_contents('email.html'),
    'subject' => '十週年！',
    'from_email' => 'support@example.com',
    'from_name' => '站長',
    'to' => array(
      array(
        'email' => 'receiver@example.com',
      ),
    )
  );
  $async = false;
  $ip_pool = 'Main Pool';
  $result = $mandrill->messages->send($message, $async, $ip_pool);

} catch(Mandrill_Error $e) {
  echo 'A mandrill error occurred: ' . get_class($e) . ' - ' . $e->getMessage();
  throw $e;
}
```