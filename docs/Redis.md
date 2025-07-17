
## Copy data

```sh
redis-remote get     k1       | xargs redis-cli -h 127.0.0.1 -p 7000 -c set  k1
redis-remote hgetall hKey:123 | xargs redis-cli -h 127.0.0.1 -p 7000 -c hset hKey:123
```

## batch del

```sh
redis-cli --scan --pattern benchmark* | xargs redis-cli del       # single instance
redis-cli --scan --pattern benchmark* | xargs -L 1 redis-cli del  # for cluster
```

## cluster

* 127.0.0.1:7000 127.0.0.1:7001
* 127.0.0.1:7002 127.0.0.1:7003
* 127.0.0.1:7004 127.0.0.1:7005

## start single instance

```sh
export PORT=6381
docker run --name valkey8 -d \
    --restart unless-stopped \
    -p $PORT:6379 \
    -v "/data/valkey/$PORT":/data \
    valkey/valkey
```

```sh
export REDIS_PASSWD=YOUR_REDIS_PASSWD
export PORT=7000
docker run --name "redis-$PORT" -d \
    --net=host \
    -v "/data/redis/$PORT":/data \
    redis --appendonly yes \
          --cluster-enabled yes \
          --requirepass $REDIS_PASSWD \
          --masterauth $REDIS_PASSWD \
          --port $PORT
```

## enable cluster: dev3

```sh
redis-cli --cluster create \
    -a $REDIS_PASSWD \
    127.0.0.1:7000 127.0.0.1:7001 \
    127.0.0.1:7002 127.0.0.1:7003 \
    127.0.0.1:7004 127.0.0.1:7005 \
    --cluster-replicas 1
```

## Resharding

### 3->1

```sh
redis-cli -a $REDIS_PASSWD -h 127.0.0.1 -p 7000 cluster nodes
```

0000000000000000000000000000000000000000 127.0.0.1:7000@17000 myself,master - 0 1575267903000 1 connected 0-5460
1111111111111111111111111111111111111111 127.0.0.1:7001@17001 master - 0 1575267904865 2 connected 5461-10922
2222222222222222222222222222222222222222 127.0.0.1:7002@17002 master - 0 1575267903000 3 connected 10923-16383
3333333333333333333333333333333333333333 127.0.0.1:7003@17003 slave 2222222222222222222222222222222222222222 0 1575267902863 4 connected
4444444444444444444444444444444444444444 127.0.0.1:7004@17004 slave 0000000000000000000000000000000000000000 0 1575267903000 5 connected
5555555555555555555555555555555555555555 127.0.0.1:7005@17005 slave 1111111111111111111111111111111111111111 0 1575267903864 6 connected

```sh
export RCNODE1=0000000000000000000000000000000000000000
export RCNODE2=1111111111111111111111111111111111111111
export RCNODE3=2222222222222222222222222222222222222222

redis-cli -a $REDIS_PASSWD --cluster reshard 127.0.0.1:7000 --cluster-from $RCNODE2 \
    --cluster-to $RCNODE1 --cluster-slots 5462 --cluster-yes

redis-cli -a $REDIS_PASSWD -h 127.0.0.1 -p 7000 -a $REDIS_PASSWD -c cluster slots # check

redis-cli -a $REDIS_PASSWD --cluster reshard 127.0.0.1:7000 --cluster-from $RCNODE3 \
    --cluster-to $RCNODE1 --cluster-slots 5461 --cluster-yes

redis-cli -a $REDIS_PASSWD -h 127.0.0.1 -p 7000 -a $REDIS_PASSWD -c cluster slots # check
```

### copy
docker ps -a | grep 7000
docker stop 04
cd /data/redis/7000
scp old-redis:/var/lib/redis/appendonly.aof ./
docker start 04

### 1->3

```sh
redis-cli -a $REDIS_PASSWD --cluster reshard 127.0.0.1:7000 --cluster-from $RCNODE1 \
    --cluster-to $RCNODE2 --cluster-slots 5461 --cluster-yes

redis-cli -a $REDIS_PASSWD -h 127.0.0.1 -p 7000 -c cluster slots # check

redis-cli -a $REDIS_PASSWD --cluster reshard 127.0.0.1:7000 --cluster-from $RCNODE1 \
    --cluster-to $RCNODE3 --cluster-slots 5461 --cluster-yes

redis-cli -a $REDIS_PASSWD -h 127.0.0.1 -p 7000 -c cluster slots # check
```
