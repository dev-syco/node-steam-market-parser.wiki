You can pass/set proxy as an optional property to class or pass it as a parameter for static call. Library uses [HttpProxyAgent](https://github.com/TooTallNate/node-https-proxy-agent) to support proxy. Proxy can be passed as string. Also it supports Socks proxy

Example of dynamic usage:

```typescript
new SteamMarketParser({appId: 730, currency: Currency.USD, proxy: 'http://127.0.0.1:3030'});
```
    
Example of static usage:
    
```typescript
SteamMarketParser.getMarketData('Five-SeveN | Hyper Beast (Field-Tested)', 
  {appId: 730, proxy: 'http://127.0.0.1:3030'}
);
```

Example of string with authentication 

```typescript
new SteamMarketParser({appId: 730, currency: Currency.USD, proxy: 'https://username:password@ip:port'});
```