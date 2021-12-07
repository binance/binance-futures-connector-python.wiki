  binance.futures package — binance-futures-connector-python documentation          

[binance-futures-connector-python](index.html)

  

*   [binance.futures package](#)
    *   [Submodules](#submodules)
    *   [binance.futures.account module](#module-binance.futures.account)
    *   [binance.futures.data\_stream module](#module-binance.futures.data_stream)
    *   [binance.futures.market module](#module-binance.futures.market)
    *   [Module contents](#module-binance.futures)

[binance-futures-connector-python](index.html)

*   [](index.html)»
*   binance.futures package
*   [View page source](_sources/binance.futures.rst.txt)

* * *

binance.futures package[](#binance-futures-package "Permalink to this headline")
=================================================================================

Submodules[](#submodules "Permalink to this headline")
-------------------------------------------------------

binance.futures.account module[](#module-binance.futures.account "Permalink to this headline")
-----------------------------------------------------------------------------------------------

binance.futures.account.account(_self_, _\*\*kwargs_)[](#binance.futures.account.account "Permalink to this definition")

  

**Account Information V2 (USER\_DATA)**

_Get current account information_

API endpoint

`GET /fapi/v2/account`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#account-information-v2-user\_data](https://binance-docs.github.io/apidocs/futures/en/#account-information-v2-user_data)

Parameters

**recvWindow** – optional int

  

binance.futures.account.adl\_quantile(_self_, _\*\*kwargs_)[](#binance.futures.account.adl_quantile "Permalink to this definition")

  

**Position ADL Quantile Estimation (USER\_DATA)**

_Get Position ADL Quantile Estimation_

API endpoint

`GET /fapi/v1/adlQuantile`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#position-adl-quantile-estimation-user\_data](https://binance-docs.github.io/apidocs/futures/en/#position-adl-quantile-estimation-user_data)

Parameters

*   **symbol** – optional string
    
*   **recvWindow** – optional int
    

**Notes**

*   Values update every 30s.
    
*   Values 0, 1, 2, 3, 4 shows the queue position and possibility of ADL from low to high.
    
*   For positions of the symbol are in One-way Mode or isolated margined in Hedge Mode, “LONG”, “SHORT”, and “BOTH” will be returned to show the positions’ adl quantiles of different position sides.
    
*   If the positions of the symbol are crossed margined in Hedge Mode:
    
    *   “HEDGE” as a sign will be returned instead of “BOTH”
        
    
*   A same value caculated on unrealized pnls on long and short sides’ positions will be shown for “LONG” and “SHORT” when there are positions in both of long and short sides.
    

  

binance.futures.account.api\_trading\_status(_self_, _\*\*kwargs_)[](#binance.futures.account.api_trading_status "Permalink to this definition")

  

**User API Trading Quantitative Rules Indicators (USER\_DATA)**

_Get User API Trading Quantitative Rules Indicators_

API endpoint

`GET /fapi/v1/apiTradingStatus`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#user-api-trading-quantitative-rules-indicators-user\_data](https://binance-docs.github.io/apidocs/futures/en/#user-api-trading-quantitative-rules-indicators-user_data)

Parameters

*   **symbol** – optional string
    
*   **recvWindow** – optional int
    

  

binance.futures.account.balance(_self_, _\*\*kwargs_)[](#binance.futures.account.balance "Permalink to this definition")

  

**Futures Account Balance V2 (USER\_DATA)**

_Get current account balance_

API endpoint

`GET /fapi/v2/balance`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#futures-account-balance-v2-user\_data](https://binance-docs.github.io/apidocs/futures/en/#futures-account-balance-v2-user_data)

Parameters

**recvWindow** – optional int

  

binance.futures.account.cancel\_batch\_order(_self_, _symbol: str_, _orderIdList: list_, _origClientOrderIdList: list_, _\*\*kwargs_)[](#binance.futures.account.cancel_batch_order "Permalink to this definition")

  

**Cancel Multiple Orders (TRADE)**

_Cancel a new batch order_

API endpoint

`DELETE /fapi/v1/batchOrders`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#cancel-multiple-orders-trade](https://binance-docs.github.io/apidocs/futures/en/#cancel-multiple-orders-trade)

Parameters

*   **symbol** – string
    
*   **orderIdList** – int list; max length 10 e.g. \[1234567, 2345678\]
    
*   **origClientOrderIdList** – string list; max length 10 e.g. \[“my\_id\_1”, “my\_id\_2”\], encode the double quotes. No space after comma.
    
*   **recvWindow** – optional int
    

**Notes**

*   Either orderIdList or origClientOrderIdList must be sent.
    

  

binance.futures.account.cancel\_open\_orders(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.futures.account.cancel_open_orders "Permalink to this definition")

  

**Cancel All Open Orders (TRADE)**

API endpoint

`DELETE /fapi/v1/allOpenOrders`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#cancel-all-open-orders-trade](https://binance-docs.github.io/apidocs/futures/en/#cancel-all-open-orders-trade)

Parameters

*   **symbol** – string
    
*   **recvWindow** – optional int; the value cannot be greater than 60000.
    

  

binance.futures.account.cancel\_order(_self_, _symbol: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.futures.account.cancel_order "Permalink to this definition")

  

**Cancel Order (TRADE)**

_Cancel an active order._

API endpoint

`DELETE /fapi/v1/order`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#cancel-order-trade](https://binance-docs.github.io/apidocs/futures/en/#cancel-order-trade)

Parameters

*   **symbol** – string
    
*   **orderId** – optional int
    
*   **origClientOrderId** – optional string
    
*   **newClientOrderId** – optional string
    
*   **recvWindow** – optional int
    

  

binance.futures.account.change\_leverage(_self_, _symbol: str_, _leverage: int_, _\*\*kwargs_)[](#binance.futures.account.change_leverage "Permalink to this definition")

  

**Change Initial Leverage (TRADE)**

_Change user’s initial leverage of specific symbol market._

API endpoint

`POST /fapi/v1/leverage`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#change-initial-leverage-trade](https://binance-docs.github.io/apidocs/futures/en/#change-initial-leverage-trade)

Parameters

*   **symbol** – string
    
*   **leverage** – int; target initial leverage: int from 1 to 125.
    
*   **recvWindow** – optional int; the value cannot be greater than 60000.
    

  

binance.futures.account.change\_margin\_type(_self_, _symbol: str_, _marginType: str_, _\*\*kwargs_)[](#binance.futures.account.change_margin_type "Permalink to this definition")

  

**Change margin type (TRADE)**

_Change user’s margin type of specific symbol market._

API endpoint

`POST /fapi/v1/marginType`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#change-margin-type-trade](https://binance-docs.github.io/apidocs/futures/en/#change-margin-type-trade)

Parameters

*   **symbol** – string
    
*   **marginType** – string; ISOLATED, CROSSED.
    
*   **recvWindow** – optional int; the value cannot be greater than 60000.
    

  

binance.futures.account.change\_multi\_asset\_mode(_self_, _multiAssetsMargin: str_, _\*\*kwargs_)[](#binance.futures.account.change_multi_asset_mode "Permalink to this definition")

  

**Change Multi-Assets Mode (TRADE)**

_Change user’s Multi-Assets mode (Multi-Assets Mode or Single-Asset Mode) on Every symbol_

API endpoint

`POST /fapi/v1/multiAssetsMargin`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#change-multi-assets-mode-trade](https://binance-docs.github.io/apidocs/futures/en/#change-multi-assets-mode-trade)

Parameters

*   **multiAssetsMargin** – string; “true”: Multi-Assets Mode; “false”: Single-Asset Mode
    
*   **recvWindow** – optional int
    

  

binance.futures.account.change\_position\_mode(_self_, _dualSidePosition: str_, _\*\*kwargs_)[](#binance.futures.account.change_position_mode "Permalink to this definition")

  

**Change Position Mode (TRADE)**

_Change user’s position mode (Hedge Mode or One-way Mode) on EVERY symbol_

API endpoint

`POST /fapi/v1/positionSide/dual`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#change-position-mode-trade](https://binance-docs.github.io/apidocs/futures/en/#change-position-mode-trade)

Parameters

*   **dualSidePosition** – string
    
*   **recvWindow** – optional int
    

  

binance.futures.account.commission\_rate(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.futures.account.commission_rate "Permalink to this definition")

  

**User Commission Rate (USER\_DATA)**

_Get commission rate of symbol_

API endpoint

`GET /fapi/v1/commissionRate`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#user-commission-rate-user\_data](https://binance-docs.github.io/apidocs/futures/en/#user-commission-rate-user_data)

Parameters

*   **symbol** – string
    
*   **recvWindow** – optional int
    

  

binance.futures.account.countdown\_cancel\_order(_self_, _symbol: str_, _countdownTime: int_, _\*\*kwargs_)[](#binance.futures.account.countdown_cancel_order "Permalink to this definition")

  

**Auto-Cancel All Open Orders (TRADE)**

_Cancel all open orders of the specified symbol at the end of the specified countdown._

API endpoint

`POST /fapi/v1/countdownCancelAll`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#auto-cancel-all-open-orders-trade](https://binance-docs.github.io/apidocs/futures/en/#auto-cancel-all-open-orders-trade)

Parameters

*   **symbol** – string
    
*   **countdownTime** – int list; countdown time, 1000 for 1 second. 0 to cancel the timer.
    
*   **recvWindow** – optional int
    

**Notes**

*   The endpoint should be called repeatedly as heartbeats so that the existing countdown time can be canceled and replaced by a new one.
    
*   Example usage:
    
    *   Call this endpoint at 30s intervals with an countdownTime of 120000 (120s).
        
    *   If this endpoint is not called within 120 seconds, all your orders of the specified symbol will be automatically canceled.
        
    *   If this endpoint is called with an countdownTime of 0, the countdown timer will be stopped.
        
    
*   The system will check all countdowns approximately every 10 milliseconds, so please note that sufficient redundancy should be considered when using this function.
    
*   We do not recommend setting the countdown time to be too precise or too small.
    

binance.futures.account.force\_orders(_self_, _\*\*kwargs_)[](#binance.futures.account.force_orders "Permalink to this definition")

  

**User’s Force Orders (USER\_DATA)**

_Get User’s Force Orders_

API endpoint

`GET /fapi/v1/forceOrders`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#user-39-s-force-orders-user\_data](https://binance-docs.github.io/apidocs/futures/en/#user-39-s-force-orders-user_data)

Parameters

*   **symbol** – optional string
    
*   **autoCloseType** – optional string; “LIQUIDATION” for liquidation orders, “ADL” for ADL orders.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    
*   **Limit** – optional int; default 50, max 100.
    
*   **recvWindow** – optional int
    

**Notes**

*   If “autoCloseType” is not sent, orders with both of the types will be returned
    
*   If “startTime” is not sent, data within 7 days before “endTime” can be queried
    

  

binance.futures.account.get\_account\_trades(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.futures.account.get_account_trades "Permalink to this definition")

  

**Account Trade List (USER\_DATA)**

_Get trades for a specific account and symbol._

API endpoint

`GET /fapi/v1/userTrades`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#account-trade-list-user\_data](https://binance-docs.github.io/apidocs/futures/en/#account-trade-list-user_data)

Parameters

*   **symbol** – string
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    
*   **fromId** – optional int; trade ID to fetch from, default gets most recent trades.
    
*   **limit** – optional int; default: 500, max: 1000.
    
*   **recvWindow** – optional int
    

**Notes**

*   If startTime and endTime are both not sent, then the last 7 days’ data will be returned.
    
*   The time between startTime and endTime cannot be longer than 7 days.
    
*   The parameter fromId cannot be sent with startTime or endTime.
    

  

binance.futures.account.get\_all\_orders(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.futures.account.get_all_orders "Permalink to this definition")

  

**All Orders (USER\_DATA)**

_Get all account orders; active, canceled, or filled._

API endpoint

`GET /fapi/v1/allOrders`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#all-orders-user\_data](https://binance-docs.github.io/apidocs/futures/en/#all-orders-user_data)

Parameters

*   **symbol** – string
    
*   **orderId** – optional int
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    
*   **limit** – optional int
    
*   **recvWindow** – optional int; the value cannot be greater than 60000.
    

  

binance.futures.account.get\_income\_history(_self_, _\*\*kwargs_)[](#binance.futures.account.get_income_history "Permalink to this definition")

  

**Get Income History (USER\_DATA)**

_Get trades for a specific account and symbol._

API endpoint

`GET /fapi/v1/income`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#get-income-history-user\_data](https://binance-docs.github.io/apidocs/futures/en/#get-income-history-user_data)

Parameters

*   **symbol** – optional string
    
*   **incomeType** – optional string; “TRANSFER”, “WELCOME\_BONUS”, “REALIZED\_PNL”, “FUNDING\_FEE”, “COMMISSION” and “INSURANCE\_CLEAR”.
    
*   **startTime** – optional int; timestamp in ms to get funding from INCLUSIVE.
    
*   **endTime** – optional int; timestamp in ms to get funding from INCLUSIVE.
    
*   **limit** – optional int; default: 100, max: 1000.
    
*   **recvWindow** – optional int
    

**Notes**

*   If neither startTime nor endTime is sent, the recent 7-day data will be returned.
    
*   If incomeType is not sent, all kinds of flow will be returned
    
*   “trandId” is unique in the same incomeType for a user
    

binance.futures.account.get\_multi\_asset\_mode(_self_, _\*\*kwargs_)[](#binance.futures.account.get_multi_asset_mode "Permalink to this definition")

  

**Get Current Multi-Assets Mode (USER\_DATA)**

_Get user’s Multi-Assets mode (Multi-Assets Mode or Single-Asset Mode) on Every symbol_

API endpoint

`GET /fapi/v1/multiAssetsMargin`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#get-current-multi-assets-mode-user\_data](https://binance-docs.github.io/apidocs/futures/en/#get-current-multi-assets-mode-user_data)

Parameters

**recvWindow** – optional int

  

binance.futures.account.get\_open\_orders(_self_, _symbol: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.futures.account.get_open_orders "Permalink to this definition")

  

**Query Current Open Order (USER\_DATA)**

_Get all open orders on a symbol._

API endpoint

`GET /fapi/v1/openOrder`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#query-current-open-order-user\_data](https://binance-docs.github.io/apidocs/futures/en/#query-current-open-order-user_data)

Parameters

*   **symbol** – string
    
*   **orderId** – optional int
    
*   **origClientOrderId** – optional int
    
*   **recvWindow** – optional int; the value cannot be greater than 60000.
    

**Notes**

*   Either orderId or origClientOrderId must be sent
    
*   If the queried order has been filled or cancelled, the error message “Order does not exist” will be returned.
    

binance.futures.account.get\_orders(_self_, _\*\*kwargs_)[](#binance.futures.account.get_orders "Permalink to this definition")

  

**Current All Open Orders (USER\_DATA)**

_Get all open orders on a symbol. Careful when accessing this with no symbol._

_If the symbol is not sent, orders for all symbols will be returned in an array._

API endpoint

`GET /fapi/v1/openOrders`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#current-all-open-orders-user\_data](https://binance-docs.github.io/apidocs/futures/en/#current-all-open-orders-user_data)

Parameters

*   **symbol** – optional string
    
*   **recvWindow** – optional int; the value cannot be greater than 60000.
    

  

binance.futures.account.get\_position\_margin\_history(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.futures.account.get_position_margin_history "Permalink to this definition")

  

**Get Position Margin Change History (TRADE)**

_Get position margin history on a symbol._

API endpoint

`GET /fapi/v1/positionMargin/history`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#get-position-margin-change-history-trade](https://binance-docs.github.io/apidocs/futures/en/#get-position-margin-change-history-trade)

Parameters

*   **symbol** – string
    
*   **type** – optional int; 1: Add position margin, 2: Reduce position margin.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    
*   **limit** – optional int; default: 500.
    
*   **recvWindow** – optional int
    

  

binance.futures.account.get\_position\_mode(_self_, _\*\*kwargs_)[](#binance.futures.account.get_position_mode "Permalink to this definition")

  

**Get Current Position Mode (USER\_DATA)**

_Get user’s position mode (Hedge Mode or One-way Mode) on EVERY symbol_

API endpoint

`GET /fapi/v1/positionSide/dual`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#get-current-position-mode-user\_data](https://binance-docs.github.io/apidocs/futures/en/#get-current-position-mode-user_data)

Parameters

**recvWindow** – optional int

  

binance.futures.account.get\_position\_risk(_self_, _\*\*kwargs_)[](#binance.futures.account.get_position_risk "Permalink to this definition")

  

**Position Information V2 (USER\_DATA)**

_Get current position information._

API endpoint

`GET /fapi/v2/positionRisk`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#position-information-v2-user\_data](https://binance-docs.github.io/apidocs/futures/en/#position-information-v2-user_data)

Parameters

*   **symbol** – string
    
*   **recvWindow** – optional int
    

  

binance.futures.account.leverage\_brackets(_self_, _\*\*kwargs_)[](#binance.futures.account.leverage_brackets "Permalink to this definition")

  

**Notional and Leverage Brackets (USER\_DATA)**

_Get notional and leverage bracket._

API endpoint

`GET /fapi/v1/leverageBracket`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#notional-and-leverage-brackets-user\_data](https://binance-docs.github.io/apidocs/futures/en/#notional-and-leverage-brackets-user_data)

Parameters

*   **symbol** – optional string
    
*   **recvWindow** – optional int
    

  

binance.futures.account.modify\_isolated\_position\_margin(_self_, _symbol: str_, _amount: float_, _type: int_, _\*\*kwargs_)[](#binance.futures.account.modify_isolated_position_margin "Permalink to this definition")

  

**Modify Isolated Position Margin (TRADE)**

API endpoint

`POST /fapi/v1/positionMargin`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#modify-isolated-position-margin-trade](https://binance-docs.github.io/apidocs/futures/en/#modify-isolated-position-margin-trade)

Parameters

*   **symbol** – string
    
*   **amount** – float
    
*   **type** – int; 1: Add position margin, 2: Reduce position margin
    
*   **positionSide** – optional string; default BOTH for One-way Mode, LONG or SHORT for Hedge Mode. It must be sent with Hedge Mode.
    
*   **recvWindow** – optional int; the value cannot be greater than 60000.
    

  

binance.futures.account.new\_batch\_order(_self_, _batchOrders: list_)[](#binance.futures.account.new_batch_order "Permalink to this definition")

  

**Place Multiple Orders (TRADE)**

_Post a new batch order_

API endpoint

`POST /fapi/v1/batchOrders`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#place-multiple-orders-trade](https://binance-docs.github.io/apidocs/futures/en/#place-multiple-orders-trade)

Parameters

*   **symbol** – string
    
*   **side** – string
    
*   **type** – string
    
*   **positionSide** – optional string. Default BOTH for One-way Mode; LONG or SHORT for Hedge Mode. It must be passed in Hedge Mode.
    
*   **timeInForce** – optional string
    
*   **quantity** – optional float
    
*   **reduceOnly** – optional string
    
*   **price** – optional float
    
*   **newClientOrderId** – optional string. An unique ID among open orders. Automatically generated if not sent.
    
*   **stopPrice** – optional float. Use with STOP/STOP\_MARKET or TAKE\_PROFIT/TAKE\_PROFIT\_MARKET orders.
    
*   **closePosition** – optional string. true or false; Close-All, use with STOP\_MARKET or TAKE\_PROFIT\_MARKET.
    
*   **activationPrice** – optional float. Use with TRAILING\_STOP\_MARKET orders, default is the latest price (supporting different workingType).
    
*   **callbackRate** – optional float. Use with TRAILING\_STOP\_MARKET orders, min 0.1, max 5 where 1 for 1%.
    
*   **workingType** – optional string. stopPrice triggered by: “MARK\_PRICE”, “CONTRACT\_PRICE”. Default “CONTRACT\_PRICE”.
    
*   **priceProtect** – optional string. “TRUE” or “FALSE”, default “FALSE”. Use with STOP/STOP\_MARKET or TAKE\_PROFIT/TAKE\_PROFIT\_MARKET orders.
    
*   **newOrderRespType** – optional float. “ACK” or “RESULT”, default “ACK”.
    
*   **recvWindow** – optional int
    

  

**Notes**

*   Batch orders are processed concurrently, and the order of matching is not guaranteed.
    
*   The order of returned contents for batch orders is the same as the order of the order list.
    
    *   batchOrders (list): order list. Max 5 orders
        
    
*   batchOrders is the list of order parameters in JSON
    
*   example:
    
    batchOrders = {
    
    “batchOrders”: \[
    
    {
    
    “symbol”:”BTCUSDT”, “side”: “SELL”, “type”: “LIMIT”, “quantity”: “0.001”, “timeInForce”: “GTC”, “reduceOnly”: “false”, “price”: “9563.51”
    
    }, {
    
    > “symbol”:”BTCUSDT”, “side”: “SELL”, “type”: “LIMIT”, “quantity”: “0.001”, “timeInForce”: “GTC”, “reduceOnly”: “false”, “price”: “9613.51”
    
    }
    

  

binance.futures.account.new\_order(_self_, _symbol: str_, _side: str_, _type: str_, _\*\*kwargs_)[](#binance.futures.account.new_order "Permalink to this definition")

  

**New Order (TRADE)**

_Send a new order_

API endpoint

`POST /fapi/v1/order`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#new-order-trade](https://binance-docs.github.io/apidocs/futures/en/#new-order-trade)

Parameters

*   **symbol** – string
    
*   **side** – string
    
*   **type** – string
    
*   **positionSide** – optional string. Default BOTH for One-way Mode; LONG or SHORT for Hedge Mode. It must be passed in Hedge Mode.
    
*   **timeInForce** – optional string
    
*   **quantity** – optional float
    
*   **reduceOnly** – optional string
    
*   **price** – optional float
    
*   **newClientOrderId** – optional string. An unique ID among open orders. Automatically generated if not sent.
    
*   **stopPrice** – optional float. Use with STOP/STOP\_MARKET or TAKE\_PROFIT/TAKE\_PROFIT\_MARKET orders.
    
*   **closePosition** – optional string. true or false; Close-All, use with STOP\_MARKET or TAKE\_PROFIT\_MARKET.
    
*   **activationPrice** – optional float. Use with TRAILING\_STOP\_MARKET orders, default is the latest price (supporting different workingType).
    
*   **callbackRate** – optional float. Use with TRAILING\_STOP\_MARKET orders, min 0.1, max 5 where 1 for 1%.
    
*   **workingType** – optional string. stopPrice triggered by: “MARK\_PRICE”, “CONTRACT\_PRICE”. Default “CONTRACT\_PRICE”.
    
*   **priceProtect** – optional string. “TRUE” or “FALSE”, default “FALSE”. Use with STOP/STOP\_MARKET or TAKE\_PROFIT/TAKE\_PROFIT\_MARKET orders.
    
*   **newOrderRespType** – optional float. “ACK” or “RESULT”, default “ACK”.
    
*   **recvWindow** – optional int
    

  

binance.futures.account.new\_order\_test(_self_, _symbol: str_, _side: str_, _type: str_, _\*\*kwargs_)[](#binance.futures.account.new_order_test "Permalink to this definition")

  

**New Test Order (TRADE)**

_Send a new test order_

API endpoint

`POST /fapi/v1/order/test`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#new-order-trade](https://binance-docs.github.io/apidocs/futures/en/#new-order-trade)

Parameters

*   **symbol** – string
    
*   **side** – string
    
*   **type** – string
    
*   **positionSide** – optional string. Default BOTH for One-way Mode; LONG or SHORT for Hedge Mode. It must be passed in Hedge Mode.
    
*   **timeInForce** – optional string
    
*   **quantity** – optional float
    
*   **reduceOnly** – optional string
    
*   **price** – optional float
    
*   **newClientOrderId** – optional string. An unique ID among open orders. Automatically generated if not sent.
    
*   **stopPrice** – optional float. Use with STOP/STOP\_MARKET or TAKE\_PROFIT/TAKE\_PROFIT\_MARKET orders.
    
*   **closePosition** – optional string. true or false; Close-All, use with STOP\_MARKET or TAKE\_PROFIT\_MARKET.
    
*   **activationPrice** – optional float. Use with TRAILING\_STOP\_MARKET orders, default is the latest price (supporting different workingType).
    
*   **callbackRate** – optional float. Use with TRAILING\_STOP\_MARKET orders, min 0.1, max 5 where 1 for 1%.
    
*   **workingType** – optional string. stopPrice triggered by: “MARK\_PRICE”, “CONTRACT\_PRICE”. Default “CONTRACT\_PRICE”.
    
*   **priceProtect** – optional string. “TRUE” or “FALSE”, default “FALSE”. Use with STOP/STOP\_MARKET or TAKE\_PROFIT/TAKE\_PROFIT\_MARKET orders.
    
*   **newOrderRespType** – optional float. “ACK” or “RESULT”, default “ACK”.
    
*   **recvWindow** – optional int
    

  

binance.futures.account.query\_order(_self_, _symbol: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.futures.account.query_order "Permalink to this definition")

  

**Query Order (USER\_DATA)**

_Check an order’s status_

API endpoint

`GET /fapi/v1/order`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#query-order-user\_data](https://binance-docs.github.io/apidocs/futures/en/#query-order-user_data)

Parameters

*   **symbol** – string
    
*   **orderId** – optional int
    
*   **origClientOrderId** – optional string
    
*   **recvWindow** – optional int
    

  

binance.futures.data\_stream module[](#module-binance.futures.data_stream "Permalink to this headline")
--------------------------------------------------------------------------------------------------------

binance.futures.data\_stream.close\_listen\_key(_self_, _listenKey: str_)[](#binance.futures.data_stream.close_listen_key "Permalink to this definition")

  

**Close a ListenKey (USER\_STREAM)**

API endpoint

`DELETE /fapi/v1/listenKey`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#close-user-data-stream-user\_stream](https://binance-docs.github.io/apidocs/futures/en/#close-user-data-stream-user_stream)

Parameters

**listenKey** – string

  

binance.futures.data\_stream.new\_listen\_key(_self_)[](#binance.futures.data_stream.new_listen_key "Permalink to this definition")

  

**Create a ListenKey (USER\_STREAM)**

API endpoint

`POST /fapi/v1/listenKey`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#start-user-data-stream-user\_stream](https://binance-docs.github.io/apidocs/futures/en/#start-user-data-stream-user_stream)

  

binance.futures.data\_stream.renew\_listen\_key(_self_, _listenKey: str_)[](#binance.futures.data_stream.renew_listen_key "Permalink to this definition")

  

**Ping/Keep-alive a ListenKey (USER\_STREAM)**

API endpoint

`PUT /fapi/v1/listenKey`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#keepalive-user-data-stream-user\_stream](https://binance-docs.github.io/apidocs/futures/en/#keepalive-user-data-stream-user_stream)

Parameters

**listenKey** – string

  

binance.futures.market module[](#module-binance.futures.market "Permalink to this headline")
---------------------------------------------------------------------------------------------

binance.futures.market.agg\_trades(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.futures.market.agg_trades "Permalink to this definition")

  

**Compressed/Aggregate Trades List**

_Get compressed, aggregate market trades. Market trades that fill at the time, from the same order, with the same price will have the quantity aggregated._

API endpoint

`GET /fapi/v1/aggTrades`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#compressed-aggregate-trades-list](https://binance-docs.github.io/apidocs/futures/en/#compressed-aggregate-trades-list)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **formId** – optional int; ID to get aggregate trades from INCLUSIVE.
    
*   **startTime** – optional int; timestamp in ms to get aggregate trades from INCLUSIVE.
    
*   **endTime** – optional int; timestamp in ms to get aggregate trades from INCLUSIVE.
    

  

binance.futures.market.asset\_Index(_self_, _symbol: Optional\[str\] \= None_)[](#binance.futures.market.asset_Index "Permalink to this definition")

  

**Get asset index for Multi-Assets mode**

API endpoint

`GET /fapi/v1/assetIndex`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#multi-assets-mode-asset-index](https://binance-docs.github.io/apidocs/futures/en/#multi-assets-mode-asset-index)

Parameters

**symbol** – optional string; Asset pair in multi asset mode (ex: BTCUSD).

  

binance.futures.market.blvt\_kline(_self_, _symbol: str_, _interval: str_, _\*\*kwargs_)[](#binance.futures.market.blvt_kline "Permalink to this definition")

  

**Get Historical BLVT NAV Kline**

API endpoint

`GET /fapi/v1/lvtKlines`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#historical-blvt-nav-kline-candlestick](https://binance-docs.github.io/apidocs/futures/en/#historical-blvt-nav-kline-candlestick)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    

  

binance.futures.market.book\_ticker(_self_, _symbol: Optional\[str\] \= None_)[](#binance.futures.market.book_ticker "Permalink to this definition")

  

**Best price/qty on the order book for a symbol or symbols.**

API endpoint

`GET /fapi/v1/ticker/bookTicker`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#symbol-order-book-ticker](https://binance-docs.github.io/apidocs/futures/en/#symbol-order-book-ticker)

Parameters

**symbol** – optional string; the trading symbol.

**Notes**

*   If the symbol is not sent, bookTickers for all symbols will be returned in an array.
    

  

binance.futures.market.continuous\_klines(_self_, _pair: str_, _contractType: str_, _interval: str_, _\*\*kwargs_)[](#binance.futures.market.continuous_klines "Permalink to this definition")

  

**Continuous Kline/Candlestick Data**

_Kline/candlestick bars for a specific contract type. Klines are uniquely identified by their open time._

API endpoint

`GET /fapi/v1/continuousKlines`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#continuous-contract-kline-candlestick-data](https://binance-docs.github.io/apidocs/futures/en/#continuous-contract-kline-candlestick-data)

Parameters

*   **pair** – string; the trading pair.
    
*   **contractType** – string; PERPETUAL, CURRENT\_MONTH, NEXT\_MONTH, CURRENT\_QUARTER, NEXT\_QUARTER.
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

  

binance.futures.market.depth(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.futures.market.depth "Permalink to this definition")

  

**Get Orderbook**

API endpoint

`GET /fapi/v1/depth`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#order-book](https://binance-docs.github.io/apidocs/futures/en/#order-book)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **limit** – optional int; limit the results. Default 500, valid limits: \[5, 10, 20, 50, 100, 500, 1000\].
    

  

binance.futures.market.exchange\_info(_self_)[](#binance.futures.market.exchange_info "Permalink to this definition")

  

**Exchange Information**

_Current exchange trading rules and symbol information._

API endpoint

`GET /fapi/v1/exchangeInfo`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#exchange-information](https://binance-docs.github.io/apidocs/futures/en/#exchange-information)

  

binance.futures.market.funding\_rate(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.futures.market.funding_rate "Permalink to this definition")

  

[\*\*](#id1)Funding Rate History

API endpoint

`GET /fapi/v1/fundingRate`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#get-funding-rate-history](https://binance-docs.github.io/apidocs/futures/en/#get-funding-rate-history)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent limit datas are returned.
    
*   If the number of data between startTime and endTime is larger than limit, return as startTime + limit.
    
*   In ascending order.
    

  

binance.futures.market.historical\_trades(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.futures.market.historical_trades "Permalink to this definition")

  

**Old Trade Lookup**

_Get older market historical trades._

API endpoint

`GET /fapi/v1/historicalTrades`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#old-trades-lookup-market\_data](https://binance-docs.github.io/apidocs/futures/en/#old-trades-lookup-market_data)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **formId** – optional int; trade ID to fetch from. Default gets most recent trades.
    

  

binance.futures.market.index\_info(_self_, _symbol: Optional\[str\] \= None_)[](#binance.futures.market.index_info "Permalink to this definition")

  

**Get Index Composite**

API endpoint

`GET /fapi/v1/indexInfo`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#composite-index-symbol-information](https://binance-docs.github.io/apidocs/futures/en/#composite-index-symbol-information)

Parameters

**symbol** – optional string; the trading symbol.

**Notes**

*   Only for composite index symbols.
    

  

binance.futures.market.index\_price\_klines(_self_, _pair: str_, _interval: str_, _\*\*kwargs_)[](#binance.futures.market.index_price_klines "Permalink to this definition")

  

**Kline/Candlestick Data for the index price of a pair.**

_Klines are uniquely identified by their open time._

API endpoint

`GET /fapi/v1/indexPriceKlines`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#index-price-kline-candlestick-data](https://binance-docs.github.io/apidocs/futures/en/#index-price-kline-candlestick-data)

Parameters

*   **pair** – string; the trading pair.
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

  

binance.futures.market.klines(_self_, _symbol: str_, _interval: str_, _\*\*kwargs_)[](#binance.futures.market.klines "Permalink to this definition")

  

**Kline/Candlestick Data**

_Kline/candlestick bars for a symbol. Klines are uniquely identified by their open time._

API endpoint

`GET /fapi/v1/klines`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#kline-candlestick-data](https://binance-docs.github.io/apidocs/futures/en/#kline-candlestick-data)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

  

binance.futures.market.long\_short\_account\_ratio(_self_, _symbol: str_, _period: str_, _\*\*kwargs_)[](#binance.futures.market.long_short_account_ratio "Permalink to this definition")

  

**Get top long short account ratio.**

API endpoint

`GET /futures/data/globalLongShortAccountRatio`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#long-short-ratio](https://binance-docs.github.io/apidocs/futures/en/#long-short-ratio)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

binance.futures.market.mark\_price(_self_, _symbol: str_)[](#binance.futures.market.mark_price "Permalink to this definition")

  

**Mark Price and Funding Rate**

API endpoint

`GET /fapi/v1/premiumIndex`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#mark-price](https://binance-docs.github.io/apidocs/futures/en/#mark-price)

Parameters

**symbol** – string; the trading symbol.

  

binance.futures.market.mark\_price\_klines(_self_, _symbol: str_, _interval: str_, _\*\*kwargs_)[](#binance.futures.market.mark_price_klines "Permalink to this definition")

  

**Kline/candlestick bars for the mark price of a symbol.**

_Klines are uniquely identified by their open time._

API endpoint

`GET /fapi/v1/markPriceKlines`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#mark-price-kline-candlestick-data](https://binance-docs.github.io/apidocs/futures/en/#mark-price-kline-candlestick-data)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

  

binance.futures.market.open\_interest(_self_, _symbol: str_)[](#binance.futures.market.open_interest "Permalink to this definition")

  

**Get present open interest of a specific symbol.**

API endpoint

`GET /fapi/v1/openInterest`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#open-interest](https://binance-docs.github.io/apidocs/futures/en/#open-interest)

Parameters

**symbol** – string; the trading symbol.

  

binance.futures.market.open\_interest\_hist(_self_, _symbol: str_, _period: str_, _\*\*kwargs_)[](#binance.futures.market.open_interest_hist "Permalink to this definition")

  

**Get historical open interest of a specific symbol.**

API endpoint

`GET /futures/data/openInterestHist`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#open-interest-statistics](https://binance-docs.github.io/apidocs/futures/en/#open-interest-statistics)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”.
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

binance.futures.market.ping(_self_)[](#binance.futures.market.ping "Permalink to this definition")

  

**Test Connectivity**

_Test connectivity to the Rest API._

API endpoint

`GET /fapi/v1/ping`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#test-connectivity](https://binance-docs.github.io/apidocs/futures/en/#test-connectivity)

  

binance.futures.market.taker\_long\_short\_ratio(_self_, _symbol: str_, _period: str_, _\*\*kwargs_)[](#binance.futures.market.taker_long_short_ratio "Permalink to this definition")

  

**Get taker long short ratio.**

API endpoint

`GET /futures/data/takerlongshortRatio`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#taker-buy-sell-volume](https://binance-docs.github.io/apidocs/futures/en/#taker-buy-sell-volume)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

binance.futures.market.ticker\_24hr\_price\_change(_self_, _symbol: Optional\[str\] \= None_)[](#binance.futures.market.ticker_24hr_price_change "Permalink to this definition")

  

**24 hour rolling window price change statistics.**

_Careful when accessing this with no symbol._

_If the symbol is not sent, tickers for all symbols will be returned in an array._

API endpoint

`GET /fapi/v1/ticker/24hr`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#24hr-ticker-price-change-statistics](https://binance-docs.github.io/apidocs/futures/en/#24hr-ticker-price-change-statistics)

Parameters

**symbol** – string; the trading symbol.

  

binance.futures.market.ticker\_price(_self_, _symbol: Optional\[str\] \= None_)[](#binance.futures.market.ticker_price "Permalink to this definition")

  

**Latest price for a symbol or symbols.**

API endpoint

`GET /fapi/v1/ticker/price`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#symbol-price-ticker](https://binance-docs.github.io/apidocs/futures/en/#symbol-price-ticker)

Parameters

**symbol** – optional string; the trading symbol.

**Notes**

*   If the symbol is not sent, prices for all symbols will be returned in an array.
    

  

binance.futures.market.time(_self_)[](#binance.futures.market.time "Permalink to this definition")

  

**Check Server Time**

_Test connectivity to the Rest API and get the current server time._

API endpoint

`GET /fapi/v1/time`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#check-server-time](https://binance-docs.github.io/apidocs/futures/en/#check-server-time)

  

binance.futures.market.top\_long\_short\_position\_ratio(_self_, _symbol: str_, _period: str_, _\*\*kwargs_)[](#binance.futures.market.top_long_short_position_ratio "Permalink to this definition")

  

**Get top long short position ratio.**

API endpoint

`GET /futures/data/topLongShortPositionRatio`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#top-trader-long-short-ratio-positions](https://binance-docs.github.io/apidocs/futures/en/#top-trader-long-short-ratio-positions)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

binance.futures.market.trades(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.futures.market.trades "Permalink to this definition")

  

**Get Recent Market Trades**

API endpoint

`GET /fapi/v1/trades`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#recent-trades-list](https://binance-docs.github.io/apidocs/futures/en/#recent-trades-list)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    

  

Module contents[](#module-binance.futures "Permalink to this headline")
------------------------------------------------------------------------

_class_ binance.futures.Futures(_key\=None_, _secret\=None_, _\*\*kwargs_)[](#binance.futures.Futures "Permalink to this definition")

Bases: [`binance.api.API`](binance.html#binance.api.API "binance.api.API")

account(_\*\*kwargs_)[](#binance.futures.Futures.account "Permalink to this definition")

  

**Account Information V2 (USER\_DATA)**

_Get current account information_

API endpoint

`GET /fapi/v2/account`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#account-information-v2-user\_data](https://binance-docs.github.io/apidocs/futures/en/#account-information-v2-user_data)

Parameters

**recvWindow** – optional int

  

adl\_quantile(_\*\*kwargs_)[](#binance.futures.Futures.adl_quantile "Permalink to this definition")

  

**Position ADL Quantile Estimation (USER\_DATA)**

_Get Position ADL Quantile Estimation_

API endpoint

`GET /fapi/v1/adlQuantile`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#position-adl-quantile-estimation-user\_data](https://binance-docs.github.io/apidocs/futures/en/#position-adl-quantile-estimation-user_data)

Parameters

*   **symbol** – optional string
    
*   **recvWindow** – optional int
    

**Notes**

*   Values update every 30s.
    
*   Values 0, 1, 2, 3, 4 shows the queue position and possibility of ADL from low to high.
    
*   For positions of the symbol are in One-way Mode or isolated margined in Hedge Mode, “LONG”, “SHORT”, and “BOTH” will be returned to show the positions’ adl quantiles of different position sides.
    
*   If the positions of the symbol are crossed margined in Hedge Mode:
    
    *   “HEDGE” as a sign will be returned instead of “BOTH”
        
    
*   A same value caculated on unrealized pnls on long and short sides’ positions will be shown for “LONG” and “SHORT” when there are positions in both of long and short sides.
    

  

agg\_trades(_symbol: str_, _\*\*kwargs_)[](#binance.futures.Futures.agg_trades "Permalink to this definition")

  

**Compressed/Aggregate Trades List**

_Get compressed, aggregate market trades. Market trades that fill at the time, from the same order, with the same price will have the quantity aggregated._

API endpoint

`GET /fapi/v1/aggTrades`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#compressed-aggregate-trades-list](https://binance-docs.github.io/apidocs/futures/en/#compressed-aggregate-trades-list)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **formId** – optional int; ID to get aggregate trades from INCLUSIVE.
    
*   **startTime** – optional int; timestamp in ms to get aggregate trades from INCLUSIVE.
    
*   **endTime** – optional int; timestamp in ms to get aggregate trades from INCLUSIVE.
    

  

api\_trading\_status(_\*\*kwargs_)[](#binance.futures.Futures.api_trading_status "Permalink to this definition")

  

**User API Trading Quantitative Rules Indicators (USER\_DATA)**

_Get User API Trading Quantitative Rules Indicators_

API endpoint

`GET /fapi/v1/apiTradingStatus`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#user-api-trading-quantitative-rules-indicators-user\_data](https://binance-docs.github.io/apidocs/futures/en/#user-api-trading-quantitative-rules-indicators-user_data)

Parameters

*   **symbol** – optional string
    
*   **recvWindow** – optional int
    

  

asset\_Index(_symbol: Optional\[str\] \= None_)[](#binance.futures.Futures.asset_Index "Permalink to this definition")

  

**Get asset index for Multi-Assets mode**

API endpoint

`GET /fapi/v1/assetIndex`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#multi-assets-mode-asset-index](https://binance-docs.github.io/apidocs/futures/en/#multi-assets-mode-asset-index)

Parameters

**symbol** – optional string; Asset pair in multi asset mode (ex: BTCUSD).

  

balance(_\*\*kwargs_)[](#binance.futures.Futures.balance "Permalink to this definition")

  

**Futures Account Balance V2 (USER\_DATA)**

_Get current account balance_

API endpoint

`GET /fapi/v2/balance`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#futures-account-balance-v2-user\_data](https://binance-docs.github.io/apidocs/futures/en/#futures-account-balance-v2-user_data)

Parameters

**recvWindow** – optional int

  

blvt\_kline(_symbol: str_, _interval: str_, _\*\*kwargs_)[](#binance.futures.Futures.blvt_kline "Permalink to this definition")

  

**Get Historical BLVT NAV Kline**

API endpoint

`GET /fapi/v1/lvtKlines`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#historical-blvt-nav-kline-candlestick](https://binance-docs.github.io/apidocs/futures/en/#historical-blvt-nav-kline-candlestick)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    

  

book\_ticker(_symbol: Optional\[str\] \= None_)[](#binance.futures.Futures.book_ticker "Permalink to this definition")

  

**Best price/qty on the order book for a symbol or symbols.**

API endpoint

`GET /fapi/v1/ticker/bookTicker`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#symbol-order-book-ticker](https://binance-docs.github.io/apidocs/futures/en/#symbol-order-book-ticker)

Parameters

**symbol** – optional string; the trading symbol.

**Notes**

*   If the symbol is not sent, bookTickers for all symbols will be returned in an array.
    

  

cancel\_batch\_order(_symbol: str_, _orderIdList: list_, _origClientOrderIdList: list_, _\*\*kwargs_)[](#binance.futures.Futures.cancel_batch_order "Permalink to this definition")

  

**Cancel Multiple Orders (TRADE)**

_Cancel a new batch order_

API endpoint

`DELETE /fapi/v1/batchOrders`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#cancel-multiple-orders-trade](https://binance-docs.github.io/apidocs/futures/en/#cancel-multiple-orders-trade)

Parameters

*   **symbol** – string
    
*   **orderIdList** – int list; max length 10 e.g. \[1234567, 2345678\]
    
*   **origClientOrderIdList** – string list; max length 10 e.g. \[“my\_id\_1”, “my\_id\_2”\], encode the double quotes. No space after comma.
    
*   **recvWindow** – optional int
    

**Notes**

*   Either orderIdList or origClientOrderIdList must be sent.
    

  

cancel\_open\_orders(_symbol: str_, _\*\*kwargs_)[](#binance.futures.Futures.cancel_open_orders "Permalink to this definition")

  

**Cancel All Open Orders (TRADE)**

API endpoint

`DELETE /fapi/v1/allOpenOrders`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#cancel-all-open-orders-trade](https://binance-docs.github.io/apidocs/futures/en/#cancel-all-open-orders-trade)

Parameters

*   **symbol** – string
    
*   **recvWindow** – optional int; the value cannot be greater than 60000.
    

  

cancel\_order(_symbol: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.futures.Futures.cancel_order "Permalink to this definition")

  

**Cancel Order (TRADE)**

_Cancel an active order._

API endpoint

`DELETE /fapi/v1/order`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#cancel-order-trade](https://binance-docs.github.io/apidocs/futures/en/#cancel-order-trade)

Parameters

*   **symbol** – string
    
*   **orderId** – optional int
    
*   **origClientOrderId** – optional string
    
*   **newClientOrderId** – optional string
    
*   **recvWindow** – optional int
    

  

change\_leverage(_symbol: str_, _leverage: int_, _\*\*kwargs_)[](#binance.futures.Futures.change_leverage "Permalink to this definition")

  

**Change Initial Leverage (TRADE)**

_Change user’s initial leverage of specific symbol market._

API endpoint

`POST /fapi/v1/leverage`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#change-initial-leverage-trade](https://binance-docs.github.io/apidocs/futures/en/#change-initial-leverage-trade)

Parameters

*   **symbol** – string
    
*   **leverage** – int; target initial leverage: int from 1 to 125.
    
*   **recvWindow** – optional int; the value cannot be greater than 60000.
    

  

change\_margin\_type(_symbol: str_, _marginType: str_, _\*\*kwargs_)[](#binance.futures.Futures.change_margin_type "Permalink to this definition")

  

**Change margin type (TRADE)**

_Change user’s margin type of specific symbol market._

API endpoint

`POST /fapi/v1/marginType`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#change-margin-type-trade](https://binance-docs.github.io/apidocs/futures/en/#change-margin-type-trade)

Parameters

*   **symbol** – string
    
*   **marginType** – string; ISOLATED, CROSSED.
    
*   **recvWindow** – optional int; the value cannot be greater than 60000.
    

  

change\_multi\_asset\_mode(_multiAssetsMargin: str_, _\*\*kwargs_)[](#binance.futures.Futures.change_multi_asset_mode "Permalink to this definition")

  

**Change Multi-Assets Mode (TRADE)**

_Change user’s Multi-Assets mode (Multi-Assets Mode or Single-Asset Mode) on Every symbol_

API endpoint

`POST /fapi/v1/multiAssetsMargin`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#change-multi-assets-mode-trade](https://binance-docs.github.io/apidocs/futures/en/#change-multi-assets-mode-trade)

Parameters

*   **multiAssetsMargin** – string; “true”: Multi-Assets Mode; “false”: Single-Asset Mode
    
*   **recvWindow** – optional int
    

  

change\_position\_mode(_dualSidePosition: str_, _\*\*kwargs_)[](#binance.futures.Futures.change_position_mode "Permalink to this definition")

  

**Change Position Mode (TRADE)**

_Change user’s position mode (Hedge Mode or One-way Mode) on EVERY symbol_

API endpoint

`POST /fapi/v1/positionSide/dual`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#change-position-mode-trade](https://binance-docs.github.io/apidocs/futures/en/#change-position-mode-trade)

Parameters

*   **dualSidePosition** – string
    
*   **recvWindow** – optional int
    

  

close\_listen\_key(_listenKey: str_)[](#binance.futures.Futures.close_listen_key "Permalink to this definition")

  

**Close a ListenKey (USER\_STREAM)**

API endpoint

`DELETE /fapi/v1/listenKey`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#close-user-data-stream-user\_stream](https://binance-docs.github.io/apidocs/futures/en/#close-user-data-stream-user_stream)

Parameters

**listenKey** – string

  

commission\_rate(_symbol: str_, _\*\*kwargs_)[](#binance.futures.Futures.commission_rate "Permalink to this definition")

  

**User Commission Rate (USER\_DATA)**

_Get commission rate of symbol_

API endpoint

`GET /fapi/v1/commissionRate`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#user-commission-rate-user\_data](https://binance-docs.github.io/apidocs/futures/en/#user-commission-rate-user_data)

Parameters

*   **symbol** – string
    
*   **recvWindow** – optional int
    

  

continuous\_klines(_pair: str_, _contractType: str_, _interval: str_, _\*\*kwargs_)[](#binance.futures.Futures.continuous_klines "Permalink to this definition")

  

**Continuous Kline/Candlestick Data**

_Kline/candlestick bars for a specific contract type. Klines are uniquely identified by their open time._

API endpoint

`GET /fapi/v1/continuousKlines`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#continuous-contract-kline-candlestick-data](https://binance-docs.github.io/apidocs/futures/en/#continuous-contract-kline-candlestick-data)

Parameters

*   **pair** – string; the trading pair.
    
*   **contractType** – string; PERPETUAL, CURRENT\_MONTH, NEXT\_MONTH, CURRENT\_QUARTER, NEXT\_QUARTER.
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

  

countdown\_cancel\_order(_symbol: str_, _countdownTime: int_, _\*\*kwargs_)[](#binance.futures.Futures.countdown_cancel_order "Permalink to this definition")

  

**Auto-Cancel All Open Orders (TRADE)**

_Cancel all open orders of the specified symbol at the end of the specified countdown._

API endpoint

`POST /fapi/v1/countdownCancelAll`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#auto-cancel-all-open-orders-trade](https://binance-docs.github.io/apidocs/futures/en/#auto-cancel-all-open-orders-trade)

Parameters

*   **symbol** – string
    
*   **countdownTime** – int list; countdown time, 1000 for 1 second. 0 to cancel the timer.
    
*   **recvWindow** – optional int
    

**Notes**

*   The endpoint should be called repeatedly as heartbeats so that the existing countdown time can be canceled and replaced by a new one.
    
*   Example usage:
    
    *   Call this endpoint at 30s intervals with an countdownTime of 120000 (120s).
        
    *   If this endpoint is not called within 120 seconds, all your orders of the specified symbol will be automatically canceled.
        
    *   If this endpoint is called with an countdownTime of 0, the countdown timer will be stopped.
        
    
*   The system will check all countdowns approximately every 10 milliseconds, so please note that sufficient redundancy should be considered when using this function.
    
*   We do not recommend setting the countdown time to be too precise or too small.
    

depth(_symbol: str_, _\*\*kwargs_)[](#binance.futures.Futures.depth "Permalink to this definition")

  

**Get Orderbook**

API endpoint

`GET /fapi/v1/depth`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#order-book](https://binance-docs.github.io/apidocs/futures/en/#order-book)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **limit** – optional int; limit the results. Default 500, valid limits: \[5, 10, 20, 50, 100, 500, 1000\].
    

  

exchange\_info()[](#binance.futures.Futures.exchange_info "Permalink to this definition")

  

**Exchange Information**

_Current exchange trading rules and symbol information._

API endpoint

`GET /fapi/v1/exchangeInfo`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#exchange-information](https://binance-docs.github.io/apidocs/futures/en/#exchange-information)

  

force\_orders(_\*\*kwargs_)[](#binance.futures.Futures.force_orders "Permalink to this definition")

  

**User’s Force Orders (USER\_DATA)**

_Get User’s Force Orders_

API endpoint

`GET /fapi/v1/forceOrders`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#user-39-s-force-orders-user\_data](https://binance-docs.github.io/apidocs/futures/en/#user-39-s-force-orders-user_data)

Parameters

*   **symbol** – optional string
    
*   **autoCloseType** – optional string; “LIQUIDATION” for liquidation orders, “ADL” for ADL orders.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    
*   **Limit** – optional int; default 50, max 100.
    
*   **recvWindow** – optional int
    

**Notes**

*   If “autoCloseType” is not sent, orders with both of the types will be returned
    
*   If “startTime” is not sent, data within 7 days before “endTime” can be queried
    

  

funding\_rate(_symbol: str_, _\*\*kwargs_)[](#binance.futures.Futures.funding_rate "Permalink to this definition")

  

[\*\*](#id3)Funding Rate History

API endpoint

`GET /fapi/v1/fundingRate`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#get-funding-rate-history](https://binance-docs.github.io/apidocs/futures/en/#get-funding-rate-history)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent limit datas are returned.
    
*   If the number of data between startTime and endTime is larger than limit, return as startTime + limit.
    
*   In ascending order.
    

  

get\_account\_trades(_symbol: str_, _\*\*kwargs_)[](#binance.futures.Futures.get_account_trades "Permalink to this definition")

  

**Account Trade List (USER\_DATA)**

_Get trades for a specific account and symbol._

API endpoint

`GET /fapi/v1/userTrades`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#account-trade-list-user\_data](https://binance-docs.github.io/apidocs/futures/en/#account-trade-list-user_data)

Parameters

*   **symbol** – string
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    
*   **fromId** – optional int; trade ID to fetch from, default gets most recent trades.
    
*   **limit** – optional int; default: 500, max: 1000.
    
*   **recvWindow** – optional int
    

**Notes**

*   If startTime and endTime are both not sent, then the last 7 days’ data will be returned.
    
*   The time between startTime and endTime cannot be longer than 7 days.
    
*   The parameter fromId cannot be sent with startTime or endTime.
    

  

get\_all\_orders(_symbol: str_, _\*\*kwargs_)[](#binance.futures.Futures.get_all_orders "Permalink to this definition")

  

**All Orders (USER\_DATA)**

_Get all account orders; active, canceled, or filled._

API endpoint

`GET /fapi/v1/allOrders`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#all-orders-user\_data](https://binance-docs.github.io/apidocs/futures/en/#all-orders-user_data)

Parameters

*   **symbol** – string
    
*   **orderId** – optional int
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    
*   **limit** – optional int
    
*   **recvWindow** – optional int; the value cannot be greater than 60000.
    

  

get\_income\_history(_\*\*kwargs_)[](#binance.futures.Futures.get_income_history "Permalink to this definition")

  

**Get Income History (USER\_DATA)**

_Get trades for a specific account and symbol._

API endpoint

`GET /fapi/v1/income`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#get-income-history-user\_data](https://binance-docs.github.io/apidocs/futures/en/#get-income-history-user_data)

Parameters

*   **symbol** – optional string
    
*   **incomeType** – optional string; “TRANSFER”, “WELCOME\_BONUS”, “REALIZED\_PNL”, “FUNDING\_FEE”, “COMMISSION” and “INSURANCE\_CLEAR”.
    
*   **startTime** – optional int; timestamp in ms to get funding from INCLUSIVE.
    
*   **endTime** – optional int; timestamp in ms to get funding from INCLUSIVE.
    
*   **limit** – optional int; default: 100, max: 1000.
    
*   **recvWindow** – optional int
    

**Notes**

*   If neither startTime nor endTime is sent, the recent 7-day data will be returned.
    
*   If incomeType is not sent, all kinds of flow will be returned
    
*   “trandId” is unique in the same incomeType for a user
    

get\_multi\_asset\_mode(_\*\*kwargs_)[](#binance.futures.Futures.get_multi_asset_mode "Permalink to this definition")

  

**Get Current Multi-Assets Mode (USER\_DATA)**

_Get user’s Multi-Assets mode (Multi-Assets Mode or Single-Asset Mode) on Every symbol_

API endpoint

`GET /fapi/v1/multiAssetsMargin`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#get-current-multi-assets-mode-user\_data](https://binance-docs.github.io/apidocs/futures/en/#get-current-multi-assets-mode-user_data)

Parameters

**recvWindow** – optional int

  

get\_open\_orders(_symbol: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.futures.Futures.get_open_orders "Permalink to this definition")

  

**Query Current Open Order (USER\_DATA)**

_Get all open orders on a symbol._

API endpoint

`GET /fapi/v1/openOrder`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#query-current-open-order-user\_data](https://binance-docs.github.io/apidocs/futures/en/#query-current-open-order-user_data)

Parameters

*   **symbol** – string
    
*   **orderId** – optional int
    
*   **origClientOrderId** – optional int
    
*   **recvWindow** – optional int; the value cannot be greater than 60000.
    

**Notes**

*   Either orderId or origClientOrderId must be sent
    
*   If the queried order has been filled or cancelled, the error message “Order does not exist” will be returned.
    

get\_orders(_\*\*kwargs_)[](#binance.futures.Futures.get_orders "Permalink to this definition")

  

**Current All Open Orders (USER\_DATA)**

_Get all open orders on a symbol. Careful when accessing this with no symbol._

_If the symbol is not sent, orders for all symbols will be returned in an array._

API endpoint

`GET /fapi/v1/openOrders`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#current-all-open-orders-user\_data](https://binance-docs.github.io/apidocs/futures/en/#current-all-open-orders-user_data)

Parameters

*   **symbol** – optional string
    
*   **recvWindow** – optional int; the value cannot be greater than 60000.
    

  

get\_position\_margin\_history(_symbol: str_, _\*\*kwargs_)[](#binance.futures.Futures.get_position_margin_history "Permalink to this definition")

  

**Get Position Margin Change History (TRADE)**

_Get position margin history on a symbol._

API endpoint

`GET /fapi/v1/positionMargin/history`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#get-position-margin-change-history-trade](https://binance-docs.github.io/apidocs/futures/en/#get-position-margin-change-history-trade)

Parameters

*   **symbol** – string
    
*   **type** – optional int; 1: Add position margin, 2: Reduce position margin.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    
*   **limit** – optional int; default: 500.
    
*   **recvWindow** – optional int
    

  

get\_position\_mode(_\*\*kwargs_)[](#binance.futures.Futures.get_position_mode "Permalink to this definition")

  

**Get Current Position Mode (USER\_DATA)**

_Get user’s position mode (Hedge Mode or One-way Mode) on EVERY symbol_

API endpoint

`GET /fapi/v1/positionSide/dual`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#get-current-position-mode-user\_data](https://binance-docs.github.io/apidocs/futures/en/#get-current-position-mode-user_data)

Parameters

**recvWindow** – optional int

  

get\_position\_risk(_\*\*kwargs_)[](#binance.futures.Futures.get_position_risk "Permalink to this definition")

  

**Position Information V2 (USER\_DATA)**

_Get current position information._

API endpoint

`GET /fapi/v2/positionRisk`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#position-information-v2-user\_data](https://binance-docs.github.io/apidocs/futures/en/#position-information-v2-user_data)

Parameters

*   **symbol** – string
    
*   **recvWindow** – optional int
    

  

historical\_trades(_symbol: str_, _\*\*kwargs_)[](#binance.futures.Futures.historical_trades "Permalink to this definition")

  

**Old Trade Lookup**

_Get older market historical trades._

API endpoint

`GET /fapi/v1/historicalTrades`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#old-trades-lookup-market\_data](https://binance-docs.github.io/apidocs/futures/en/#old-trades-lookup-market_data)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **formId** – optional int; trade ID to fetch from. Default gets most recent trades.
    

  

index\_info(_symbol: Optional\[str\] \= None_)[](#binance.futures.Futures.index_info "Permalink to this definition")

  

**Get Index Composite**

API endpoint

`GET /fapi/v1/indexInfo`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#composite-index-symbol-information](https://binance-docs.github.io/apidocs/futures/en/#composite-index-symbol-information)

Parameters

**symbol** – optional string; the trading symbol.

**Notes**

*   Only for composite index symbols.
    

  

index\_price\_klines(_pair: str_, _interval: str_, _\*\*kwargs_)[](#binance.futures.Futures.index_price_klines "Permalink to this definition")

  

**Kline/Candlestick Data for the index price of a pair.**

_Klines are uniquely identified by their open time._

API endpoint

`GET /fapi/v1/indexPriceKlines`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#index-price-kline-candlestick-data](https://binance-docs.github.io/apidocs/futures/en/#index-price-kline-candlestick-data)

Parameters

*   **pair** – string; the trading pair.
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

  

klines(_symbol: str_, _interval: str_, _\*\*kwargs_)[](#binance.futures.Futures.klines "Permalink to this definition")

  

**Kline/Candlestick Data**

_Kline/candlestick bars for a symbol. Klines are uniquely identified by their open time._

API endpoint

`GET /fapi/v1/klines`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#kline-candlestick-data](https://binance-docs.github.io/apidocs/futures/en/#kline-candlestick-data)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

  

leverage\_brackets(_\*\*kwargs_)[](#binance.futures.Futures.leverage_brackets "Permalink to this definition")

  

**Notional and Leverage Brackets (USER\_DATA)**

_Get notional and leverage bracket._

API endpoint

`GET /fapi/v1/leverageBracket`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#notional-and-leverage-brackets-user\_data](https://binance-docs.github.io/apidocs/futures/en/#notional-and-leverage-brackets-user_data)

Parameters

*   **symbol** – optional string
    
*   **recvWindow** – optional int
    

  

long\_short\_account\_ratio(_symbol: str_, _period: str_, _\*\*kwargs_)[](#binance.futures.Futures.long_short_account_ratio "Permalink to this definition")

  

**Get top long short account ratio.**

API endpoint

`GET /futures/data/globalLongShortAccountRatio`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#long-short-ratio](https://binance-docs.github.io/apidocs/futures/en/#long-short-ratio)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

mark\_price(_symbol: str_)[](#binance.futures.Futures.mark_price "Permalink to this definition")

  

**Mark Price and Funding Rate**

API endpoint

`GET /fapi/v1/premiumIndex`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#mark-price](https://binance-docs.github.io/apidocs/futures/en/#mark-price)

Parameters

**symbol** – string; the trading symbol.

  

mark\_price\_klines(_symbol: str_, _interval: str_, _\*\*kwargs_)[](#binance.futures.Futures.mark_price_klines "Permalink to this definition")

  

**Kline/candlestick bars for the mark price of a symbol.**

_Klines are uniquely identified by their open time._

API endpoint

`GET /fapi/v1/markPriceKlines`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#mark-price-kline-candlestick-data](https://binance-docs.github.io/apidocs/futures/en/#mark-price-kline-candlestick-data)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

  

modify\_isolated\_position\_margin(_symbol: str_, _amount: float_, _type: int_, _\*\*kwargs_)[](#binance.futures.Futures.modify_isolated_position_margin "Permalink to this definition")

  

**Modify Isolated Position Margin (TRADE)**

API endpoint

`POST /fapi/v1/positionMargin`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#modify-isolated-position-margin-trade](https://binance-docs.github.io/apidocs/futures/en/#modify-isolated-position-margin-trade)

Parameters

*   **symbol** – string
    
*   **amount** – float
    
*   **type** – int; 1: Add position margin, 2: Reduce position margin
    
*   **positionSide** – optional string; default BOTH for One-way Mode, LONG or SHORT for Hedge Mode. It must be sent with Hedge Mode.
    
*   **recvWindow** – optional int; the value cannot be greater than 60000.
    

  

new\_batch\_order(_batchOrders: list_)[](#binance.futures.Futures.new_batch_order "Permalink to this definition")

  

**Place Multiple Orders (TRADE)**

_Post a new batch order_

API endpoint

`POST /fapi/v1/batchOrders`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#place-multiple-orders-trade](https://binance-docs.github.io/apidocs/futures/en/#place-multiple-orders-trade)

Parameters

*   **symbol** – string
    
*   **side** – string
    
*   **type** – string
    
*   **positionSide** – optional string. Default BOTH for One-way Mode; LONG or SHORT for Hedge Mode. It must be passed in Hedge Mode.
    
*   **timeInForce** – optional string
    
*   **quantity** – optional float
    
*   **reduceOnly** – optional string
    
*   **price** – optional float
    
*   **newClientOrderId** – optional string. An unique ID among open orders. Automatically generated if not sent.
    
*   **stopPrice** – optional float. Use with STOP/STOP\_MARKET or TAKE\_PROFIT/TAKE\_PROFIT\_MARKET orders.
    
*   **closePosition** – optional string. true or false; Close-All, use with STOP\_MARKET or TAKE\_PROFIT\_MARKET.
    
*   **activationPrice** – optional float. Use with TRAILING\_STOP\_MARKET orders, default is the latest price (supporting different workingType).
    
*   **callbackRate** – optional float. Use with TRAILING\_STOP\_MARKET orders, min 0.1, max 5 where 1 for 1%.
    
*   **workingType** – optional string. stopPrice triggered by: “MARK\_PRICE”, “CONTRACT\_PRICE”. Default “CONTRACT\_PRICE”.
    
*   **priceProtect** – optional string. “TRUE” or “FALSE”, default “FALSE”. Use with STOP/STOP\_MARKET or TAKE\_PROFIT/TAKE\_PROFIT\_MARKET orders.
    
*   **newOrderRespType** – optional float. “ACK” or “RESULT”, default “ACK”.
    
*   **recvWindow** – optional int
    

  

**Notes**

*   Batch orders are processed concurrently, and the order of matching is not guaranteed.
    
*   The order of returned contents for batch orders is the same as the order of the order list.
    
    *   batchOrders (list): order list. Max 5 orders
        
    
*   batchOrders is the list of order parameters in JSON
    
*   example:
    
    batchOrders = {
    
    “batchOrders”: \[
    
    {
    
    “symbol”:”BTCUSDT”, “side”: “SELL”, “type”: “LIMIT”, “quantity”: “0.001”, “timeInForce”: “GTC”, “reduceOnly”: “false”, “price”: “9563.51”
    
    }, {
    
    > “symbol”:”BTCUSDT”, “side”: “SELL”, “type”: “LIMIT”, “quantity”: “0.001”, “timeInForce”: “GTC”, “reduceOnly”: “false”, “price”: “9613.51”
    
    }
    

  

new\_listen\_key()[](#binance.futures.Futures.new_listen_key "Permalink to this definition")

  

**Create a ListenKey (USER\_STREAM)**

API endpoint

`POST /fapi/v1/listenKey`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#start-user-data-stream-user\_stream](https://binance-docs.github.io/apidocs/futures/en/#start-user-data-stream-user_stream)

  

new\_order(_symbol: str_, _side: str_, _type: str_, _\*\*kwargs_)[](#binance.futures.Futures.new_order "Permalink to this definition")

  

**New Order (TRADE)**

_Send a new order_

API endpoint

`POST /fapi/v1/order`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#new-order-trade](https://binance-docs.github.io/apidocs/futures/en/#new-order-trade)

Parameters

*   **symbol** – string
    
*   **side** – string
    
*   **type** – string
    
*   **positionSide** – optional string. Default BOTH for One-way Mode; LONG or SHORT for Hedge Mode. It must be passed in Hedge Mode.
    
*   **timeInForce** – optional string
    
*   **quantity** – optional float
    
*   **reduceOnly** – optional string
    
*   **price** – optional float
    
*   **newClientOrderId** – optional string. An unique ID among open orders. Automatically generated if not sent.
    
*   **stopPrice** – optional float. Use with STOP/STOP\_MARKET or TAKE\_PROFIT/TAKE\_PROFIT\_MARKET orders.
    
*   **closePosition** – optional string. true or false; Close-All, use with STOP\_MARKET or TAKE\_PROFIT\_MARKET.
    
*   **activationPrice** – optional float. Use with TRAILING\_STOP\_MARKET orders, default is the latest price (supporting different workingType).
    
*   **callbackRate** – optional float. Use with TRAILING\_STOP\_MARKET orders, min 0.1, max 5 where 1 for 1%.
    
*   **workingType** – optional string. stopPrice triggered by: “MARK\_PRICE”, “CONTRACT\_PRICE”. Default “CONTRACT\_PRICE”.
    
*   **priceProtect** – optional string. “TRUE” or “FALSE”, default “FALSE”. Use with STOP/STOP\_MARKET or TAKE\_PROFIT/TAKE\_PROFIT\_MARKET orders.
    
*   **newOrderRespType** – optional float. “ACK” or “RESULT”, default “ACK”.
    
*   **recvWindow** – optional int
    

  

new\_order\_test(_symbol: str_, _side: str_, _type: str_, _\*\*kwargs_)[](#binance.futures.Futures.new_order_test "Permalink to this definition")

  

**New Test Order (TRADE)**

_Send a new test order_

API endpoint

`POST /fapi/v1/order/test`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#new-order-trade](https://binance-docs.github.io/apidocs/futures/en/#new-order-trade)

Parameters

*   **symbol** – string
    
*   **side** – string
    
*   **type** – string
    
*   **positionSide** – optional string. Default BOTH for One-way Mode; LONG or SHORT for Hedge Mode. It must be passed in Hedge Mode.
    
*   **timeInForce** – optional string
    
*   **quantity** – optional float
    
*   **reduceOnly** – optional string
    
*   **price** – optional float
    
*   **newClientOrderId** – optional string. An unique ID among open orders. Automatically generated if not sent.
    
*   **stopPrice** – optional float. Use with STOP/STOP\_MARKET or TAKE\_PROFIT/TAKE\_PROFIT\_MARKET orders.
    
*   **closePosition** – optional string. true or false; Close-All, use with STOP\_MARKET or TAKE\_PROFIT\_MARKET.
    
*   **activationPrice** – optional float. Use with TRAILING\_STOP\_MARKET orders, default is the latest price (supporting different workingType).
    
*   **callbackRate** – optional float. Use with TRAILING\_STOP\_MARKET orders, min 0.1, max 5 where 1 for 1%.
    
*   **workingType** – optional string. stopPrice triggered by: “MARK\_PRICE”, “CONTRACT\_PRICE”. Default “CONTRACT\_PRICE”.
    
*   **priceProtect** – optional string. “TRUE” or “FALSE”, default “FALSE”. Use with STOP/STOP\_MARKET or TAKE\_PROFIT/TAKE\_PROFIT\_MARKET orders.
    
*   **newOrderRespType** – optional float. “ACK” or “RESULT”, default “ACK”.
    
*   **recvWindow** – optional int
    

  

open\_interest(_symbol: str_)[](#binance.futures.Futures.open_interest "Permalink to this definition")

  

**Get present open interest of a specific symbol.**

API endpoint

`GET /fapi/v1/openInterest`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#open-interest](https://binance-docs.github.io/apidocs/futures/en/#open-interest)

Parameters

**symbol** – string; the trading symbol.

  

open\_interest\_hist(_symbol: str_, _period: str_, _\*\*kwargs_)[](#binance.futures.Futures.open_interest_hist "Permalink to this definition")

  

**Get historical open interest of a specific symbol.**

API endpoint

`GET /futures/data/openInterestHist`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#open-interest-statistics](https://binance-docs.github.io/apidocs/futures/en/#open-interest-statistics)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”.
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

ping()[](#binance.futures.Futures.ping "Permalink to this definition")

  

**Test Connectivity**

_Test connectivity to the Rest API._

API endpoint

`GET /fapi/v1/ping`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#test-connectivity](https://binance-docs.github.io/apidocs/futures/en/#test-connectivity)

  

query\_order(_symbol: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.futures.Futures.query_order "Permalink to this definition")

  

**Query Order (USER\_DATA)**

_Check an order’s status_

API endpoint

`GET /fapi/v1/order`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#query-order-user\_data](https://binance-docs.github.io/apidocs/futures/en/#query-order-user_data)

Parameters

*   **symbol** – string
    
*   **orderId** – optional int
    
*   **origClientOrderId** – optional string
    
*   **recvWindow** – optional int
    

  

renew\_listen\_key(_listenKey: str_)[](#binance.futures.Futures.renew_listen_key "Permalink to this definition")

  

**Ping/Keep-alive a ListenKey (USER\_STREAM)**

API endpoint

`PUT /fapi/v1/listenKey`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#keepalive-user-data-stream-user\_stream](https://binance-docs.github.io/apidocs/futures/en/#keepalive-user-data-stream-user_stream)

Parameters

**listenKey** – string

  

taker\_long\_short\_ratio(_symbol: str_, _period: str_, _\*\*kwargs_)[](#binance.futures.Futures.taker_long_short_ratio "Permalink to this definition")

  

**Get taker long short ratio.**

API endpoint

`GET /futures/data/takerlongshortRatio`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#taker-buy-sell-volume](https://binance-docs.github.io/apidocs/futures/en/#taker-buy-sell-volume)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

ticker\_24hr\_price\_change(_symbol: Optional\[str\] \= None_)[](#binance.futures.Futures.ticker_24hr_price_change "Permalink to this definition")

  

**24 hour rolling window price change statistics.**

_Careful when accessing this with no symbol._

_If the symbol is not sent, tickers for all symbols will be returned in an array._

API endpoint

`GET /fapi/v1/ticker/24hr`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#24hr-ticker-price-change-statistics](https://binance-docs.github.io/apidocs/futures/en/#24hr-ticker-price-change-statistics)

Parameters

**symbol** – string; the trading symbol.

  

ticker\_price(_symbol: Optional\[str\] \= None_)[](#binance.futures.Futures.ticker_price "Permalink to this definition")

  

**Latest price for a symbol or symbols.**

API endpoint

`GET /fapi/v1/ticker/price`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#symbol-price-ticker](https://binance-docs.github.io/apidocs/futures/en/#symbol-price-ticker)

Parameters

**symbol** – optional string; the trading symbol.

**Notes**

*   If the symbol is not sent, prices for all symbols will be returned in an array.
    

  

time()[](#binance.futures.Futures.time "Permalink to this definition")

  

**Check Server Time**

_Test connectivity to the Rest API and get the current server time._

API endpoint

`GET /fapi/v1/time`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#check-server-time](https://binance-docs.github.io/apidocs/futures/en/#check-server-time)

  

top\_long\_short\_position\_ratio(_symbol: str_, _period: str_, _\*\*kwargs_)[](#binance.futures.Futures.top_long_short_position_ratio "Permalink to this definition")

  

**Get top long short position ratio.**

API endpoint

`GET /futures/data/topLongShortPositionRatio`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#top-trader-long-short-ratio-positions](https://binance-docs.github.io/apidocs/futures/en/#top-trader-long-short-ratio-positions)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/futures/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

trades(_symbol: str_, _\*\*kwargs_)[](#binance.futures.Futures.trades "Permalink to this definition")

  

**Get Recent Market Trades**

API endpoint

`GET /fapi/v1/trades`

API doc

[https://binance-docs.github.io/apidocs/futures/en/#recent-trades-list](https://binance-docs.github.io/apidocs/futures/en/#recent-trades-list)

Parameters

*   **symbol** – string; the trading symbol.
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    

  

* * *

© Copyright 2021, Binance Futures.

Built with [Sphinx](https://www.sphinx-doc.org/) using a [theme](https://github.com/readthedocs/sphinx_rtd_theme) provided by [Read the Docs](https://readthedocs.org).

jQuery(function () { SphinxRtdTheme.Navigation.enable(true); });