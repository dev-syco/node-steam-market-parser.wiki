When you using class instance all options to methods get from class instance property called `options`

```typescript
interface SteamMarketParserOptions {
  currency: Currency | number;
  appId: AppId;
  country?: string;
  language?: string;
  proxy?: string | HttpsProxyAgentOptions;
}
```