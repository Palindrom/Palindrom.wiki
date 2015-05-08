This is a sample communication of Puppet client and server.

Table of contents:

- Startup
- Runtime

## Startup

Client requests 

```http
GET / HTTP/1.1
Host: localhost:8080
Accept: text/html
```

Server responds

```http
Content-Type: text/html
Set-Cookie: Location=%2F__default%2F0E0848D61572F64710000000; path=/
```

Client requests

```http
GET / HTTP/1.1
Host: localhost:8080
Accept: application/json
X-Referer: /__default/F0E0848D61572F64710000000
```

Server responds

```http
Content-Type: application/json
X-Referer: /__default/F0E0848D61572F64710000000
```

Client requests

```http
GET /__default/wsupgrade/0E0848D61572F64710000000 HTTP/1.1
Host: localhost:8080
Upgrade: websocket
```

Server responds

```http
Upgrade: websocket
```

## Runtime

### 1. Patches over WebSocket

### 2. Patches over HTTP

Client requests

```http
GET /__default/0E0848D61572F64710000000
Host: localhost:8080
Accept: application/json-patch+json
Content-Type: application/json-patch+json
```

Server responds

```http
Content-Type: application/json-patch+json
```

### 3. URL morphing

Client requests

```http
GET /some-other-page
Host: localhost:8080
X-Referer: /__default/0E0848D61572F64710000000
Accept: application/json-patch+json
Content-Type: application/json-patch+json
```

Server responds

```http
Content-Type: application/json-patch+json
```