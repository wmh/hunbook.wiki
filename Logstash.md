
## apache log & ruby filter

```
input {
  file {
    path => "/var/log/apache2/access.log"
    start_position => "beginning"
  }
}

filter {
  if [path] =~ "access" {
    mutate { replace => { "type" => "apache_access" } }
    grok {
      match => { "message" => "%{COMBINEDAPACHELOG}" }
    }
    ruby {
      code => "require 'digest/md5';
        event['computed_id'] = Digest::MD5.hexdigest(event['timestamp'] + ' ' + event['clientip'])"
    }
  }
  date {
    match => [ "timestamp" , "dd/MMM/yyyy:HH:mm:ss Z" ]
  }
}

output {
  elasticsearch {
    host => localhost
    document_id => "%{computed_id}"
  }
  stdout { codec => rubydebug }
}
```
