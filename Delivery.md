  binance.delivery package — binance-futures-connector-python documentation          

[binance-futures-connector-python](index.html)

  

*   [binance.delivery package](#)
    *   [Submodules](#submodules)
    *   [binance.delivery.account module](#module-binance.delivery.account)
    *   [binance.delivery.data\_stream module](#module-binance.delivery.data_stream)
    *   [binance.delivery.market module](#module-binance.delivery.market)
    *   [Module contents](#module-binance.delivery)

[binance-futures-connector-python](index.html)

*   [](index.html)»
*   binance.delivery package
*   [View page source](_sources/binance.delivery.rst.txt)

* * *

binance.delivery package[](#binance-delivery-package "Permalink to this headline")
===================================================================================

Submodules[](#submodules "Permalink to this headline")
-------------------------------------------------------

binance.delivery.account module[](#module-binance.delivery.account "Permalink to this headline")
-------------------------------------------------------------------------------------------------

binance.delivery.account.account(_self_, _\*\*kwargs_)[](#binance.delivery.account.account "Permalink to this definition")

  

**Account Information (USER\_DATA)**

_Get current account information_

API endpoint

`GET /dapi/v1/account`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#account-information-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#account-information-user_data)

Parameters

**recvWindow** – optional int

**Notes**

*   For One-way Mode user, the “positions” will only show the “BOTH” positions
    
*   For Hedge Mode user, the “positions” will show “BOTH”, “LONG”, and “SHORT” positions.
    

  

binance.delivery.account.adl\_quantile(_self_, _\*\*kwargs_)[](#binance.delivery.account.adl_quantile "Permalink to this definition")

  

**Position ADL Quantile Estimation (USER\_DATA)**

_Get Position ADL Quantile Estimation_

API endpoint

`GET /dapi/v1/adlQuantile`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#position-adl-quantile-estimation-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#position-adl-quantile-estimation-user_data)

Parameters

*   **symbol** – optional string
    
*   **recvWindow** – optional int
    

**Notes**

*   Values update every 30s.
    
*   Values 0, 1, 2, 3, 4 shows the queue position and possibility of ADL from low to high.
    
*   For positions of the symbol are in One-way Mode or isolated margined in Hedge Mode, “LONG”, “SHORT”, and “BOTH” will be returned to show the positions’ adl quantiles of different position sides.
    
*   If the positions of the symbol are crossed margined in Hedge Mode:
    
*   “HEDGE” as a sign will be returned instead of “BOTH”;
    
*   A same value caculated on unrealized pnls on long and short sides’ positions will be shown for “LONG” and “SHORT” when there are positions in both of long and short sides.
    

  

binance.delivery.account.balance(_self_, _\*\*kwargs_)[](#binance.delivery.account.balance "Permalink to this definition")

  

**Futures Account Balance (USER\_DATA)**

_Get current account balance_

API endpoint

`GET /dapi/v1/balance`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#futures-account-balance-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#futures-account-balance-user_data)

Parameters

**recvWindow** – optional int

  

binance.delivery.account.cancel\_batch\_order(_self_, _symbol: str_, _orderIdList: list_, _origClientOrderIdList: list_, _\*\*kwargs_)[](#binance.delivery.account.cancel_batch_order "Permalink to this definition")

  

**Cancel Multiple Orders (TRADE)**

_Cancel a new batch order_

API endpoint

`DELETE /dapi/v1/batchOrders`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#cancel-multiple-orders-trade](https://binance-docs.github.io/apidocs/delivery/en/#cancel-multiple-orders-trade)

Parameters

*   **symbol** – string
    
*   **orderIdList** – int list, max length 10 e.g. \[1234567,2345678\]
    
*   **origClientOrderIdList** – string list, max length 10 e.g. \[“my\_id\_1”,”my\_id\_2”\], encode the double quotes. No space after comma.
    
*   **recvWindow** – optional int
    

**Notes**

*   Either orderIdList or origClientOrderIdList must be sent.
    

  

binance.delivery.account.cancel\_open\_orders(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.delivery.account.cancel_open_orders "Permalink to this definition")

  

**Cancel All Open Orders (TRADE)**

API endpoint

`DELETE /dapi/v1/allOpenOrders`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#cancel-all-open-orders-trade](https://binance-docs.github.io/apidocs/delivery/en/#cancel-all-open-orders-trade)

Parameters

*   **symbol** – string
    
*   **recvWindow** – optional int, the value cannot be greater than 60000
    

  

binance.delivery.account.cancel\_order(_self_, _symbol: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.delivery.account.cancel_order "Permalink to this definition")

  

**Cancel Order (TRADE)**

_Cancel an active order._

API endpoint

`DELETE /dapi/v1/order`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#cancel-order-trade](https://binance-docs.github.io/apidocs/delivery/en/#cancel-order-trade)

Parameters

*   **symbol** – string
    
*   **orderId** – optional string
    
*   **origClientOrderId** – optional string
    
*   **newClientOrderId** – optional string
    
*   **recvWindow** – optional int
    

  

binance.delivery.account.change\_leverage(_self_, _symbol: str_, _leverage: int_, _\*\*kwargs_)[](#binance.delivery.account.change_leverage "Permalink to this definition")

  

**Change Initial Leverage (TRADE)**

_Change user’s initial leverage in the specific symbol market._

_For Hedge Mode, LONG and SHORT positions of one symbol use the same initial leverage and share a total notional value._

API endpoint

`POST /dapi/v1/leverage`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#change-initial-leverage-trade](https://binance-docs.github.io/apidocs/delivery/en/#change-initial-leverage-trade)

Parameters

*   **symbol** – string
    
*   **leverage** – int; target initial leverage: int from 1 to 125
    
*   **recvWindow** – optional int
    

  

binance.delivery.account.change\_margin\_type(_self_, _symbol: str_, _marginType: str_, _\*\*kwargs_)[](#binance.delivery.account.change_margin_type "Permalink to this definition")

  

**Change Margin Type (TRADE)**

_Change user’s margin type in the specific symbol market.For Hedge Mode, LONG and SHORT positions of one symbol use the same margin type._

_With ISOLATED margin type, margins of the LONG and SHORT positions are isolated from each other._

API endpoint

`POST /dapi/v1/marginType`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#change-margin-type-trade](https://binance-docs.github.io/apidocs/delivery/en/#change-margin-type-trade)

Parameters

*   **symbol** – string
    
*   **leverage** – string; ISOLATED, CROSSED
    
*   **recvWindow** – optional int
    

  

binance.delivery.account.change\_position\_mode(_self_, _dualSidePosition: str_, _\*\*kwargs_)[](#binance.delivery.account.change_position_mode "Permalink to this definition")

  

**Change Position Mode (TRADE)**

_Change user’s position mode (Hedge Mode or One-way Mode) on EVERY symbol_

API endpoint

`POST /dapi/v1/positionSide/dual`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#change-position-mode-trade](https://binance-docs.github.io/apidocs/delivery/en/#change-position-mode-trade)

Parameters

*   **dualSidePosition** – string
    
*   **recvWindow** – optional int
    

  

binance.delivery.account.commission\_rate(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.delivery.account.commission_rate "Permalink to this definition")

  

**User Commission Rate (USER\_DATA)**

_Get commission rate of symbol_

API endpoint

`GET /dapi/v1/commissionRate`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#user-commission-rate-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#user-commission-rate-user_data)

Parameters

*   **symbol** – optional string
    
*   **recvWindow** – optional int
    

  

binance.delivery.account.countdown\_cancel\_order(_self_, _symbol: str_, _countdownTime: int_, _\*\*kwargs_)[](#binance.delivery.account.countdown_cancel_order "Permalink to this definition")

  

**Auto-Cancel All Open Orders (TRADE)**

_Cancel all open orders of the specified symbol at the end of the specified countdown._

API endpoint

`POST /dapi/v1/countdownCancelAll`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#auto-cancel-all-open-orders-trade](https://binance-docs.github.io/apidocs/delivery/en/#auto-cancel-all-open-orders-trade)

Parameters

*   **symbol** – string
    
*   **countdownTime** – int list, countdown time, 1000 for 1 second. 0 to cancel the timer
    
*   **recvWindow** – optional int
    

**Notes**

*   The endpoint should be called repeatedly as heartbeats so that the existing countdown time can be canceled and replaced by a new one.
    
*   Example usage:
    
    *   Call this endpoint at 30s intervals with an countdownTime of 120000 (120s).
        
    *   If this endpoint is not called within 120 seconds, all your orders of the specified symbol will be automatically canceled.
        
    *   If this endpoint is called with an countdownTime of 0, the countdown timer will be stopped.
        
    
*   The system will check all countdowns approximately every 10 milliseconds, so please note that sufficient redundancy should be considered when using this function.
    
*   We do not recommend setting the countdown time to be too precise or too small.
    

  

binance.delivery.account.force\_orders(_self_, _\*\*kwargs_)[](#binance.delivery.account.force_orders "Permalink to this definition")

  

**User’s Force Orders (USER\_DATA)**

_Get User’s Force Orders_

API endpoint

`GET /dapi/v1/forceOrders`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#user-39-s-force-orders-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#user-39-s-force-orders-user_data)

Parameters

*   **symbol** – optional string
    
*   **autoCloseType** – optional string; “LIQUIDATION” for liquidation orders, “ADL” for ADL orders.
    
*   **startTime** – optional string
    
*   **endTime** – optional string
    
*   **limit** – optional int; default 50, max 100
    
*   **recvWindow** – optional int
    

**Notes**

*   If “autoCloseType” is not sent, orders with both of the types will be returned
    
*   If “startTime” is not sent, data within 200 days before “endTime” can be queried
    

  

binance.delivery.account.get\_account\_trades(_self_, _\*\*kwargs_)[](#binance.delivery.account.get_account_trades "Permalink to this definition")

  

**Account Trade List (USER\_DATA)**

_Get trades for a specific account and symbol._

API endpoint

`GET /dapi/v1/userTrades`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#account-trade-list-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#account-trade-list-user_data)

Parameters

*   **symbol** – optional string
    
*   **pair** – optional string
    
*   **startTime** – optional string
    
*   **endTime** – optional string
    
*   **fromId** – optional int; trade ID to fetch from, default is to get the most recent trades.
    
*   **limit** – optional int; default 50, max 100
    
*   **recvWindow** – optional int
    

**Notes**

*   Either symbol or pair must be sent
    
*   Symbol and pair cannot be sent together
    
*   Pair and fromId cannot be sent together
    
*   If a pair is sent,tickers for all symbols of the pair will be returned
    
*   The parameter fromId cannot be sent with startTime or endTime
    

  

binance.delivery.account.get\_all\_orders(_self_, _\*\*kwargs_)[](#binance.delivery.account.get_all_orders "Permalink to this definition")

  

**All Orders (USER\_DATA)**

_Get all account orders; active, canceled, or filled._

API endpoint

`GET /dapi/v1/allOrders`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#all-orders-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#all-orders-user_data)

Parameters

*   **symbol** – string
    
*   **orderId** – optional int
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    
*   **limit** – optional int; default 50, max 100.
    
*   **recvWindow** – optional int; the value cannot be greater than 60000
    

  

binance.delivery.account.get\_income\_history(_self_, _\*\*kwargs_)[](#binance.delivery.account.get_income_history "Permalink to this definition")

  

**Get Income History (USER\_DATA)**

_Get trades for a specific account and symbol._

API endpoint

`GET /dapi/v1/income`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#get-income-history-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#get-income-history-user_data)

Parameters

*   **symbol** – optional string
    
*   **incomeType** – optional string; “TRANSFER”, “WELCOME\_BONUS”, “REALIZED\_PNL”, “FUNDING\_FEE”, “COMMISSION” and “INSURANCE\_CLEAR”
    
*   **startTime** – optional string; timestamp in ms to get funding from INCLUSIVE.
    
*   **endTime** – optional string; timestamp in ms to get funding from INCLUSIVE.
    
*   **limit** – optional int; default 50, max 100
    
*   **recvWindow** – optional int
    

**Notes**

*   If incomeType is not sent, all kinds of flow will be returned
    
*   “trandId” is unique in the same incomeType for a user
    

  

binance.delivery.account.get\_open\_orders(_self_, _symbol: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.delivery.account.get_open_orders "Permalink to this definition")

  

**Query Current Open Order (USER\_DATA)**

_Get all open orders on a symbol._

API endpoint

`GET /dapi/v1/openOrder`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#query-current-open-order-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#query-current-open-order-user_data)

Parameters

*   **symbol** – string
    
*   **orderId** – optional string
    
*   **origClientOrderId** – optional string
    
*   **recvWindow** – optional int, the value cannot be greater than 60000
    

**Notes**

*   Either orderId or origClientOrderId must be sent
    
*   If the queried order has been filled or cancelled, the error message “Order does not exist” will be returned.
    

  

binance.delivery.account.get\_orders(_self_, _\*\*kwargs_)[](#binance.delivery.account.get_orders "Permalink to this definition")

  

**Current All Open Orders (USER\_DATA)**

_Get all open orders on a symbol. Careful when accessing this with no symbol._

_If the symbol is not sent, orders for all symbols will be returned in an array._

API endpoint

`GET /dapi/v1/openOrders`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#current-all-open-orders-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#current-all-open-orders-user_data)

Parameters

*   **symbol** – string
    
*   **recvWindow** – optional int, the value cannot be greater than 60000
    

  

binance.delivery.account.get\_position\_margin\_history(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.delivery.account.get_position_margin_history "Permalink to this definition")

  

**Get Position Margin Change History (TRADE)**

_Get position margin history on a symbol._

API endpoint

`GET /dapi/v1/positionMargin/history`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#get-position-margin-change-history-trade](https://binance-docs.github.io/apidocs/delivery/en/#get-position-margin-change-history-trade)

Parameters

*   **symbol** – string
    
*   **type** – optional int; 1: Add position margin，2: Reduce position margin
    
*   **startTime** – optional string
    
*   **endTime** – optional string
    
*   **limit** – optional int; default 50
    
*   **recvWindow** – optional int
    

  

binance.delivery.account.get\_position\_mode(_self_, _\*\*kwargs_)[](#binance.delivery.account.get_position_mode "Permalink to this definition")

  

**Get Current Position Mode (USER\_DATA)**

_Get user’s position mode (Hedge Mode or One-way Mode) on EVERY symbol_

API endpoint

`GET /dapi/v1/positionSide/dual`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#get-current-position-mode-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#get-current-position-mode-user_data)

Parameters

**recvWindow** – optional int

  

binance.delivery.account.get\_position\_risk(_self_, _\*\*kwargs_)[](#binance.delivery.account.get_position_risk "Permalink to this definition")

  

**Position Information (USER\_DATA)**

_Get current position information._

API endpoint

`GET /dapi/v1/positionRisk`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#position-information-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#position-information-user_data)

Parameters

*   **symbol** – string
    
*   **recvWindow** – optional int
    

  

binance.delivery.account.leverage\_brackets(_self_, _symbol: Optional\[str\] \= None_, _pair: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.delivery.account.leverage_brackets "Permalink to this definition")

  

**Notional and Leverage Brackets (USER\_DATA)**

_Get notional and leverage bracket._

API endpoint

`GET /dapi/v1/leverageBracket`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#notional-bracket-for-pair-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#notional-bracket-for-pair-user_data)

API endpoint

`GET /dapi/v2/leverageBracket`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#notional-bracket-for-pair-user\_data-2](https://binance-docs.github.io/apidocs/delivery/en/#notional-bracket-for-pair-user_data-2)

Parameters

*   **symbol** – optional string
    
*   **pair** – optional string
    
*   **recvWindow** – optional int
    

  

binance.delivery.account.modify\_batch\_order(_self_, _batchOrders: list_)[](#binance.delivery.account.modify_batch_order "Permalink to this definition")

  

**Place Multiple Orders (TRADE)**

_Post a new batch order_

API endpoint

`PUT /dapi/v1/batchOrders`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#modify-multiple-orders-trade](https://binance-docs.github.io/apidocs/delivery/en/#modify-multiple-orders-trade)

Parameters

*   **batchOrders** – list
    
*   **recvWindow** – optional int
    

**Notes**

*   Paremeter rules are same with New Order
    
*   Batch orders are processed concurrently, and the order of matching is not guaranteed.
    
*   The order of returned contents for batch orders is the same as the order of the order list.
    
    batchOrders (list): order list. Max 5 orders
    
*   batchOrders is the list of order parameters in JSON
    

  

binance.delivery.account.modify\_isolated\_position\_margin(_self_, _symbol: str_, _amount: float_, _type: int_, _\*\*kwargs_)[](#binance.delivery.account.modify_isolated_position_margin "Permalink to this definition")

  

**Modify Isolated Position Margin (TRADE)**

API endpoint

`POST /dapi/v1/positionMargin`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#modify-isolated-position-margin-trade](https://binance-docs.github.io/apidocs/delivery/en/#modify-isolated-position-margin-trade)

Parameters

*   **symbol** – string
    
*   **amount** – float
    
*   **type** – int; 1: Add position margin，2: Reduce position margin
    
*   **positionSide** – optional string; default BOTH for One-way Mode, LONG or SHORT for Hedge Mode. It must be sent with Hedge Mode.
    
*   **recvWindow** – optional int
    

  

binance.delivery.account.modify\_order(_self_, _symbol: str_, _side: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.delivery.account.modify_order "Permalink to this definition")

  

**Modify Order (TRADE)**

_Order modify function, currently only LIMIT order modification is supported, modified orders will be reordered in the match queue._

API endpoint

`POST /dapi/v1/order`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#modify-order-trade](https://binance-docs.github.io/apidocs/delivery/en/#modify-order-trade)

Parameters

*   **symbol** – string
    
*   **side** – string
    
*   **orderId** – optional int
    
*   **origClientOrderId** – optional string
    
*   **quantity** – optional float
    
*   **price** – optional float
    
*   **recvWindow** – optional int
    

**Notes**

*   Either orderId or origClientOrderId must be sent, and the orderId will prevail if both are sent.
    
*   Either quantity or price must be sent.
    
*   If the modification will cause the order to be cancelled immediately, the modification request will be rejected, in this case the user can force the modification by sending both quantity and price parameters and let the the order be cancelled immediately. So if you want to ensure the success of the modification request, we strongly recommend sending both quantity and price parameters at the same, for example:
    
*   When the new order quantity in the modification request is less than the partially filled quantity, if the user only sends quantity then the modification will fail, if the user sends both quantity and price then the modification will be successful and the order will be cancelled immediately.
    
*   When the new order price in the modification request prevents the GTX order from becoming a pending order (post only), if the user only sends price then the modification will fail, if the user sends both quantity and price then the modification will be successful and the order will be cancelled immediately.
    

  

binance.delivery.account.new\_batch\_order(_self_, _batchOrders: list_)[](#binance.delivery.account.new_batch_order "Permalink to this definition")

  

**Place Multiple Orders (TRADE)**

_Post a new batch order_

API endpoint

`POST /dapi/v1/batchOrders`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#place-multiple-orders-trade](https://binance-docs.github.io/apidocs/delivery/en/#place-multiple-orders-trade)

Parameters

*   **batchOrders** – list
    
*   **recvWindow** – optional int
    

**Notes**

*   Paremeter rules are same with New Order
    
*   Batch orders are processed concurrently, and the order of matching is not guaranteed.
    
*   The order of returned contents for batch orders is the same as the order of the order list.
    
    batchOrders (list): order list. Max 5 orders
    
*   batchOrders is the list of order parameters in JSON
    

  

binance.delivery.account.new\_order(_self_, _symbol: str_, _side: str_, _type: str_, _\*\*kwargs_)[](#binance.delivery.account.new_order "Permalink to this definition")

  

**New Order (TRADE)**

_Send a new order_

API endpoint

`POST /dapi/v1/order`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#new-order-trade](https://binance-docs.github.io/apidocs/delivery/en/#new-order-trade)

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
    

  

binance.delivery.account.order\_modify\_history(_self_, _symbol: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.delivery.account.order_modify_history "Permalink to this definition")

  

**Get Order Modify History (USER\_DATA)**

_Get order modification history_

API endpoint

`GET /dapi/v1/orderAmendment`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#get-order-modify-history-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#get-order-modify-history-user_data)

Parameters

*   **symbol** – string
    
*   **orderId** – optional int
    
*   **origClientOrderId** – optional string
    
*   **startTime** – optional int; Timestamp in ms to get modification history from INCLUSIVE
    
*   **endTime** – optional int; Timestamp in ms to get modification history from INCLUSIVE
    
*   **limit** – optional int
    
*   **recvWindow** – optional int
    

  

binance.delivery.account.query\_order(_self_, _symbol: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.delivery.account.query_order "Permalink to this definition")

  

**Query Order (USER\_DATA)**

_Query a order_

API endpoint

`GET /dapi/v1/order`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#query-order-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#query-order-user_data)

Parameters

*   **symbol** – string
    
*   **orderId** – optional string
    
*   **origClientOrderId** – optional string
    
*   **recvWindow** – optional int
    

  

binance.delivery.data\_stream module[](#module-binance.delivery.data_stream "Permalink to this headline")
----------------------------------------------------------------------------------------------------------

binance.delivery.data\_stream.close\_listen\_key(_self_, _listenKey: str_)[](#binance.delivery.data_stream.close_listen_key "Permalink to this definition")

  

**Close a ListenKey (USER\_STREAM)**

API endpoint

`DELETE /dapi/v1/listenKey`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#close-user-data-stream-user\_stream](https://binance-docs.github.io/apidocs/delivery/en/#close-user-data-stream-user_stream)

Parameters

**listenKey** – string

  

binance.delivery.data\_stream.new\_listen\_key(_self_)[](#binance.delivery.data_stream.new_listen_key "Permalink to this definition")

  

**Create a ListenKey (USER\_STREAM)**

API endpoint

`POST /dapi/v1/listenKey`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#start-user-data-stream-user\_stream](https://binance-docs.github.io/apidocs/delivery/en/#start-user-data-stream-user_stream)

  

binance.delivery.data\_stream.renew\_listen\_key(_self_, _listenKey: str_)[](#binance.delivery.data_stream.renew_listen_key "Permalink to this definition")

**Ping/Keep-alive a ListenKey (USER\_STREAM)**

API endpoint

`PUT /dapi/v1/listenKey`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#keepalive-user-data-stream-user\_stream](https://binance-docs.github.io/apidocs/delivery/en/#keepalive-user-data-stream-user_stream)

Parameters

**listenKey** – string

  

binance.delivery.market module[](#module-binance.delivery.market "Permalink to this headline")
-----------------------------------------------------------------------------------------------

binance.delivery.market.agg\_trades(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.delivery.market.agg_trades "Permalink to this definition")

  

**Compressed/Aggregate Trades List**

_Get compressed, aggregate market trades. Market trades that fill at the time, from the same order, with the same price will have the quantity aggregated._

API endpoint

`GET /dapi/v1/aggTrades`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#compressed-aggregate-trades-list](https://binance-docs.github.io/apidocs/delivery/en/#compressed-aggregate-trades-list)

Parameters

*   **symbol** – string; the trading pair
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **formId** – optional int; trade ID to fetch from. Default gets most recent trades.
    
*   **startTime** – optional int; Timestamp in ms to get aggregate trades from INCLUSIVE.
    
*   **endTime** – optional int; Timestamp in ms to get aggregate trades until INCLUSIVE.
    

  

binance.delivery.market.basis(_self_, _pair: str_, _contractType: str_, _period: str_, _\*\*kwargs_)[](#binance.delivery.market.basis "Permalink to this definition")

  

**Get Index Composite**

API endpoint

`GET /futures/data/basis`

API doc

xshttps://binance-docs.github.io/apidocs/delivery/en/#basis-market-data

Parameters

*   **pair** – string; the trading pair
    
*   **contractType** – string; CURRENT\_QUARTER, NEXT\_QUARTER, PERPETUAL.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

binance.delivery.market.book\_ticker(_self_, _symbol: Optional\[str\] \= None_, _pair: Optional\[str\] \= None_)[](#binance.delivery.market.book_ticker "Permalink to this definition")

  

**Best price/qty on the order book for a symbol or symbols**

API endpoint

`GET /dapi/v1/ticker/bookTicker`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#symbol-order-book-ticker](https://binance-docs.github.io/apidocs/delivery/en/#symbol-order-book-ticker)

Parameters

**symbol** – optional string; the trading symbol

**Notes**

*   If the symbol is not sent, bookTickers for all symbols will be returned in an array.
    

  

binance.delivery.market.continuous\_klines(_self_, _pair: str_, _contractType: str_, _interval: str_, _\*\*kwargs_)[](#binance.delivery.market.continuous_klines "Permalink to this definition")

  

**Continuous Kline/Candlestick Data**

_Kline/candlestick bars for a specific contract type. Klines are uniquely identified by their open time._

API endpoint

`GET /dapi/v1/continuousKlines`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#continuous-contract-kline-candlestick-data](https://binance-docs.github.io/apidocs/delivery/en/#continuous-contract-kline-candlestick-data)

Parameters

*   **pair** – string; the trading pair
    
*   **contractType** – string; PERPETUAL, CURRENT\_MONTH, NEXT\_MONTH, CURRENT\_QUARTER, NEXT\_QUARTER.
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int; Timestamp in ms to get aggregate trades from INCLUSIVE.
    
*   **endTime** – optional int; Timestamp in ms to get aggregate trades until INCLUSIVE.
    

  

binance.delivery.market.depth(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.delivery.market.depth "Permalink to this definition")

  

**Get Orderbook**

API endpoint

`GET /dapi/v1/depth`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#order-book](https://binance-docs.github.io/apidocs/delivery/en/#order-book)

Parameters

*   **symbol** – string; the trading pair
    
*   **limit** – optional int; limit the results. Default 500, valid limits: \[5, 10, 20, 50, 100, 500, 1000\].
    

  

binance.delivery.market.exchange\_info(_self_)[](#binance.delivery.market.exchange_info "Permalink to this definition")

  

**Exchange Information**

_Current exchange trading rules and symbol information_

API endpoint

`GET /dapi/v1/exchangeInfo`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#exchange-information](https://binance-docs.github.io/apidocs/delivery/en/#exchange-information)

  

binance.delivery.market.funding\_rate(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.delivery.market.funding_rate "Permalink to this definition")

  

**Funding Rate History**

API endpoint

`GET /dapi/v1/fundingRate`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#get-funding-rate-history-of-perpetual-futures](https://binance-docs.github.io/apidocs/delivery/en/#get-funding-rate-history-of-perpetual-futures)

Parameters

*   **symbol** – string; the trading pair
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int; Timestamp in ms to get aggregate trades from INCLUSIVE.
    
*   **endTime** – optional int; Timestamp in ms to get aggregate trades until INCLUSIVE.
    

**Notes**

*   Empty array will be returned for delivery symbols.
    

  

binance.delivery.market.historical\_trades(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.delivery.market.historical_trades "Permalink to this definition")

  

**Old Trade Lookup**

_Get older market historical trades._

API endpoint

`GET /dapi/v1/historicalTrades`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#old-trades-lookup-market\_data](https://binance-docs.github.io/apidocs/delivery/en/#old-trades-lookup-market_data)

Parameters

*   **symbol** – string; the trading pair
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **formId** – optional int; trade ID to fetch from. Default gets most recent trades.
    

  

binance.delivery.market.index\_price\_klines(_self_, _pair: str_, _interval: str_, _\*\*kwargs_)[](#binance.delivery.market.index_price_klines "Permalink to this definition")

  

**Kline/Candlestick Data for the index price of a pair.**

_Klines are uniquely identified by their open time._

API endpoint

`GET /dapi/v1/indexPriceKlines`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#index-price-kline-candlestick-data](https://binance-docs.github.io/apidocs/delivery/en/#index-price-kline-candlestick-data)

Parameters

*   **pair** – string; the trading pair
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int; Timestamp in ms to get aggregate trades from INCLUSIVE.
    
*   **endTime** – optional int; Timestamp in ms to get aggregate trades until INCLUSIVE.
    

  

binance.delivery.market.klines(_self_, _symbol: str_, _interval: str_, _\*\*kwargs_)[](#binance.delivery.market.klines "Permalink to this definition")

  

**Kline/Candlestick Data**

_Kline/candlestick bars for a symbol. Klines are uniquely identified by their open time._

API endpoint

`GET /dapi/v1/klines`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#kline-candlestick-data](https://binance-docs.github.io/apidocs/delivery/en/#kline-candlestick-data)

Parameters

*   **symbol** – string; the trading pair
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int; Timestamp in ms to get aggregate trades from INCLUSIVE.
    
*   **endTime** – optional int; Timestamp in ms to get aggregate trades until INCLUSIVE.
    

  

binance.delivery.market.long\_short\_account\_ratio(_self_, _pair: str_, _period: str_, _\*\*kwargs_)[](#binance.delivery.market.long_short_account_ratio "Permalink to this definition")

  

**Get top long short account ratio**

API endpoint

`GET /futures/data/globalLongShortAccountRatio`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-accounts-market-data](https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-accounts-market-data)

Parameters

*   **pair** – string; the trading pair
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

binance.delivery.market.mark\_price(_self_, _symbol: str_)[](#binance.delivery.market.mark_price "Permalink to this definition")

  

**Mark Price and Funding Rate**

API endpoint

`GET /dapi/v1/premiumIndex`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#index-price-and-mark-price](https://binance-docs.github.io/apidocs/delivery/en/#index-price-and-mark-price)

Parameters

**symbol** – string; the trading pair

  

binance.delivery.market.mark\_price\_klines(_self_, _symbol: str_, _interval: str_, _\*\*kwargs_)[](#binance.delivery.market.mark_price_klines "Permalink to this definition")

  

**Kline/candlestick bars for the mark price of a symbol.**

_Klines are uniquely identified by their open time._

API endpoint

`GET /dapi/v1/markPriceKlines`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#mark-price-kline-candlestick-data](https://binance-docs.github.io/apidocs/delivery/en/#mark-price-kline-candlestick-data)

Parameters

*   **pair** – string; the trading pair
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int; Timestamp in ms to get aggregate trades from INCLUSIVE.
    
*   **endTime** – optional int; Timestamp in ms to get aggregate trades until INCLUSIVE.
    

**Notes**

*   The difference between startTime and endTime can only be up to 200 days
    
*   Between startTime and endTime, the most recent limit data from endTime will be returned:
    
*   If startTime and endTime are not sent, current timestamp will be set as endTime, and the most recent data will be returned.
    
*   If startTime is sent only, the timestamp of 200 days after startTime will be set as endTime(up to the current time)
    
*   If endTime is sent only, the timestamp of 200 days before endTime will be set as startTime
    

  

binance.delivery.market.open\_interest(_self_, _symbol: str_)[](#binance.delivery.market.open_interest "Permalink to this definition")

  

**Get present open interest of a specific symbol**

API endpoint

`GET /dapi/v1/openInterest`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#open-interest](https://binance-docs.github.io/apidocs/delivery/en/#open-interest)

Parameters

**symbol** – string; the trading symbol

  

binance.delivery.market.open\_interest\_hist(_self_, _pair: str_, _contractType: str_, _period: str_, _\*\*kwargs_)[](#binance.delivery.market.open_interest_hist "Permalink to this definition")

  

**Get historical open interest of a specific symbol**

API endpoint

`GET /futures/data/openInterestHist`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#open-interest-statistics-market-data](https://binance-docs.github.io/apidocs/delivery/en/#open-interest-statistics-market-data)

Parameters

*   **pair** – string; the trading pair
    
*   **contractType** – string; ALL, CURRENT\_QUARTER, NEXT\_QUARTER, PERPETUAL.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

binance.delivery.market.ping(_self_)[](#binance.delivery.market.ping "Permalink to this definition")

  

**Test Connectivity**

_Test connectivity to the Rest API._

API endpoint

`GET /dapi/v1/ping`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#test-connectivity](https://binance-docs.github.io/apidocs/delivery/en/#test-connectivity)

  

binance.delivery.market.taker\_long\_short\_ratio(_self_, _pair: str_, _contractType: str_, _period: str_, _\*\*kwargs_)[](#binance.delivery.market.taker_long_short_ratio "Permalink to this definition")

  

**Get taker long short ratio**

API endpoint

`GET /futures/data/takerBuySellVol`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#taker-buy-sell-volume-market-data](https://binance-docs.github.io/apidocs/delivery/en/#taker-buy-sell-volume-market-data)

Parameters

*   **pair** – string; the trading pair
    
*   **contractType** – string; CURRENT\_QUARTER, NEXT\_QUARTER, PERPETUAL.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

binance.delivery.market.ticker\_24hr\_price\_change(_self_, _symbol: Optional\[str\] \= None_, _pair: Optional\[str\] \= None_)[](#binance.delivery.market.ticker_24hr_price_change "Permalink to this definition")

  

**24 hour rolling window price change statistics.**

_Careful when accessing this with no symbol._

_If the symbol is not sent, tickers for all symbols will be returned in an array._

API endpoint

`GET /dapi/v1/ticker/24hr`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#24hr-ticker-price-change-statistics](https://binance-docs.github.io/apidocs/delivery/en/#24hr-ticker-price-change-statistics)

Parameters

*   **symbol** – optional string; the trading symbol
    
*   **pair** – optional string; the trading pair
    

**Notes**

*   Symbol and pair cannot be sent together
    
*   If a pair is sent, tickers for all symbols of the pair will be returned
    
*   If either a pair or symbol is sent, tickers for all symbols of all pairs will be returned
    

  

binance.delivery.market.ticker\_price(_self_, _symbol: Optional\[str\] \= None_, _pair: Optional\[str\] \= None_)[](#binance.delivery.market.ticker_price "Permalink to this definition")

  

**Latest price for a symbol or symbols**

API endpoint

`GET /dapi/v1/ticker/price`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#symbol-price-ticker](https://binance-docs.github.io/apidocs/delivery/en/#symbol-price-ticker)

Parameters

*   **symbol** – optional string; the trading symbol
    
*   **pair** – optional string; the trading pair
    

**Notes**

*   Symbol and pair cannot be sent together
    
*   If a pair is sent,tickers for all symbols of the pair will be returned
    
*   If either a pair or symbol is sent, tickers for all symbols of all pairs will be returned
    

  

binance.delivery.market.time(_self_)[](#binance.delivery.market.time "Permalink to this definition")

  

**Check Server Time**

_Test connectivity to the Rest API and get the current server time._

API endpoint

`GET /dapi/v1/time`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#check-server-time](https://binance-docs.github.io/apidocs/delivery/en/#check-server-time)

  

binance.delivery.market.top\_long\_short\_account\_ratio(_self_, _pair: str_, _period: str_, _\*\*kwargs_)[](#binance.delivery.market.top_long_short_account_ratio "Permalink to this definition")

  

**Get top long short account ratio**

API endpoint

GET /futures/data/topLongShortAccountRatio

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-accounts-market-data](https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-accounts-market-data)

Parameters

*   **pair** – string; the trading pair
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

binance.delivery.market.top\_long\_short\_position\_ratio(_self_, _pair: str_, _period: str_, _\*\*kwargs_)[](#binance.delivery.market.top_long_short_position_ratio "Permalink to this definition")

  

**Get top long short position ratio**

API endpoint

`GET /futures/data/topLongShortPositionRatio`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-positions-market-data](https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-positions-market-data)

Parameters

*   **pair** – string; the trading pair
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

binance.delivery.market.trades(_self_, _symbol: str_, _\*\*kwargs_)[](#binance.delivery.market.trades "Permalink to this definition")

  

**Get Recent Market Trades**

API endpoint

`GET /dapi/v1/trades`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#recent-trades-list](https://binance-docs.github.io/apidocs/delivery/en/#recent-trades-list)

Parameters

*   **symbol** – string; the trading pair
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    

  

Module contents[](#module-binance.delivery "Permalink to this headline")
-------------------------------------------------------------------------

_class_ binance.delivery.Delivery(_key\=None_, _secret\=None_, _\*\*kwargs_)[](#binance.delivery.Delivery "Permalink to this definition")

Bases: [`binance.api.API`](binance.html#binance.api.API "binance.api.API")

account(_\*\*kwargs_)[](#binance.delivery.Delivery.account "Permalink to this definition")

  

**Account Information (USER\_DATA)**

_Get current account information_

API endpoint

`GET /dapi/v1/account`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#account-information-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#account-information-user_data)

Parameters

**recvWindow** – optional int

**Notes**

*   For One-way Mode user, the “positions” will only show the “BOTH” positions
    
*   For Hedge Mode user, the “positions” will show “BOTH”, “LONG”, and “SHORT” positions.
    

  

adl\_quantile(_\*\*kwargs_)[](#binance.delivery.Delivery.adl_quantile "Permalink to this definition")

  

**Position ADL Quantile Estimation (USER\_DATA)**

_Get Position ADL Quantile Estimation_

API endpoint

`GET /dapi/v1/adlQuantile`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#position-adl-quantile-estimation-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#position-adl-quantile-estimation-user_data)

Parameters

*   **symbol** – optional string
    
*   **recvWindow** – optional int
    

**Notes**

*   Values update every 30s.
    
*   Values 0, 1, 2, 3, 4 shows the queue position and possibility of ADL from low to high.
    
*   For positions of the symbol are in One-way Mode or isolated margined in Hedge Mode, “LONG”, “SHORT”, and “BOTH” will be returned to show the positions’ adl quantiles of different position sides.
    
*   If the positions of the symbol are crossed margined in Hedge Mode:
    
*   “HEDGE” as a sign will be returned instead of “BOTH”;
    
*   A same value caculated on unrealized pnls on long and short sides’ positions will be shown for “LONG” and “SHORT” when there are positions in both of long and short sides.
    

  

agg\_trades(_symbol: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.agg_trades "Permalink to this definition")

  

**Compressed/Aggregate Trades List**

_Get compressed, aggregate market trades. Market trades that fill at the time, from the same order, with the same price will have the quantity aggregated._

API endpoint

`GET /dapi/v1/aggTrades`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#compressed-aggregate-trades-list](https://binance-docs.github.io/apidocs/delivery/en/#compressed-aggregate-trades-list)

Parameters

*   **symbol** – string; the trading pair
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **formId** – optional int; trade ID to fetch from. Default gets most recent trades.
    
*   **startTime** – optional int; Timestamp in ms to get aggregate trades from INCLUSIVE.
    
*   **endTime** – optional int; Timestamp in ms to get aggregate trades until INCLUSIVE.
    

  

balance(_\*\*kwargs_)[](#binance.delivery.Delivery.balance "Permalink to this definition")

  

**Futures Account Balance (USER\_DATA)**

_Get current account balance_

API endpoint

`GET /dapi/v1/balance`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#futures-account-balance-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#futures-account-balance-user_data)

Parameters

**recvWindow** – optional int

  

basis(_pair: str_, _contractType: str_, _period: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.basis "Permalink to this definition")

  

**Get Index Composite**

API endpoint

`GET /futures/data/basis`

API doc

xshttps://binance-docs.github.io/apidocs/delivery/en/#basis-market-data

Parameters

*   **pair** – string; the trading pair
    
*   **contractType** – string; CURRENT\_QUARTER, NEXT\_QUARTER, PERPETUAL.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

book\_ticker(_symbol: Optional\[str\] \= None_, _pair: Optional\[str\] \= None_)[](#binance.delivery.Delivery.book_ticker "Permalink to this definition")

  

**Best price/qty on the order book for a symbol or symbols**

API endpoint

`GET /dapi/v1/ticker/bookTicker`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#symbol-order-book-ticker](https://binance-docs.github.io/apidocs/delivery/en/#symbol-order-book-ticker)

Parameters

**symbol** – optional string; the trading symbol

**Notes**

*   If the symbol is not sent, bookTickers for all symbols will be returned in an array.
    

  

cancel\_batch\_order(_symbol: str_, _orderIdList: list_, _origClientOrderIdList: list_, _\*\*kwargs_)[](#binance.delivery.Delivery.cancel_batch_order "Permalink to this definition")

  

**Cancel Multiple Orders (TRADE)**

_Cancel a new batch order_

API endpoint

`DELETE /dapi/v1/batchOrders`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#cancel-multiple-orders-trade](https://binance-docs.github.io/apidocs/delivery/en/#cancel-multiple-orders-trade)

Parameters

*   **symbol** – string
    
*   **orderIdList** – int list, max length 10 e.g. \[1234567,2345678\]
    
*   **origClientOrderIdList** – string list, max length 10 e.g. \[“my\_id\_1”,”my\_id\_2”\], encode the double quotes. No space after comma.
    
*   **recvWindow** – optional int
    

**Notes**

*   Either orderIdList or origClientOrderIdList must be sent.
    

  

cancel\_open\_orders(_symbol: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.cancel_open_orders "Permalink to this definition")

  

**Cancel All Open Orders (TRADE)**

API endpoint

`DELETE /dapi/v1/allOpenOrders`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#cancel-all-open-orders-trade](https://binance-docs.github.io/apidocs/delivery/en/#cancel-all-open-orders-trade)

Parameters

*   **symbol** – string
    
*   **recvWindow** – optional int, the value cannot be greater than 60000
    

  

cancel\_order(_symbol: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.delivery.Delivery.cancel_order "Permalink to this definition")

  

**Cancel Order (TRADE)**

_Cancel an active order._

API endpoint

`DELETE /dapi/v1/order`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#cancel-order-trade](https://binance-docs.github.io/apidocs/delivery/en/#cancel-order-trade)

Parameters

*   **symbol** – string
    
*   **orderId** – optional string
    
*   **origClientOrderId** – optional string
    
*   **newClientOrderId** – optional string
    
*   **recvWindow** – optional int
    

  

change\_leverage(_symbol: str_, _leverage: int_, _\*\*kwargs_)[](#binance.delivery.Delivery.change_leverage "Permalink to this definition")

  

**Change Initial Leverage (TRADE)**

_Change user’s initial leverage in the specific symbol market._

_For Hedge Mode, LONG and SHORT positions of one symbol use the same initial leverage and share a total notional value._

API endpoint

`POST /dapi/v1/leverage`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#change-initial-leverage-trade](https://binance-docs.github.io/apidocs/delivery/en/#change-initial-leverage-trade)

Parameters

*   **symbol** – string
    
*   **leverage** – int; target initial leverage: int from 1 to 125
    
*   **recvWindow** – optional int
    

  

change\_margin\_type(_symbol: str_, _marginType: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.change_margin_type "Permalink to this definition")

  

**Change Margin Type (TRADE)**

_Change user’s margin type in the specific symbol market.For Hedge Mode, LONG and SHORT positions of one symbol use the same margin type._

_With ISOLATED margin type, margins of the LONG and SHORT positions are isolated from each other._

API endpoint

`POST /dapi/v1/marginType`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#change-margin-type-trade](https://binance-docs.github.io/apidocs/delivery/en/#change-margin-type-trade)

Parameters

*   **symbol** – string
    
*   **leverage** – string; ISOLATED, CROSSED
    
*   **recvWindow** – optional int
    

  

change\_position\_mode(_dualSidePosition: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.change_position_mode "Permalink to this definition")

  

**Change Position Mode (TRADE)**

_Change user’s position mode (Hedge Mode or One-way Mode) on EVERY symbol_

API endpoint

`POST /dapi/v1/positionSide/dual`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#change-position-mode-trade](https://binance-docs.github.io/apidocs/delivery/en/#change-position-mode-trade)

Parameters

*   **dualSidePosition** – string
    
*   **recvWindow** – optional int
    

  

close\_listen\_key(_listenKey: str_)[](#binance.delivery.Delivery.close_listen_key "Permalink to this definition")

  

**Close a ListenKey (USER\_STREAM)**

API endpoint

`DELETE /dapi/v1/listenKey`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#close-user-data-stream-user\_stream](https://binance-docs.github.io/apidocs/delivery/en/#close-user-data-stream-user_stream)

Parameters

**listenKey** – string

  

commission\_rate(_symbol: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.commission_rate "Permalink to this definition")

  

**User Commission Rate (USER\_DATA)**

_Get commission rate of symbol_

API endpoint

`GET /dapi/v1/commissionRate`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#user-commission-rate-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#user-commission-rate-user_data)

Parameters

*   **symbol** – optional string
    
*   **recvWindow** – optional int
    

  

continuous\_klines(_pair: str_, _contractType: str_, _interval: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.continuous_klines "Permalink to this definition")

  

**Continuous Kline/Candlestick Data**

_Kline/candlestick bars for a specific contract type. Klines are uniquely identified by their open time._

API endpoint

`GET /dapi/v1/continuousKlines`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#continuous-contract-kline-candlestick-data](https://binance-docs.github.io/apidocs/delivery/en/#continuous-contract-kline-candlestick-data)

Parameters

*   **pair** – string; the trading pair
    
*   **contractType** – string; PERPETUAL, CURRENT\_MONTH, NEXT\_MONTH, CURRENT\_QUARTER, NEXT\_QUARTER.
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int; Timestamp in ms to get aggregate trades from INCLUSIVE.
    
*   **endTime** – optional int; Timestamp in ms to get aggregate trades until INCLUSIVE.
    

  

countdown\_cancel\_order(_symbol: str_, _countdownTime: int_, _\*\*kwargs_)[](#binance.delivery.Delivery.countdown_cancel_order "Permalink to this definition")

  

**Auto-Cancel All Open Orders (TRADE)**

_Cancel all open orders of the specified symbol at the end of the specified countdown._

API endpoint

`POST /dapi/v1/countdownCancelAll`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#auto-cancel-all-open-orders-trade](https://binance-docs.github.io/apidocs/delivery/en/#auto-cancel-all-open-orders-trade)

Parameters

*   **symbol** – string
    
*   **countdownTime** – int list, countdown time, 1000 for 1 second. 0 to cancel the timer
    
*   **recvWindow** – optional int
    

**Notes**

*   The endpoint should be called repeatedly as heartbeats so that the existing countdown time can be canceled and replaced by a new one.
    
*   Example usage:
    
    *   Call this endpoint at 30s intervals with an countdownTime of 120000 (120s).
        
    *   If this endpoint is not called within 120 seconds, all your orders of the specified symbol will be automatically canceled.
        
    *   If this endpoint is called with an countdownTime of 0, the countdown timer will be stopped.
        
    
*   The system will check all countdowns approximately every 10 milliseconds, so please note that sufficient redundancy should be considered when using this function.
    
*   We do not recommend setting the countdown time to be too precise or too small.
    

  

depth(_symbol: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.depth "Permalink to this definition")

  

**Get Orderbook**

API endpoint

`GET /dapi/v1/depth`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#order-book](https://binance-docs.github.io/apidocs/delivery/en/#order-book)

Parameters

*   **symbol** – string; the trading pair
    
*   **limit** – optional int; limit the results. Default 500, valid limits: \[5, 10, 20, 50, 100, 500, 1000\].
    

  

exchange\_info()[](#binance.delivery.Delivery.exchange_info "Permalink to this definition")

  

**Exchange Information**

_Current exchange trading rules and symbol information_

API endpoint

`GET /dapi/v1/exchangeInfo`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#exchange-information](https://binance-docs.github.io/apidocs/delivery/en/#exchange-information)

  

force\_orders(_\*\*kwargs_)[](#binance.delivery.Delivery.force_orders "Permalink to this definition")

  

**User’s Force Orders (USER\_DATA)**

_Get User’s Force Orders_

API endpoint

`GET /dapi/v1/forceOrders`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#user-39-s-force-orders-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#user-39-s-force-orders-user_data)

Parameters

*   **symbol** – optional string
    
*   **autoCloseType** – optional string; “LIQUIDATION” for liquidation orders, “ADL” for ADL orders.
    
*   **startTime** – optional string
    
*   **endTime** – optional string
    
*   **limit** – optional int; default 50, max 100
    
*   **recvWindow** – optional int
    

**Notes**

*   If “autoCloseType” is not sent, orders with both of the types will be returned
    
*   If “startTime” is not sent, data within 200 days before “endTime” can be queried
    

  

funding\_rate(_symbol: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.funding_rate "Permalink to this definition")

  

**Funding Rate History**

API endpoint

`GET /dapi/v1/fundingRate`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#get-funding-rate-history-of-perpetual-futures](https://binance-docs.github.io/apidocs/delivery/en/#get-funding-rate-history-of-perpetual-futures)

Parameters

*   **symbol** – string; the trading pair
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int; Timestamp in ms to get aggregate trades from INCLUSIVE.
    
*   **endTime** – optional int; Timestamp in ms to get aggregate trades until INCLUSIVE.
    

**Notes**

*   Empty array will be returned for delivery symbols.
    

  

get\_account\_trades(_\*\*kwargs_)[](#binance.delivery.Delivery.get_account_trades "Permalink to this definition")

  

**Account Trade List (USER\_DATA)**

_Get trades for a specific account and symbol._

API endpoint

`GET /dapi/v1/userTrades`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#account-trade-list-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#account-trade-list-user_data)

Parameters

*   **symbol** – optional string
    
*   **pair** – optional string
    
*   **startTime** – optional string
    
*   **endTime** – optional string
    
*   **fromId** – optional int; trade ID to fetch from, default is to get the most recent trades.
    
*   **limit** – optional int; default 50, max 100
    
*   **recvWindow** – optional int
    

**Notes**

*   Either symbol or pair must be sent
    
*   Symbol and pair cannot be sent together
    
*   Pair and fromId cannot be sent together
    
*   If a pair is sent,tickers for all symbols of the pair will be returned
    
*   The parameter fromId cannot be sent with startTime or endTime
    

  

get\_all\_orders(_\*\*kwargs_)[](#binance.delivery.Delivery.get_all_orders "Permalink to this definition")

  

**All Orders (USER\_DATA)**

_Get all account orders; active, canceled, or filled._

API endpoint

`GET /dapi/v1/allOrders`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#all-orders-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#all-orders-user_data)

Parameters

*   **symbol** – string
    
*   **orderId** – optional int
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    
*   **limit** – optional int; default 50, max 100.
    
*   **recvWindow** – optional int; the value cannot be greater than 60000
    

  

get\_income\_history(_\*\*kwargs_)[](#binance.delivery.Delivery.get_income_history "Permalink to this definition")

  

**Get Income History (USER\_DATA)**

_Get trades for a specific account and symbol._

API endpoint

`GET /dapi/v1/income`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#get-income-history-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#get-income-history-user_data)

Parameters

*   **symbol** – optional string
    
*   **incomeType** – optional string; “TRANSFER”, “WELCOME\_BONUS”, “REALIZED\_PNL”, “FUNDING\_FEE”, “COMMISSION” and “INSURANCE\_CLEAR”
    
*   **startTime** – optional string; timestamp in ms to get funding from INCLUSIVE.
    
*   **endTime** – optional string; timestamp in ms to get funding from INCLUSIVE.
    
*   **limit** – optional int; default 50, max 100
    
*   **recvWindow** – optional int
    

**Notes**

*   If incomeType is not sent, all kinds of flow will be returned
    
*   “trandId” is unique in the same incomeType for a user
    

  

get\_open\_orders(_symbol: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.delivery.Delivery.get_open_orders "Permalink to this definition")

  

**Query Current Open Order (USER\_DATA)**

_Get all open orders on a symbol._

API endpoint

`GET /dapi/v1/openOrder`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#query-current-open-order-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#query-current-open-order-user_data)

Parameters

*   **symbol** – string
    
*   **orderId** – optional string
    
*   **origClientOrderId** – optional string
    
*   **recvWindow** – optional int, the value cannot be greater than 60000
    

**Notes**

*   Either orderId or origClientOrderId must be sent
    
*   If the queried order has been filled or cancelled, the error message “Order does not exist” will be returned.
    

  

get\_orders(_\*\*kwargs_)[](#binance.delivery.Delivery.get_orders "Permalink to this definition")

  

**Current All Open Orders (USER\_DATA)**

_Get all open orders on a symbol. Careful when accessing this with no symbol._

_If the symbol is not sent, orders for all symbols will be returned in an array._

API endpoint

`GET /dapi/v1/openOrders`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#current-all-open-orders-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#current-all-open-orders-user_data)

Parameters

*   **symbol** – string
    
*   **recvWindow** – optional int, the value cannot be greater than 60000
    

  

get\_position\_margin\_history(_symbol: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.get_position_margin_history "Permalink to this definition")

  

**Get Position Margin Change History (TRADE)**

_Get position margin history on a symbol._

API endpoint

`GET /dapi/v1/positionMargin/history`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#get-position-margin-change-history-trade](https://binance-docs.github.io/apidocs/delivery/en/#get-position-margin-change-history-trade)

Parameters

*   **symbol** – string
    
*   **type** – optional int; 1: Add position margin，2: Reduce position margin
    
*   **startTime** – optional string
    
*   **endTime** – optional string
    
*   **limit** – optional int; default 50
    
*   **recvWindow** – optional int
    

  

get\_position\_mode(_\*\*kwargs_)[](#binance.delivery.Delivery.get_position_mode "Permalink to this definition")

  

**Get Current Position Mode (USER\_DATA)**

_Get user’s position mode (Hedge Mode or One-way Mode) on EVERY symbol_

API endpoint

`GET /dapi/v1/positionSide/dual`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#get-current-position-mode-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#get-current-position-mode-user_data)

Parameters

**recvWindow** – optional int

  

get\_position\_risk(_\*\*kwargs_)[](#binance.delivery.Delivery.get_position_risk "Permalink to this definition")

  

**Position Information (USER\_DATA)**

_Get current position information._

API endpoint

`GET /dapi/v1/positionRisk`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#position-information-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#position-information-user_data)

Parameters

*   **symbol** – string
    
*   **recvWindow** – optional int
    

  

historical\_trades(_symbol: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.historical_trades "Permalink to this definition")

  

**Old Trade Lookup**

_Get older market historical trades._

API endpoint

`GET /dapi/v1/historicalTrades`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#old-trades-lookup-market\_data](https://binance-docs.github.io/apidocs/delivery/en/#old-trades-lookup-market_data)

Parameters

*   **symbol** – string; the trading pair
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **formId** – optional int; trade ID to fetch from. Default gets most recent trades.
    

  

index\_price\_klines(_pair: str_, _interval: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.index_price_klines "Permalink to this definition")

  

**Kline/Candlestick Data for the index price of a pair.**

_Klines are uniquely identified by their open time._

API endpoint

`GET /dapi/v1/indexPriceKlines`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#index-price-kline-candlestick-data](https://binance-docs.github.io/apidocs/delivery/en/#index-price-kline-candlestick-data)

Parameters

*   **pair** – string; the trading pair
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int; Timestamp in ms to get aggregate trades from INCLUSIVE.
    
*   **endTime** – optional int; Timestamp in ms to get aggregate trades until INCLUSIVE.
    

  

klines(_symbol: str_, _interval: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.klines "Permalink to this definition")

  

**Kline/Candlestick Data**

_Kline/candlestick bars for a symbol. Klines are uniquely identified by their open time._

API endpoint

`GET /dapi/v1/klines`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#kline-candlestick-data](https://binance-docs.github.io/apidocs/delivery/en/#kline-candlestick-data)

Parameters

*   **symbol** – string; the trading pair
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int; Timestamp in ms to get aggregate trades from INCLUSIVE.
    
*   **endTime** – optional int; Timestamp in ms to get aggregate trades until INCLUSIVE.
    

  

leverage\_brackets(_symbol: Optional\[str\] \= None_, _pair: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.delivery.Delivery.leverage_brackets "Permalink to this definition")

  

**Notional and Leverage Brackets (USER\_DATA)**

_Get notional and leverage bracket._

API endpoint

`GET /dapi/v1/leverageBracket`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#notional-bracket-for-pair-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#notional-bracket-for-pair-user_data)

API endpoint

`GET /dapi/v2/leverageBracket`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#notional-bracket-for-pair-user\_data-2](https://binance-docs.github.io/apidocs/delivery/en/#notional-bracket-for-pair-user_data-2)

Parameters

*   **symbol** – optional string
    
*   **pair** – optional string
    
*   **recvWindow** – optional int
    

  

long\_short\_account\_ratio(_pair: str_, _period: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.long_short_account_ratio "Permalink to this definition")

  

**Get top long short account ratio**

API endpoint

`GET /futures/data/globalLongShortAccountRatio`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-accounts-market-data](https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-accounts-market-data)

Parameters

*   **pair** – string; the trading pair
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

mark\_price(_symbol: str_)[](#binance.delivery.Delivery.mark_price "Permalink to this definition")

  

**Mark Price and Funding Rate**

API endpoint

`GET /dapi/v1/premiumIndex`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#index-price-and-mark-price](https://binance-docs.github.io/apidocs/delivery/en/#index-price-and-mark-price)

Parameters

**symbol** – string; the trading pair

  

mark\_price\_klines(_symbol: str_, _interval: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.mark_price_klines "Permalink to this definition")

  

**Kline/candlestick bars for the mark price of a symbol.**

_Klines are uniquely identified by their open time._

API endpoint

`GET /dapi/v1/markPriceKlines`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#mark-price-kline-candlestick-data](https://binance-docs.github.io/apidocs/delivery/en/#mark-price-kline-candlestick-data)

Parameters

*   **pair** – string; the trading pair
    
*   **interval** – string; the interval of kline, e.g 1m, 5m, 1h, 1d, etc. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    
*   **startTime** – optional int; Timestamp in ms to get aggregate trades from INCLUSIVE.
    
*   **endTime** – optional int; Timestamp in ms to get aggregate trades until INCLUSIVE.
    

**Notes**

*   The difference between startTime and endTime can only be up to 200 days
    
*   Between startTime and endTime, the most recent limit data from endTime will be returned:
    
*   If startTime and endTime are not sent, current timestamp will be set as endTime, and the most recent data will be returned.
    
*   If startTime is sent only, the timestamp of 200 days after startTime will be set as endTime(up to the current time)
    
*   If endTime is sent only, the timestamp of 200 days before endTime will be set as startTime
    

  

modify\_batch\_order(_batchOrders: list_)[](#binance.delivery.Delivery.modify_batch_order "Permalink to this definition")

  

**Place Multiple Orders (TRADE)**

_Post a new batch order_

API endpoint

`PUT /dapi/v1/batchOrders`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#modify-multiple-orders-trade](https://binance-docs.github.io/apidocs/delivery/en/#modify-multiple-orders-trade)

Parameters

*   **batchOrders** – list
    
*   **recvWindow** – optional int
    

**Notes**

*   Paremeter rules are same with New Order
    
*   Batch orders are processed concurrently, and the order of matching is not guaranteed.
    
*   The order of returned contents for batch orders is the same as the order of the order list.
    
    batchOrders (list): order list. Max 5 orders
    
*   batchOrders is the list of order parameters in JSON
    

  

modify\_isolated\_position\_margin(_symbol: str_, _amount: float_, _type: int_, _\*\*kwargs_)[](#binance.delivery.Delivery.modify_isolated_position_margin "Permalink to this definition")

  

**Modify Isolated Position Margin (TRADE)**

API endpoint

`POST /dapi/v1/positionMargin`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#modify-isolated-position-margin-trade](https://binance-docs.github.io/apidocs/delivery/en/#modify-isolated-position-margin-trade)

Parameters

*   **symbol** – string
    
*   **amount** – float
    
*   **type** – int; 1: Add position margin，2: Reduce position margin
    
*   **positionSide** – optional string; default BOTH for One-way Mode, LONG or SHORT for Hedge Mode. It must be sent with Hedge Mode.
    
*   **recvWindow** – optional int
    

  

modify\_order(_symbol: str_, _side: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.delivery.Delivery.modify_order "Permalink to this definition")

  

**Modify Order (TRADE)**

_Order modify function, currently only LIMIT order modification is supported, modified orders will be reordered in the match queue._

API endpoint

`POST /dapi/v1/order`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#modify-order-trade](https://binance-docs.github.io/apidocs/delivery/en/#modify-order-trade)

Parameters

*   **symbol** – string
    
*   **side** – string
    
*   **orderId** – optional int
    
*   **origClientOrderId** – optional string
    
*   **quantity** – optional float
    
*   **price** – optional float
    
*   **recvWindow** – optional int
    

**Notes**

*   Either orderId or origClientOrderId must be sent, and the orderId will prevail if both are sent.
    
*   Either quantity or price must be sent.
    
*   If the modification will cause the order to be cancelled immediately, the modification request will be rejected, in this case the user can force the modification by sending both quantity and price parameters and let the the order be cancelled immediately. So if you want to ensure the success of the modification request, we strongly recommend sending both quantity and price parameters at the same, for example:
    
*   When the new order quantity in the modification request is less than the partially filled quantity, if the user only sends quantity then the modification will fail, if the user sends both quantity and price then the modification will be successful and the order will be cancelled immediately.
    
*   When the new order price in the modification request prevents the GTX order from becoming a pending order (post only), if the user only sends price then the modification will fail, if the user sends both quantity and price then the modification will be successful and the order will be cancelled immediately.
    

  

new\_batch\_order(_batchOrders: list_)[](#binance.delivery.Delivery.new_batch_order "Permalink to this definition")

  

**Place Multiple Orders (TRADE)**

_Post a new batch order_

API endpoint

`POST /dapi/v1/batchOrders`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#place-multiple-orders-trade](https://binance-docs.github.io/apidocs/delivery/en/#place-multiple-orders-trade)

Parameters

*   **batchOrders** – list
    
*   **recvWindow** – optional int
    

**Notes**

*   Paremeter rules are same with New Order
    
*   Batch orders are processed concurrently, and the order of matching is not guaranteed.
    
*   The order of returned contents for batch orders is the same as the order of the order list.
    
    batchOrders (list): order list. Max 5 orders
    
*   batchOrders is the list of order parameters in JSON
    

  

new\_listen\_key()[](#binance.delivery.Delivery.new_listen_key "Permalink to this definition")

  

**Create a ListenKey (USER\_STREAM)**

API endpoint

`POST /dapi/v1/listenKey`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#start-user-data-stream-user\_stream](https://binance-docs.github.io/apidocs/delivery/en/#start-user-data-stream-user_stream)

  

new\_order(_symbol: str_, _side: str_, _type: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.new_order "Permalink to this definition")

  

**New Order (TRADE)**

_Send a new order_

API endpoint

`POST /dapi/v1/order`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#new-order-trade](https://binance-docs.github.io/apidocs/delivery/en/#new-order-trade)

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
    

  

open\_interest(_symbol: str_)[](#binance.delivery.Delivery.open_interest "Permalink to this definition")

  

**Get present open interest of a specific symbol**

API endpoint

`GET /dapi/v1/openInterest`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#open-interest](https://binance-docs.github.io/apidocs/delivery/en/#open-interest)

Parameters

**symbol** – string; the trading symbol

  

open\_interest\_hist(_pair: str_, _contractType: str_, _period: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.open_interest_hist "Permalink to this definition")

  

**Get historical open interest of a specific symbol**

API endpoint

`GET /futures/data/openInterestHist`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#open-interest-statistics-market-data](https://binance-docs.github.io/apidocs/delivery/en/#open-interest-statistics-market-data)

Parameters

*   **pair** – string; the trading pair
    
*   **contractType** – string; ALL, CURRENT\_QUARTER, NEXT\_QUARTER, PERPETUAL.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

order\_modify\_history(_symbol: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.delivery.Delivery.order_modify_history "Permalink to this definition")

  

**Get Order Modify History (USER\_DATA)**

_Get order modification history_

API endpoint

`GET /dapi/v1/orderAmendment`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#get-order-modify-history-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#get-order-modify-history-user_data)

Parameters

*   **symbol** – string
    
*   **orderId** – optional int
    
*   **origClientOrderId** – optional string
    
*   **startTime** – optional int; Timestamp in ms to get modification history from INCLUSIVE
    
*   **endTime** – optional int; Timestamp in ms to get modification history from INCLUSIVE
    
*   **limit** – optional int
    
*   **recvWindow** – optional int
    

  

ping()[](#binance.delivery.Delivery.ping "Permalink to this definition")

  

**Test Connectivity**

_Test connectivity to the Rest API._

API endpoint

`GET /dapi/v1/ping`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#test-connectivity](https://binance-docs.github.io/apidocs/delivery/en/#test-connectivity)

  

query\_order(_symbol: str_, _orderId: Optional\[int\] \= None_, _origClientOrderId: Optional\[str\] \= None_, _\*\*kwargs_)[](#binance.delivery.Delivery.query_order "Permalink to this definition")

  

**Query Order (USER\_DATA)**

_Query a order_

API endpoint

`GET /dapi/v1/order`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#query-order-user\_data](https://binance-docs.github.io/apidocs/delivery/en/#query-order-user_data)

Parameters

*   **symbol** – string
    
*   **orderId** – optional string
    
*   **origClientOrderId** – optional string
    
*   **recvWindow** – optional int
    

  

renew\_listen\_key(_listenKey: str_)[](#binance.delivery.Delivery.renew_listen_key "Permalink to this definition")

**Ping/Keep-alive a ListenKey (USER\_STREAM)**

API endpoint

`PUT /dapi/v1/listenKey`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#keepalive-user-data-stream-user\_stream](https://binance-docs.github.io/apidocs/delivery/en/#keepalive-user-data-stream-user_stream)

Parameters

**listenKey** – string

  

taker\_long\_short\_ratio(_pair: str_, _contractType: str_, _period: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.taker_long_short_ratio "Permalink to this definition")

  

**Get taker long short ratio**

API endpoint

`GET /futures/data/takerBuySellVol`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#taker-buy-sell-volume-market-data](https://binance-docs.github.io/apidocs/delivery/en/#taker-buy-sell-volume-market-data)

Parameters

*   **pair** – string; the trading pair
    
*   **contractType** – string; CURRENT\_QUARTER, NEXT\_QUARTER, PERPETUAL.
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

ticker\_24hr\_price\_change(_symbol: Optional\[str\] \= None_, _pair: Optional\[str\] \= None_)[](#binance.delivery.Delivery.ticker_24hr_price_change "Permalink to this definition")

  

**24 hour rolling window price change statistics.**

_Careful when accessing this with no symbol._

_If the symbol is not sent, tickers for all symbols will be returned in an array._

API endpoint

`GET /dapi/v1/ticker/24hr`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#24hr-ticker-price-change-statistics](https://binance-docs.github.io/apidocs/delivery/en/#24hr-ticker-price-change-statistics)

Parameters

*   **symbol** – optional string; the trading symbol
    
*   **pair** – optional string; the trading pair
    

**Notes**

*   Symbol and pair cannot be sent together
    
*   If a pair is sent, tickers for all symbols of the pair will be returned
    
*   If either a pair or symbol is sent, tickers for all symbols of all pairs will be returned
    

  

ticker\_price(_symbol: Optional\[str\] \= None_, _pair: Optional\[str\] \= None_)[](#binance.delivery.Delivery.ticker_price "Permalink to this definition")

  

**Latest price for a symbol or symbols**

API endpoint

`GET /dapi/v1/ticker/price`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#symbol-price-ticker](https://binance-docs.github.io/apidocs/delivery/en/#symbol-price-ticker)

Parameters

*   **symbol** – optional string; the trading symbol
    
*   **pair** – optional string; the trading pair
    

**Notes**

*   Symbol and pair cannot be sent together
    
*   If a pair is sent,tickers for all symbols of the pair will be returned
    
*   If either a pair or symbol is sent, tickers for all symbols of all pairs will be returned
    

  

time()[](#binance.delivery.Delivery.time "Permalink to this definition")

  

**Check Server Time**

_Test connectivity to the Rest API and get the current server time._

API endpoint

`GET /dapi/v1/time`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#check-server-time](https://binance-docs.github.io/apidocs/delivery/en/#check-server-time)

  

top\_long\_short\_account\_ratio(_pair: str_, _period: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.top_long_short_account_ratio "Permalink to this definition")

  

**Get top long short account ratio**

API endpoint

GET /futures/data/topLongShortAccountRatio

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-accounts-market-data](https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-accounts-market-data)

Parameters

*   **pair** – string; the trading pair
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

top\_long\_short\_position\_ratio(_pair: str_, _period: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.top_long_short_position_ratio "Permalink to this definition")

  

**Get top long short position ratio**

API endpoint

`GET /futures/data/topLongShortPositionRatio`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-positions-market-data](https://binance-docs.github.io/apidocs/delivery/en/#top-trader-long-short-ratio-positions-market-data)

Parameters

*   **pair** – string; the trading pair
    
*   **period** – string; the period of open interest, “5m”, “15m”, “30m”, “1h”, “2h”, “4h”, “6h”, “12h”, “1d”. (see more in [https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info](https://binance-docs.github.io/apidocs/delivery/en/#public-endpoints-info))
    
*   **limit** – optional int; limit the results. Default 30, max 500.
    
*   **startTime** – optional int
    
*   **endTime** – optional int
    

**Notes**

*   If startTime and endTime are not sent, the most recent data is returned.
    
*   Only the data of the latest 30 days is available.
    

  

trades(_symbol: str_, _\*\*kwargs_)[](#binance.delivery.Delivery.trades "Permalink to this definition")

  

**Get Recent Market Trades**

API endpoint

`GET /dapi/v1/trades`

API doc

[https://binance-docs.github.io/apidocs/delivery/en/#recent-trades-list](https://binance-docs.github.io/apidocs/delivery/en/#recent-trades-list)

Parameters

*   **symbol** – string; the trading pair
    
*   **limit** – optional int; limit the results. Default 500, max 1000.
    

  

* * *

© Copyright 2021, Binance Futures.

Built with [Sphinx](https://www.sphinx-doc.org/) using a [theme](https://github.com/readthedocs/sphinx_rtd_theme) provided by [Read the Docs](https://readthedocs.org).

jQuery(function () { SphinxRtdTheme.Navigation.enable(true); });