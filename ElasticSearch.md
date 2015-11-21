## elasticsearch.yml

* a small index
```
index.number_of_shards: 1
index.number_of_replicas: 0
```

## plugins

* bin/plugin install lmenezes/elasticsearch-kopf/2.0
* bin/plugin install license
* bin/plugin install marvel-agent
* bin/kibana plugin --install elasticsearch/marvel/latest
