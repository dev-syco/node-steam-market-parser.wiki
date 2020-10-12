Library can be imported by require or import

```javascript
    const { SteamMarketParser } = require('steam-market-parser');
```

or

```typescript
    import SteamMarketParser from 'steam-market-parser';
```

There is two was to use steam-market-parser library. First one - using class instance with your own properties (default appId 730 - CS:GO, currency USD)

```typescript
import SteamMarketParser, { Currency } from 'steam-market-parser';
    
const smParser = new SteamMarketParser({appId: 730, currency: Currency.USD});
const data = await smParser.getMarketData('Five-SeveN | Hyper Beast (Field-Tested)');
```

Another way using static functions of class

```typescript
import SteamMarketParser from 'steam-market-parser';
const data = SteamMarketParser.getMarketData('Five-SeveN | Hyper Beast (Field-Tested)', { appId: 730 });
```

Working [example ](https://runkit.com/dev-syco/node-steam-market-parse)