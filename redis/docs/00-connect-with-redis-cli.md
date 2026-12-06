# 00 · Connect to Redis Cloud with redis-cli

All Redis lessons are run from the command line with **redis-cli**.

## 1. Create a free database

1. Sign up at <https://redis.io/try-free/>.
2. Create a database on the **free plan** (30 MB, enough for every lesson). Pick a cloud and region close to you.
3. Open the database page and note:
   - **Public endpoint**: `redis-12345.c123.<region>.<cloud>.redns.redis-cloud.com:12345` (host and port)
   - **Username**: `default`
   - **Password**: under *Security*, the default user password

## 2. Install redis-cli

```bash
brew install redis        # macOS; installs redis-cli (and a local server you don't need to start)
redis-cli --version
```

Other platforms: <https://redis.io/docs/latest/operate/oss_and_stack/install/>

## 3. Connect

The database page has a **Connect → Redis CLI** button that shows the exact command. It looks like this:

```bash
redis-cli -h redis-12345.c123.<region>.<cloud>.redns.redis-cloud.com -p 12345 --user default --askpass
# prompts for the password, so it isn't saved in your shell history
```

Optional: store the host and port once in `~/.zshrc` (without the password):

```bash
export REDIS_HOST="redis-12345.c123.<region>.<cloud>.redns.redis-cloud.com"
export REDIS_PORT=12345
redis-cli -h "$REDIS_HOST" -p "$REDIS_PORT" --user default --askpass
```

> Alternative: `redis-cli -u "redis://default:<password>@<host>:<port>"` works too, but leaves the password in your shell history.
> If you enabled **TLS** on the database, add `--tls`.

Never commit a password or a URL that contains one.

## 4. Connection check

**SQL**
```sql
SELECT 1;                 -- is the server alive?
SELECT version();         -- server version
```

**Redis**
```redis
PING
SET hello "world"
GET hello
DBSIZE
DEL hello
```

**Output**
```
> PING
PONG
> SET hello "world"
OK
> GET hello
"world"
> DBSIZE
(integer) 1
> DEL hello
(integer) 1
```

`INFO server` shows the version (`redis_version:...`) and much more.

## 5. Running commands

| Way | How |
|---|---|
| Interactive | Type commands at the `host:port>` prompt. Tab-completion and hints are built in |
| One-liner | `redis-cli -h "$REDIS_HOST" -p "$REDIS_PORT" --user default --askpass GET hello` |
| From a file | `redis-cli -h ... --askpass < commands.txt` (one command per line) |
| Repeat | `redis-cli -h ... -r 5 -i 1 DBSIZE` runs it 5 times, 1 second apart |

## 6. Handy commands

| Command | What it does |
|---|---|
| `HELP <command>` / `HELP @<group>` | Syntax of a command / a group (`@string`, `@hash`, `@list`, ...) |
| `TYPE key` | Data type stored at a key |
| `SCAN 0 MATCH user:* COUNT 100` | Iterate keys safely (prefer it over `KEYS *`; see lesson 02) |
| `MONITOR` | Stream every command the server receives. Debugging only: it slows the server down |
| `CLEAR` | Clear the screen |
| `QUIT` / Ctrl+D | Exit |

Useful flags: `redis-cli --scan --pattern 'user:*'`, `--bigkeys` (largest keys), `--latency` (round-trip time).

## 7. Troubleshooting

| Error | Fix |
|---|---|
| `WRONGPASS invalid username-password pair` | Wrong password, or you used your Redis Cloud login instead of the **database** password |
| `NOAUTH Authentication required` | You connected without `--user default --askpass` (or `-a`) |
| `Could not connect ... Connection refused / timed out` | Wrong host or port, or a firewall/VPN is blocking that port |
| `Error: Connection reset by peer` / garbled output | The database requires TLS: add `--tls` |
| `OOM command not allowed when used memory > 'maxmemory'` | The free 30 MB is full; delete keys (or `FLUSHDB` if it's only lesson data) |
| `ERR unknown command` | Typo, or an admin command (e.g. `CONFIG`, `SHUTDOWN`) that Redis Cloud blocks |

## 8. Local alternative (Docker)

If you'd rather not use the cloud, or you're offline:

```bash
docker run -d --name redis -p 6379:6379 redis:8
redis-cli            # connects to localhost:6379, no password
```
