How to clear the datasources cache, atomically, without bothering anything else in redis

`redis-cli EVAL "return redis.call('del', unpack(redis.call('keys', ARGV[1])))" 0 datasource:*`