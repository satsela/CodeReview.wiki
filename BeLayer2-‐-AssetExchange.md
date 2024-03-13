1. For upgradable contracts, better to add below statements.

`   constructor() public {
        _disableInitializers();
    }
`

2. Better to add events for all setters

3. There is no limit for order creations. One user could create many useless orders with low cost.

4. Below codes are confusing. Is ETH also supported?

      `  require(assetType >= AssetType.BTC && assetType <= AssetType.ETH, "ErrorAssetType");`
5. What will happen when totalPrice is smaller than price

         ` (ok, amount) =  SafeMath.tryDiv(totalPrice,price);`
6. The fee is not well handled.

7. Transfer is not recommended to use.

https://consensys.io/diligence/blog/2019/09/stop-using-soliditys-transfer-now/


