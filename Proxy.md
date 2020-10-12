You can pass/set proxy as an optional property to class or pass it as a parameter for static call. 
Example of dynamic usage:

`new SteamMarketParser({appId: 730, currency: Currency.USD, proxy: 'http://127.0.0.1:3030'});`
    
Example of static usage:
    
`SteamMarketParser.getMarketData('Five-SeveN | Hyper Beast (Field-Tested)', {appId: 730, proxy: 'http://127.0.0.1:3030'});`