## cheatsheet

* http://elasticsearch-cheatsheet.jolicode.com/

## elasticsearch.yml

* Memory Settings
 * mlockall
```
bootstrap.mlockall: true
```

* a small index
```
index.number_of_shards: 1
index.number_of_replicas: 0
```

## plugins

* /usr/share/elasticsearch
* bin/plugin install lmenezes/elasticsearch-kopf/2.0
* bin/plugin install license
* bin/plugin install marvel-agent
* bin/kibana plugin --install elasticsearch/marvel/latest

## Examples

### query DSL

```
{
    "query" : {
        "query_string" : {
            "query" : "name:filedName AND status:1"
        }
    }
}
```
```
{
    "query" : {
        "match" : {
            "name" : "search_result_statistic"
        }
    }
}
```
```
{
    "query" : {
        "bool": {
            "must": [
                { "match" : { "name" : "filedName" } },
                { "match" : { "status" : "1" } }
            ]
        }
    }
}
```
