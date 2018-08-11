Note that some countries (namely Iran) are blocking http and socks proxies from connecting to Telegram.
If you live in such a country, consider using a VPN, Tor or moving the hosting to another country/cloud.

## HTTP Proxy

The `TelegramBotClient` accepts an `IWebProxy` as a parameter in the constructor.

To use an HTTP proxy, the `WebProxy` class if what you will want to use.

```csharp
using System.Net;

WebProxy httpProxy = new WebProxy(address, port)
{
    // Credentials if needed
    Credentials = new NetworkCredential("username", "password")
};

TelegramBotClient Bot = new TelegramBotClient("API Token", httpProxy);
```

## Socks5 Proxy

There is no direct support for socks proxies in the .NET Standard.

You can use an external NuGet package: [`HttpToSocks5Proxy`][0].

A usage example can be found [here][1].

[0]: https://www.nuget.org/packages/HttpToSocks5Proxy/
[1]: https://github.com/MihaZupan/HttpToSocks5Proxy/blob/master/README.md#usage-with-telegrambot-library