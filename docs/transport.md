# Transport

By default `TelegramBotApi` uses cURL to make requests to the Telegram Bot API and download files from Telegram servers.
But you can use any other transport implementation that implements
the `Phptg\BotApi\Transport\TransportInterface` interface.

Out of the box, available two transport implementations: cURL and native.

Additionally, separate packages provide transports based on other HTTP clients:

- [phptg/transport-psr](https://github.com/phptg/transport-psr) — based on PSR-18 HTTP client and PSR-17 HTTP
  factories;
- [phptg/transport-amphp](https://github.com/phptg/transport-amphp) — based on the non-blocking [AMPHP](https://amphp.org/) HTTP client.

## cURL

The `CurlTransport` class is a transport implementation for making requests to the Telegram Bot API using
the [cURL](https://www.php.net/manual/book.curl.php) extension in PHP. This transport is often the easiest choice
since the cURL extension is included in most PHP installations.

General usage:

```php
use Phptg\BotApi\TelegramBotApi;
use Phptg\BotApi\Transport\CurlTransport;

// Telegram bot authentication token
$token = '110201543:AAHdqTcvCH1vGWJxfSeofSAs0K5PALDsaw';

$transport = new CurlTransport();

$api = new TelegramBotApi($token, transport: $transport);
```

Constructor parameters:

- `$mimeTypeResolver` — [MIME type resolver](mime-type-resolvers.md) for determining file types. Defaults to `ApacheMimeTypeResolver`.
- `$timeout` — maximum time in seconds for each API request (`get()`, `post()`, `postWithFiles()`). For `longPoll()`
  the limit is extended to the long polling timeout plus 10 seconds, when it is greater, so the request is not
  interrupted while the server is holding it. Defaults to `null` (no timeout).
- `$downloadFileTimeout` — maximum time in seconds for `downloadFile()`. Defaults to `null` (no timeout).
- `$proxy` — proxy server URL, for example `socks5://user:password@127.0.0.1:1080` or `http://127.0.0.1:3128`.
  All schemes supported by cURL are allowed. Defaults to `null` (no proxy).
- `$extraCurlOptions` — additional cURL options applied to every request, for example
  `[CURLOPT_HTTPHEADER => ['User-Agent: MyBot/1.0'], CURLOPT_VERBOSE => true]`. They take precedence over
  the options the transport sets itself, so be careful not to break the request. Defaults to an empty array.

## Native

The `NativeTransport` uses native PHP functions `file_get_contents()` and `file_put_contents()` to make requests to
the Telegram Bot API and not require any additional extensions.

> Note: `NativeTransport` requires that
> [`allow_url_fopen`](https://www.php.net/manual/en/filesystem.configuration.php#ini.allow-url-fopen) option be
> enabled.

General usage:

```php
use Phptg\BotApi\TelegramBotApi;
use Phptg\BotApi\Transport\NativeTransport;

// Telegram bot authentication token
$token = '110201543:AAHdqTcvCH1vGWJxfSeofSAs0K5PALDsaw';

$transport = new NativeTransport();

$api = new TelegramBotApi($token, transport: $transport);
```

Constructor parameters:

- `$mimeTypeResolver` — [MIME type resolver](mime-type-resolvers.md) for determining file types. Defaults to `ApacheMimeTypeResolver`.

For `longPoll()` the transport sets the stream `timeout` option to the long polling timeout plus 10 seconds, so
long polling requests are not interrupted by
[`default_socket_timeout`](https://www.php.net/manual/en/filesystem.configuration.php#ini.default-socket-timeout).

Available MIME type resolvers:

- `ApacheMimeTypeResolver` - based on file extension and
  [Apache's `mime.types` file](https://svn.apache.org/repos/asf/httpd/httpd/tags/2.4.9/docs/conf/mime.types) (uses
  by default);
- `CustomMimeTypeResolver` - based on file extension and custom MIME types map;
- `CompositeMimeTypeResolver` - allows to combine multiple resolvers into one.
