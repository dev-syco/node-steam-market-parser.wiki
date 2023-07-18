There is 3 available methods at this moment, they can be called statically or with class instance. For examples used static calls

### Getting market data
*Get market info (itemNameId, icon, priceHistory) for a CSGO (appId 730) skin called `Five-SeveN | Hyper Beast (Field-Tested)`*  
| Property | Type |
| :- | :-  |  
| Params | [MarketDataParams](https://github.com/dev-syco/node-steam-market-parser/blob/abc1e35429eab0c1cf67e5a7ac2c81307ec2540d/src/interface.ts#L86-L89) | 
| Result | [MarketItemData](https://github.com/dev-syco/node-steam-market-parser/blob/abc1e35429eab0c1cf67e5a7ac2c81307ec2540d/src/interface.ts#L11-L15) | 
  
```typescript
SteamMarketParser.getMarketData('Five-SeveN | Hyper Beast (Field-Tested)', {appId: 730}).then(res=> {
    console.log(res);
});
```

### Getting order histogram
*Get order histogram for a CSGO (appId 730) skin called `Five-SeveN | Hyper Beast (Field-Tested)`*  
| Property | Type |
| :- | :-  |  
| Params | [OrderHistogramParams](https://github.com/dev-syco/node-steam-market-parser/blob/abc1e35429eab0c1cf67e5a7ac2c81307ec2540d/src/interface.ts#L77-L84) | 
| Result | [MarketHistogramData](https://github.com/dev-syco/node-steam-market-parser/blob/abc1e35429eab0c1cf67e5a7ac2c81307ec2540d/src/interface.ts#L30-L47) | 
  
```typescript
SteamMarketParser.getOrderHistogram(175896289, {query: { country: 'EN', language: 'english', currency: Currency.USD}}).then(res=> {
    console.log(res);
});
```

### Getting actual price
*Get actual price info for a CSGO (appId 730) skin called `Five-SeveN | Hyper Beast (Field-Tested)`*  
| Property | Type |
| :- | :-  |  
| Params | [PriceOverviewParams](https://github.com/dev-syco/node-steam-market-parser/blob/abc1e35429eab0c1cf67e5a7ac2c81307ec2540d/src/interface.ts#L69-L75) | 
| Result | [MarketPriceOverview](https://github.com/dev-syco/node-steam-market-parser/blob/abc1e35429eab0c1cf67e5a7ac2c81307ec2540d/src/interface.ts#L17-L22) | 
  
```typescript
SteamMarketParser.getPriceOverview('Five-SeveN | Hyper Beast (Field-Tested)', {query: {appId: 730, currency: Currency.USD}}).then(res=> {
    console.log(res);
});
```

### Getting item listing
*Get total offers count and offers list for a CSGO (appId 730) skin called `Five-SeveN | Hyper Beast (Field-Tested)`*  
| Property | Type |
| :- | :-  |  
| Params | [ListingParams](https://github.com/dev-syco/node-steam-market-parser/blob/master/src/interface.ts#L103-L112) | 
| Result | [ListingData](https://github.com/dev-syco/node-steam-market-parser/blob/master/src/interface.ts#L115-L209) | 
  
```typescript
SteamMarketParser.getListing('Five-SeveN | Hyper Beast (Field-Tested)', {count: 10, start: 0}).then(res=> {
    console.log(res);
});
```

### Getting price history
*Get only price history with norender param (spents much less traffic than getMarketData). This is authorized method, requires cookie and itemNameId (you can get it with getMarketData). Also it have no currency param. Currency will be get from you steam account. Request should be sent from the same IP (or region) where you got the cookie or session could be dropped*  
| Property | Type |
| :- | :-  |  
| Params | [PriceHistoryParams](https://github.com/dev-syco/node-steam-market-parser/blob/7ae2a89723bf89de8cbdf06ee81faec038671538/src/interface.ts#L95-L101) | 
| Result | [MarketPriceHistory](https://github.com/dev-syco/node-steam-market-parser/blob/7ae2a89723bf89de8cbdf06ee81faec038671538/src/interface.ts#L57-L62) | 
  
```typescript
SteamMarketParser.getPriceHistory('175896289', {appId: 730, cookie: ''}).then(res=> {
    console.log(res);
});
```