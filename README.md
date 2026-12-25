# redis

The Redis client for [Ziro](https://github.com/ziro-language/Zi-Lang). It connects to any server that speaks Redis's protocol: one on your machine, or one online such as Upstash. What it stores is plain text and JSON, so programs in other languages can share the same server.

```
zi add redis
```

```zi
import Redis.Redis;

fn main(): Result<void> {
    Redis redis = try Redis::open("redis://127.0.0.1:6379");

    try redis.set("greeting", "hello");
    try redis.set("code:ada", "4821", seconds: 300);      // gone after 5 minutes
    string? code = try redis.get("code:ada");             // null when there is none
    int visits = try redis.increment("visits");
    try redis.delete("greeting");
    return Ok();
}
```

The URL is `redis://user:password@host:port/database`; `rediss://` uses TLS. Make one `Redis` and share it between tasks: it keeps up to 10 connections (`maxConnections: 20` for more).

## Caching

```zi
List<Product> top = try redis.remember("top", 60, fn() => products.orderBy("sold DESC LIMIT 10").all());
```

`remember` gives what is stored under the key, or runs the function, stores its result for 60 seconds and gives that. When Redis cannot be reached it runs the function and writes a line to standard error, so a page gets slower and still works.

Any value can be stored: `redis.setObject("user:5", user, seconds: 60)` and `redis.getObject<User>("user:5")`. It is written as JSON; a class is an object of its public fields.

A field marked `@NotInJson` (from `Std.Json`), such as a password hash, is not stored. An object that comes back from Redis has the class's own value there, so do not save such an object to a database.

## Commands

| | |
| --- | --- |
| texts | `get`, `set`, `getBytes`, `setBytes`, `setIfMissing` |
| keys | `delete`, `exists`, `expire`, `secondsLeft` |
| counters | `increment(key, by: 5)` |
| lists | `pushFirst`, `pushLast`, `popFirst`, `popLast`, `waitFirst`, `list`, `listLength` |
| sets | `addToSet`, `removeFromSet`, `isInSet`, `setMembers` |
| fields under one key | `setField`, `getField`, `deleteField`, `incrementField`, `fields` |

Each method's documentation names the Redis command it sends. Everything else goes through `command`:

```zi
RedisValue answer = try redis.command(["ZADD", "scores", "10", "ada"]);
int? added = answer.asInt();
```

`commands` sends several at once and waits for the network one time:

```zi
List<RedisValue> answers = try redis.commands([["GET", "a"], ["GET", "b"], ["INCR", "n"]]);
```

A queue of jobs is a list: one program calls `pushLast("jobs", job)`, another `waitFirst("jobs", 30)`, which waits up to 30 seconds for one.

## Messages between programs

```zi
using (Subscription s = try redis.subscribe(["orders"])) {
    while (true) {
        RedisMessage m = try s.next();
        Console::printLine(m.channel + ": " + m.text);
    }
}
```

`redis.publish("orders", "new order 17")` reaches every program that is subscribed at that moment. Messages are not kept for later.

## With `web` and `Std.Http`

Several servers behind one address can share their logins, their limits and their WebSocket rooms:

```zi
Sessions sessions = Sessions::stored(new RedisSessions(redis));
app.use(RateLimit::perMinute(300).countedBy(redis.limit).middleware());
Rooms rooms = new Rooms().sharedBy(redis.relay);
```

## Errors

Every call gives a `Result`. A `RedisError` has the server's `code` (`WRONGTYPE`) when it refused the command; `isConnectionError()` says that the server could not be reached. A broken connection is replaced on the next call. The command it broke on is not sent again, since it may have been carried out.

Not supported: clusters and Sentinel.

## Tests

```
zi test
REDIS_URL=redis://127.0.0.1:6379 zi test
```

Without `REDIS_URL`, only the tests that need no server do anything. The others use keys that start with `zi_test:`.

## Licence

Apache 2.0, see [LICENSE](LICENSE).
