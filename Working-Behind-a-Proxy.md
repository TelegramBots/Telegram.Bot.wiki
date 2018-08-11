## HTTP Proxy

The `TelegramBotClient` accepts an `IWebProxy` as a parameter in the constructor.

To use an HTTP proxy, the 'WebProxy' class if what you will want to use.

```csharp
// using System.Net;

WebProxy httpProxy = new WebProxy(address, port)
{
    // Credentials if needed
    Credentials = new NetworkCredential("username", "password")
};

TelegramBotClient Bot = new TelegramBotClient("API Token", httpProxy);
```

## Socks5 Proxy