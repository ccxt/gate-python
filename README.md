# gate-python
Python SDK (sync and async) for Gate cryptocurrency exchange with Rest and WS capabilities.

- You can check the SDK docs here: [SDK](https://docs.ccxt.com/#/exchanges/gate)
- You can check Gate's docs here: [Docs](https://www.google.com/search?q=google+gate+cryptocurrency+exchange+api+docs)
- Github repo: https://github.com/ccxt/gate-python
- Pypi package: https://pypi.org/project/gate-io-api


## Installation

```
pip install gate-io-api
```

## Usage

### Sync

```Python
from gate import GateSync

def main():
    instance = GateSync({})
    ob =  instance.fetch_order_book("BTC/USDC")
    print(ob)
    #
    # balance = instance.fetch_balance()
    # order = instance.create_order("BTC/USDC", "limit", "buy", 1, 100000)

main()
```

### Async

```Python
import sys
import asyncio
from gate import GateAsync

### on Windows, uncomment below:
# if sys.platform == 'win32':
# 	asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())

async def main():
    instance = GateAsync({})
    ob =  await instance.fetch_order_book("BTC/USDC")
    print(ob)
    #
    # balance = await instance.fetch_balance()
    # order = await instance.create_order("BTC/USDC", "limit", "buy", 1, 100000)

    # once you are done with the exchange
    await instance.close()

asyncio.run(main())
```



### Websockets

```Python
import sys
from gate import GateWs

### on Windows, uncomment below:
# if sys.platform == 'win32':
# 	asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())

async def main():
    instance = GateWs({})
    while True:
        ob = await instance.watch_order_book("BTC/USDC")
        print(ob)
        # orders = await instance.watch_orders("BTC/USDC")

    # once you are done with the exchange
    await instance.close()

asyncio.run(main())
```





#### Raw call

You can also construct custom requests to available "implicit" endpoints

```Python
        request = {
            'type': 'candleSnapshot',
            'req': {
                'coin': coin,
                'interval': tf,
                'startTime': since,
                'endTime': until,
            },
        }
        response = await instance.public_post_info(request)
```


## Available methods

### REST Unified

- `create_expired_option_market(self, symbol: str)`
- `create_market_buy_order_with_cost(self, symbol: str, cost: float, params: dict = {})`
- `create_order_request(self, symbol: Str, type: Str, side: Str, amount: Num, price: Num = None, params: dict = {})`
- `create_order(self, symbol: str, type: OrderType, side: OrderSide, amount: float, price: Num = None, params: dict = {})`
- `create_orders_request(self, orders: list[OrderRequest], params: dict = {})`
- `create_orders(self, orders: list[OrderRequest], params: dict = {})`
- `fetch_balance(self, params: dict = {})`
- `fetch_borrow_interest(self, code: Str = None, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_canceled_and_closed_orders(self, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_canceled_orders(self, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_closed_orders(self, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_currencies(self, params: dict = {})`
- `fetch_deposit_address(self, code: str, params: dict = {})`
- `fetch_deposit_addresses_by_network(self, code: str, params: dict = {})`
- `fetch_deposit_withdraw_fees(self, codes: Strings = None, params: dict = {})`
- `fetch_deposits(self, code: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_finished_orders(self, method: str, symbol: Str, since: Int, limit: Int, orderParams: dict)`
- `fetch_funding_history(self, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_funding_rate_history(self, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_funding_rate(self, symbol: str, params: dict = {})`
- `fetch_funding_rates(self, symbols: Strings = None, params: dict = {})`
- `fetch_future_markets(self, params: dict = {})`
- `fetch_greeks(self, symbol: str, params: dict = {})`
- `fetch_ledger(self, code: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_leverage_tiers(self, symbols: Strings = None, params: dict = {})`
- `fetch_leverage(self, symbol: str, params: dict = {})`
- `fetch_leverages(self, symbols: Strings = None, params: dict = {})`
- `fetch_liquidations(self, symbol: str, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_market_leverage_tiers(self, symbol: str, params: dict = {})`
- `fetch_markets(self, params: dict = {})`
- `fetch_my_liquidations(self, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_my_settlement_history(self, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_my_trades(self, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_network_deposit_address(self, code: str, params: dict = {})`
- `fetch_ohlcv(self, symbol: str, timeframe: str = '1m', since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_open_interest_history(self, symbol: str, timeframe='5m', since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_open_orders(self, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_option_chain(self, code: str, params: dict = {})`
- `fetch_option_markets(self, params: dict = {})`
- `fetch_option_ohlcv(self, symbol: str, timeframe: Str = '1m', since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_option_underlyings(self)`
- `fetch_option(self, symbol: str, params: dict = {})`
- `fetch_order_book(self, symbol: str, limit: Int = None, params: dict = {})`
- `fetch_order_request(self, id: str, symbol: Str = None, params: dict = {})`
- `fetch_order_trades(self, id: str, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_order(self, id: str, symbol: Str = None, params: dict = {})`
- `fetch_orders_by_status(self, status: str, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_position(self, symbol: str, params: dict = {})`
- `fetch_positions_history(self, symbols: Strings = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_positions(self, symbols: Strings = None, params: dict = {})`
- `fetch_settlement_history(self, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_spot_markets(self, params: dict = {})`
- `fetch_stock_markets(self, params: dict = {})`
- `fetch_stock_orders(self, market: Market, openOnly: bool, since: Int, limit: Int, orderParams: dict)`
- `fetch_swap_markets(self, params: dict = {})`
- `fetch_ticker(self, symbol: str, params: dict = {})`
- `fetch_tickers(self, symbols: Strings = None, params: dict = {})`
- `fetch_time(self, params: dict = {})`
- `fetch_trades(self, symbol: str, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_trading_fee(self, symbol: str, params: dict = {})`
- `fetch_trading_fees(self, params: dict = {})`
- `fetch_transaction_fees(self, codes: Strings = None, params: dict = {})`
- `fetch_underlying_assets(self, params: dict = {})`
- `fetch_withdrawals(self, code: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `add_margin(self, symbol: str, amount: float, params: dict = {})`
- `borrow_cross_margin(self, code: str, amount: float, params: dict = {})`
- `borrow_isolated_margin(self, symbol: str, code: str, amount: float, params: dict = {})`
- `cancel_all_orders(self, symbol: Str = None, params: dict = {})`
- `cancel_order(self, id: str, symbol: Str = None, params: dict = {})`
- `cancel_orders_for_symbols(self, orders: list[CancellationRequest], params: dict = {})`
- `cancel_orders(self, ids: list[str], symbol: Str = None, params: dict = {})`
- `close_position(self, symbol: str, side: Str = None, params: dict = {})`
- `describe(self)`
- `edit_order_request(self, id: str, symbol: Str, type: OrderType, side: OrderSide, amount: Num = None, price: Num = None, params: dict = {})`
- `edit_order(self, id: str, symbol: str, type: OrderType, side: OrderSide, amount: Num = None, price: Num = None, params: dict = {})`
- `edit_orders(self, orders: list[OrderRequest], params: dict = {})`
- `gate_amendment_json(self, request: dict)`
- `gate_client_order_id(self, clientOrderId: str)`
- `gate_stock_base(self, item: dict)`
- `get_gate_futures_signed_amount(self, symbol: Str, side: Str, amount: Num)`
- `get_margin_mode(self, trigger: Bool, params: dict)`
- `get_settlement_currencies(self, type: Str, method: Str)`
- `is_gate_futures_contract_with_decimal_size(self, market: Market)`
- `is_gate_stock(self, market: Market)`
- `modify_margin_helper(self, symbol: str, amount: Num, params: dict = {})`
- `multi_order_spot_prepare_request(self, market: Market = None, trigger: Bool = False, params: dict = {})`
- `nonce(self)`
- `prepare_orders_by_status_request(self, status: Str, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `prepare_request(self, market: Market = None, type: Str = None, params: dict = {})`
- `reduce_margin(self, symbol: str, amount: float, params: dict = {})`
- `repay_cross_margin(self, code: str, amount: float, params: dict = {})`
- `repay_isolated_margin(self, symbol: str, code: str, amount: float, params: dict = {})`
- `request_borrow_interest(self, isUnifiedAccount: bool, isolated: bool, request: dict)`
- `request_order_book(self, market: Market, request: dict)`
- `request_orders_by_status(self, type: str, status: str, trigger: bool, request: dict)`
- `request_risk_limit_tiers(self, type: str, request: dict)`
- `request_tickers(self, market: Market, request: dict, query: dict)`
- `safe_market(self, marketId: Str = None, market: Market = None, delimiter: Str = None, marketType: Str = None)`
- `set_leverage(self, leverage: int, symbol: Str = None, params: dict = {})`
- `set_position_mode(self, hedged: bool, symbol: Str = None, params: dict = {})`
- `set_sandbox_mode(self, enable: bool)`
- `spot_order_prepare_request(self, market: Market = None, trigger: Bool = False, params: dict = {})`
- `stock_order_request(self, symbol: str, type: OrderType, side: OrderSide, amount: float, price: Num, orderParams: dict)`
- `transfer(self, code: str, amount: float, fromAccount: str, toAccount: str, params: dict = {})`
- `upgrade_unified_trade_account(self, params: dict = {})`
- `withdraw(self, code: str, amount: float, address: str, params: dict = {})`

### REST Raw

- `public_stock_get_symbols(request)`
- `public_stock_get_symbols_detail(request)`
- `public_stock_get_market_symbol_orderbook(request)`
- `public_stock_get_exchanges(request)`
- `public_stock_get_fee_rate(request)`
- `public_crossex_get_rule_symbols(request)`
- `public_crossex_get_rule_open_capacity(request)`
- `public_crossex_get_rule_risk_limits(request)`
- `public_crossex_get_transfers_coin(request)`
- `public_wallet_get_currency_chains(request)`
- `public_unified_get_currencies(request)`
- `public_unified_get_history_loan_rate(request)`
- `public_spot_get_currencies(request)`
- `public_spot_get_currencies_currency(request)`
- `public_spot_get_currency_pairs(request)`
- `public_spot_get_currency_pairs_currency_pair(request)`
- `public_spot_get_tickers(request)`
- `public_spot_get_order_book(request)`
- `public_spot_get_trades(request)`
- `public_spot_get_candlesticks(request)`
- `public_spot_get_time(request)`
- `public_spot_get_insurance_history(request)`
- `public_margin_get_uni_currency_pairs(request)`
- `public_margin_get_uni_currency_pairs_currency_pair(request)`
- `public_margin_get_loan_margin_tiers(request)`
- `public_margin_get_currency_pairs(request)`
- `public_margin_get_currency_pairs_currency_pair(request)`
- `public_margin_get_funding_book(request)`
- `public_margin_get_cross_currencies(request)`
- `public_margin_get_cross_currencies_currency(request)`
- `public_flash_swap_get_currency_pairs(request)`
- `public_flash_swap_get_currencies(request)`
- `public_futures_get_settle_contracts(request)`
- `public_futures_get_settle_contracts_contract(request)`
- `public_futures_get_settle_order_book(request)`
- `public_futures_get_settle_trades(request)`
- `public_futures_get_settle_candlesticks(request)`
- `public_futures_get_settle_premium_index(request)`
- `public_futures_get_settle_tickers(request)`
- `public_futures_get_settle_funding_rate(request)`
- `public_futures_get_settle_insurance(request)`
- `public_futures_get_settle_contract_stats(request)`
- `public_futures_get_settle_index_constituents_index(request)`
- `public_futures_get_settle_liq_orders(request)`
- `public_futures_get_settle_risk_limit_tiers(request)`
- `public_futures_get_settle_adl_risk_states(request)`
- `public_futures_post_settle_funding_rates(request)`
- `public_delivery_get_settle_contracts(request)`
- `public_delivery_get_settle_contracts_contract(request)`
- `public_delivery_get_settle_order_book(request)`
- `public_delivery_get_settle_trades(request)`
- `public_delivery_get_settle_candlesticks(request)`
- `public_delivery_get_settle_tickers(request)`
- `public_delivery_get_settle_insurance(request)`
- `public_delivery_get_settle_risk_limit_tiers(request)`
- `public_options_get_underlyings(request)`
- `public_options_get_expirations(request)`
- `public_options_get_contracts(request)`
- `public_options_get_contracts_contract(request)`
- `public_options_get_settlements(request)`
- `public_options_get_settlements_contract(request)`
- `public_options_get_order_book(request)`
- `public_options_get_tickers(request)`
- `public_options_get_underlying_tickers_underlying(request)`
- `public_options_get_candlesticks(request)`
- `public_options_get_underlying_candlesticks(request)`
- `public_options_get_trades(request)`
- `public_earn_get_uni_currencies(request)`
- `public_earn_get_uni_currencies_currency(request)`
- `public_earn_get_dual_investment_plan(request)`
- `public_earn_get_structured_products(request)`
- `public_earn_get_dual_project_recommend(request)`
- `public_earn_get_fixed_term_product(request)`
- `public_earn_get_fixed_term_product_asset_list(request)`
- `public_loan_get_collateral_currencies(request)`
- `public_loan_get_multi_collateral_currencies(request)`
- `public_loan_get_multi_collateral_ltv(request)`
- `public_loan_get_multi_collateral_fixed_rate(request)`
- `public_loan_get_multi_collateral_current_rate(request)`
- `private_stock_get_users_assets(request)`
- `private_stock_get_orders(request)`
- `private_stock_get_orders_history(request)`
- `private_stock_get_orders_deals(request)`
- `private_stock_get_positions(request)`
- `private_stock_get_transactions(request)`
- `private_stock_get_users_balance_records(request)`
- `private_stock_post_orders(request)`
- `private_stock_post_positions_close(request)`
- `private_stock_post_transactions(request)`
- `private_stock_put_users_margin_feature(request)`
- `private_stock_put_orders_order_id(request)`
- `private_stock_delete_orders(request)`
- `private_stock_delete_orders_order_id(request)`
- `private_crossex_get_transfers(request)`
- `private_crossex_get_orders_order_id(request)`
- `private_crossex_get_accounts(request)`
- `private_crossex_get_positions_leverage(request)`
- `private_crossex_get_margin_positions_leverage(request)`
- `private_crossex_get_positions_margin_mode(request)`
- `private_crossex_get_interest_rate(request)`
- `private_crossex_get_fee(request)`
- `private_crossex_get_positions(request)`
- `private_crossex_get_security_positions(request)`
- `private_crossex_get_margin_positions(request)`
- `private_crossex_get_adl_rank(request)`
- `private_crossex_get_open_orders(request)`
- `private_crossex_get_history_orders(request)`
- `private_crossex_get_history_positions(request)`
- `private_crossex_get_history_margin_positions(request)`
- `private_crossex_get_history_margin_interests(request)`
- `private_crossex_get_history_trades(request)`
- `private_crossex_get_account_book(request)`
- `private_crossex_get_coin_discount_rate(request)`
- `private_crossex_get_market_tickers(request)`
- `private_crossex_get_market_funding_info(request)`
- `private_crossex_get_prediction_rule_symbols(request)`
- `private_crossex_get_fund_accounts(request)`
- `private_crossex_get_fund_account_book(request)`
- `private_crossex_get_prediction_orders_order_id(request)`
- `private_crossex_get_prediction_open_orders(request)`
- `private_crossex_get_prediction_history_orders(request)`
- `private_crossex_get_prediction_history_trades(request)`
- `private_crossex_get_prediction_positions(request)`
- `private_crossex_get_prediction_history_positions(request)`
- `private_crossex_post_transfers(request)`
- `private_crossex_post_orders(request)`
- `private_crossex_post_batch_cancel_orders(request)`
- `private_crossex_post_convert_quote(request)`
- `private_crossex_post_convert_orders(request)`
- `private_crossex_post_positions_leverage(request)`
- `private_crossex_post_margin_positions_leverage(request)`
- `private_crossex_post_position(request)`
- `private_crossex_post_positions_margin_mode(request)`
- `private_crossex_post_positions_margin(request)`
- `private_crossex_post_prediction_orders(request)`
- `private_crossex_put_orders_order_id(request)`
- `private_crossex_put_accounts(request)`
- `private_crossex_delete_orders_order_id(request)`
- `private_crossex_delete_prediction_orders_order_id(request)`
- `private_withdrawals_post_withdrawals(request)`
- `private_withdrawals_post_push(request)`
- `private_withdrawals_delete_withdrawals_withdrawal_id(request)`
- `private_wallet_get_deposit_address(request)`
- `private_wallet_get_withdrawals(request)`
- `private_wallet_get_deposits(request)`
- `private_wallet_get_sub_account_transfers(request)`
- `private_wallet_get_order_status(request)`
- `private_wallet_get_withdraw_status(request)`
- `private_wallet_get_sub_account_balances(request)`
- `private_wallet_get_sub_account_margin_balances(request)`
- `private_wallet_get_sub_account_futures_balances(request)`
- `private_wallet_get_sub_account_cross_margin_balances(request)`
- `private_wallet_get_saved_address(request)`
- `private_wallet_get_fee(request)`
- `private_wallet_get_total_balance(request)`
- `private_wallet_get_small_balance(request)`
- `private_wallet_get_small_balance_history(request)`
- `private_wallet_get_push(request)`
- `private_wallet_get_getlowcapexchangelist(request)`
- `private_wallet_get_transfers(request)`
- `private_wallet_post_transfers(request)`
- `private_wallet_post_sub_account_transfers(request)`
- `private_wallet_post_sub_account_to_sub_account(request)`
- `private_wallet_post_small_balance(request)`
- `private_subaccounts_get_sub_accounts(request)`
- `private_subaccounts_get_sub_accounts_user_id(request)`
- `private_subaccounts_get_sub_accounts_user_id_keys(request)`
- `private_subaccounts_get_sub_accounts_user_id_keys_key(request)`
- `private_subaccounts_post_sub_accounts(request)`
- `private_subaccounts_post_sub_accounts_user_id_keys(request)`
- `private_subaccounts_post_sub_accounts_user_id_lock(request)`
- `private_subaccounts_post_sub_accounts_user_id_unlock(request)`
- `private_subaccounts_put_sub_accounts_user_id_keys_key(request)`
- `private_subaccounts_delete_sub_accounts_user_id_keys_key(request)`
- `private_unified_get_accounts(request)`
- `private_unified_get_borrowable(request)`
- `private_unified_get_transferable(request)`
- `private_unified_get_transferables(request)`
- `private_unified_get_batch_borrowable(request)`
- `private_unified_get_loans(request)`
- `private_unified_get_loan_records(request)`
- `private_unified_get_interest_records(request)`
- `private_unified_get_risk_units(request)`
- `private_unified_get_unified_mode(request)`
- `private_unified_get_estimate_rate(request)`
- `private_unified_get_currency_discount_tiers(request)`
- `private_unified_get_loan_margin_tiers(request)`
- `private_unified_get_leverage_user_currency_config(request)`
- `private_unified_get_leverage_user_currency_setting(request)`
- `private_unified_get_delta_neutral(request)`
- `private_unified_get_estimated_quick_repayment(request)`
- `private_unified_get_account_mode(request)`
- `private_unified_post_loans(request)`
- `private_unified_post_portfolio_calculator(request)`
- `private_unified_post_leverage_user_currency_setting(request)`
- `private_unified_post_collateral_currencies(request)`
- `private_unified_post_delta_neutral(request)`
- `private_unified_post_leverage_user_setting(request)`
- `private_unified_post_quick_repayment(request)`
- `private_unified_post_account_mode(request)`
- `private_unified_put_unified_mode(request)`
- `private_spot_get_fee(request)`
- `private_spot_get_batch_fee(request)`
- `private_spot_get_accounts(request)`
- `private_spot_get_account_book(request)`
- `private_spot_get_open_orders(request)`
- `private_spot_get_orders(request)`
- `private_spot_get_orders_order_id(request)`
- `private_spot_get_my_trades(request)`
- `private_spot_get_price_orders(request)`
- `private_spot_get_price_orders_order_id(request)`
- `private_spot_get_pov_orders(request)`
- `private_spot_get_pov_orders_order_id(request)`
- `private_spot_post_batch_orders(request)`
- `private_spot_post_cross_liquidate_orders(request)`
- `private_spot_post_orders(request)`
- `private_spot_post_cancel_batch_orders(request)`
- `private_spot_post_countdown_cancel_all(request)`
- `private_spot_post_amend_batch_orders(request)`
- `private_spot_post_price_orders(request)`
- `private_spot_post_pov_orders(request)`
- `private_spot_delete_orders(request)`
- `private_spot_delete_orders_order_id(request)`
- `private_spot_delete_price_orders(request)`
- `private_spot_delete_price_orders_order_id(request)`
- `private_spot_delete_pov_orders(request)`
- `private_spot_delete_pov_orders_order_id(request)`
- `private_spot_patch_orders_order_id(request)`
- `private_margin_get_accounts(request)`
- `private_margin_get_account_book(request)`
- `private_margin_get_funding_accounts(request)`
- `private_margin_get_auto_repay(request)`
- `private_margin_get_transferable(request)`
- `private_margin_get_uni_estimate_rate(request)`
- `private_margin_get_uni_loans(request)`
- `private_margin_get_uni_loan_records(request)`
- `private_margin_get_uni_interest_records(request)`
- `private_margin_get_uni_borrowable(request)`
- `private_margin_get_user_loan_margin_tiers(request)`
- `private_margin_get_user_account(request)`
- `private_margin_get_loans(request)`
- `private_margin_get_loans_loan_id(request)`
- `private_margin_get_loans_loan_id_repayment(request)`
- `private_margin_get_loan_records(request)`
- `private_margin_get_loan_records_loan_record_id(request)`
- `private_margin_get_borrowable(request)`
- `private_margin_get_cross_accounts(request)`
- `private_margin_get_cross_account_book(request)`
- `private_margin_get_cross_loans(request)`
- `private_margin_get_cross_loans_loan_id(request)`
- `private_margin_get_cross_repayments(request)`
- `private_margin_get_cross_interest_records(request)`
- `private_margin_get_cross_transferable(request)`
- `private_margin_get_cross_estimate_rate(request)`
- `private_margin_get_cross_borrowable(request)`
- `private_margin_post_auto_repay(request)`
- `private_margin_post_uni_loans(request)`
- `private_margin_post_leverage_user_market_setting(request)`
- `private_margin_post_loans(request)`
- `private_margin_post_merged_loans(request)`
- `private_margin_post_loans_loan_id_repayment(request)`
- `private_margin_post_cross_loans(request)`
- `private_margin_post_cross_repayments(request)`
- `private_margin_patch_loans_loan_id(request)`
- `private_margin_patch_loan_records_loan_record_id(request)`
- `private_margin_delete_loans_loan_id(request)`
- `private_flash_swap_get_orders(request)`
- `private_flash_swap_get_orders_order_id(request)`
- `private_flash_swap_post_orders(request)`
- `private_flash_swap_post_orders_preview(request)`
- `private_futures_get_settle_accounts(request)`
- `private_futures_get_settle_account_book(request)`
- `private_futures_get_settle_positions(request)`
- `private_futures_get_settle_positions_contract(request)`
- `private_futures_get_settle_get_leverage_contract(request)`
- `private_futures_get_settle_dual_comp_positions_contract(request)`
- `private_futures_get_settle_orders(request)`
- `private_futures_get_settle_orders_timerange(request)`
- `private_futures_get_settle_orders_order_id(request)`
- `private_futures_get_settle_my_trades(request)`
- `private_futures_get_settle_my_trades_timerange(request)`
- `private_futures_get_settle_position_close(request)`
- `private_futures_get_settle_liquidates(request)`
- `private_futures_get_settle_auto_deleverages(request)`
- `private_futures_get_settle_fee(request)`
- `private_futures_get_settle_risk_limit_table(request)`
- `private_futures_get_settle_price_orders(request)`
- `private_futures_get_settle_price_orders_order_id(request)`
- `private_futures_get_settle_autoorder_v1_trail_list(request)`
- `private_futures_get_settle_autoorder_v1_trail_detail(request)`
- `private_futures_get_settle_autoorder_v1_trail_change_log(request)`
- `private_futures_get_settle_autoorder_v1_chase_list(request)`
- `private_futures_get_settle_autoorder_v1_chase_detail(request)`
- `private_futures_post_settle_positions_contract_margin(request)`
- `private_futures_post_settle_positions_contract_leverage(request)`
- `private_futures_post_settle_positions_contract_set_leverage(request)`
- `private_futures_post_settle_positions_contract_risk_limit(request)`
- `private_futures_post_settle_positions_cross_mode(request)`
- `private_futures_post_settle_dual_comp_positions_cross_mode(request)`
- `private_futures_post_settle_dual_mode(request)`
- `private_futures_post_settle_set_position_mode(request)`
- `private_futures_post_settle_dual_comp_positions_contract_margin(request)`
- `private_futures_post_settle_dual_comp_positions_contract_leverage(request)`
- `private_futures_post_settle_dual_comp_positions_contract_risk_limit(request)`
- `private_futures_post_settle_orders(request)`
- `private_futures_post_settle_batch_orders(request)`
- `private_futures_post_settle_countdown_cancel_all(request)`
- `private_futures_post_settle_batch_cancel_orders(request)`
- `private_futures_post_settle_batch_amend_orders(request)`
- `private_futures_post_settle_bbo_orders(request)`
- `private_futures_post_settle_price_orders(request)`
- `private_futures_post_settle_autoorder_v1_trail_create(request)`
- `private_futures_post_settle_autoorder_v1_trail_stop(request)`
- `private_futures_post_settle_autoorder_v1_trail_stop_all(request)`
- `private_futures_post_settle_autoorder_v1_trail_update(request)`
- `private_futures_post_settle_autoorder_v1_chase_create(request)`
- `private_futures_post_settle_autoorder_v1_chase_stop(request)`
- `private_futures_post_settle_autoorder_v1_chase_stop_all(request)`
- `private_futures_put_settle_orders_order_id(request)`
- `private_futures_put_settle_price_orders_amend_order_id(request)`
- `private_futures_put_settle_price_orders_order_id(request)`
- `private_futures_delete_settle_orders(request)`
- `private_futures_delete_settle_orders_order_id(request)`
- `private_futures_delete_settle_price_orders(request)`
- `private_futures_delete_settle_price_orders_order_id(request)`
- `private_delivery_get_settle_accounts(request)`
- `private_delivery_get_settle_account_book(request)`
- `private_delivery_get_settle_positions(request)`
- `private_delivery_get_settle_positions_contract(request)`
- `private_delivery_get_settle_orders(request)`
- `private_delivery_get_settle_orders_order_id(request)`
- `private_delivery_get_settle_my_trades(request)`
- `private_delivery_get_settle_position_close(request)`
- `private_delivery_get_settle_liquidates(request)`
- `private_delivery_get_settle_settlements(request)`
- `private_delivery_get_settle_price_orders(request)`
- `private_delivery_get_settle_price_orders_order_id(request)`
- `private_delivery_post_settle_positions_contract_margin(request)`
- `private_delivery_post_settle_positions_contract_leverage(request)`
- `private_delivery_post_settle_positions_contract_risk_limit(request)`
- `private_delivery_post_settle_orders(request)`
- `private_delivery_post_settle_price_orders(request)`
- `private_delivery_delete_settle_orders(request)`
- `private_delivery_delete_settle_orders_order_id(request)`
- `private_delivery_delete_settle_price_orders(request)`
- `private_delivery_delete_settle_price_orders_order_id(request)`
- `private_options_get_my_settlements(request)`
- `private_options_get_accounts(request)`
- `private_options_get_account_book(request)`
- `private_options_get_positions(request)`
- `private_options_get_positions_contract(request)`
- `private_options_get_position_close(request)`
- `private_options_get_orders(request)`
- `private_options_get_orders_order_id(request)`
- `private_options_get_my_trades(request)`
- `private_options_get_mmp(request)`
- `private_options_post_orders(request)`
- `private_options_post_countdown_cancel_all(request)`
- `private_options_post_mmp(request)`
- `private_options_post_mmp_reset(request)`
- `private_options_put_orders_order_id(request)`
- `private_options_delete_orders(request)`
- `private_options_delete_orders_order_id(request)`
- `private_earn_get_uni_lends(request)`
- `private_earn_get_uni_lend_records(request)`
- `private_earn_get_uni_interests_currency(request)`
- `private_earn_get_uni_interest_records(request)`
- `private_earn_get_uni_interest_status_currency(request)`
- `private_earn_get_uni_chart(request)`
- `private_earn_get_uni_rate(request)`
- `private_earn_get_staking_eth2_rate_records(request)`
- `private_earn_get_dual_orders(request)`
- `private_earn_get_dual_balance(request)`
- `private_earn_get_structured_orders(request)`
- `private_earn_get_staking_coins(request)`
- `private_earn_get_staking_order_list(request)`
- `private_earn_get_staking_award_list(request)`
- `private_earn_get_staking_assets(request)`
- `private_earn_get_dual_order_refund_preview(request)`
- `private_earn_get_fixed_term_user_lend(request)`
- `private_earn_get_fixed_term_user_history(request)`
- `private_earn_get_autoinvest_coins(request)`
- `private_earn_get_autoinvest_config(request)`
- `private_earn_get_autoinvest_orders(request)`
- `private_earn_get_autoinvest_plans_detail(request)`
- `private_earn_get_autoinvest_plans_list_info(request)`
- `private_earn_get_autoinvest_plans_records(request)`
- `private_earn_get_uni_currencies(request)`
- `private_earn_get_uni_currencies_currency(request)`
- `private_earn_post_uni_lends(request)`
- `private_earn_post_staking_eth2_swap(request)`
- `private_earn_post_dual_orders(request)`
- `private_earn_post_structured_orders(request)`
- `private_earn_post_staking_swap(request)`
- `private_earn_post_dual_order_refund(request)`
- `private_earn_post_dual_modify_order_reinvest(request)`
- `private_earn_post_fixed_term_user_lend(request)`
- `private_earn_post_fixed_term_user_pre_redeem(request)`
- `private_earn_post_autoinvest_min_invest_amount(request)`
- `private_earn_post_autoinvest_plans_add_position(request)`
- `private_earn_post_autoinvest_plans_create(request)`
- `private_earn_post_autoinvest_plans_stop(request)`
- `private_earn_post_autoinvest_plans_update(request)`
- `private_earn_put_uni_interest_reinvest(request)`
- `private_earn_patch_uni_lends(request)`
- `private_loan_get_collateral_orders(request)`
- `private_loan_get_collateral_orders_order_id(request)`
- `private_loan_get_collateral_repay_records(request)`
- `private_loan_get_collateral_collaterals(request)`
- `private_loan_get_collateral_total_amount(request)`
- `private_loan_get_collateral_ltv(request)`
- `private_loan_get_multi_collateral_orders(request)`
- `private_loan_get_multi_collateral_orders_order_id(request)`
- `private_loan_get_multi_collateral_repay(request)`
- `private_loan_get_multi_collateral_mortgage(request)`
- `private_loan_get_multi_collateral_currency_quota(request)`
- `private_loan_get_collateral_currencies(request)`
- `private_loan_get_multi_collateral_currencies(request)`
- `private_loan_get_multi_collateral_ltv(request)`
- `private_loan_get_multi_collateral_fixed_rate(request)`
- `private_loan_get_multi_collateral_current_rate(request)`
- `private_loan_post_collateral_orders(request)`
- `private_loan_post_collateral_repay(request)`
- `private_loan_post_collateral_collaterals(request)`
- `private_loan_post_multi_collateral_orders(request)`
- `private_loan_post_multi_collateral_repay(request)`
- `private_loan_post_multi_collateral_mortgage(request)`
- `private_account_get_detail(request)`
- `private_account_get_main_keys(request)`
- `private_account_get_rate_limit(request)`
- `private_account_get_stp_groups(request)`
- `private_account_get_stp_groups_stp_id_users(request)`
- `private_account_get_stp_groups_debit_fee(request)`
- `private_account_get_debit_fee(request)`
- `private_account_post_stp_groups(request)`
- `private_account_post_stp_groups_stp_id_users(request)`
- `private_account_post_debit_fee(request)`
- `private_account_delete_stp_groups_stp_id_users(request)`
- `private_rebate_get_agency_transaction_history(request)`
- `private_rebate_get_agency_commission_history(request)`
- `private_rebate_get_partner_transaction_history(request)`
- `private_rebate_get_partner_commission_history(request)`
- `private_rebate_get_partner_sub_list(request)`
- `private_rebate_get_broker_commission_history(request)`
- `private_rebate_get_broker_transaction_history(request)`
- `private_rebate_get_user_info(request)`
- `private_rebate_get_user_sub_relation(request)`
- `private_rebate_get_partner_data_aggregated(request)`
- `private_otc_get_get_user_def_bank(request)`
- `private_otc_get_order_list(request)`
- `private_otc_get_stable_coin_order_detail(request)`
- `private_otc_get_stable_coin_order_list(request)`
- `private_otc_get_order_detail(request)`
- `private_otc_get_bank_list(request)`
- `private_otc_get_bank_bank_supplement_checklist(request)`
- `private_otc_post_quote(request)`
- `private_otc_post_order_create(request)`
- `private_otc_post_stable_coin_order_create(request)`
- `private_otc_post_order_paid(request)`
- `private_otc_post_order_cancel(request)`
- `private_otc_post_bank_create(request)`
- `private_otc_post_bank_delete(request)`
- `private_otc_post_bank_set_default(request)`
- `private_otc_post_bank_personal_bank_supplement(request)`
- `private_otc_post_bank_enterprise_bank_supplement(request)`
- `private_otc_post_upload_pre_upload(request)`

### WS Unified

- `describe(self)`
- `describe_data(self)`
- `create_order_ws(self, symbol: str, type: OrderType, side: OrderSide, amount: float, price: Num = None, params: dict = {})`
- `create_orders_ws(self, orders: list[OrderRequest], params: dict = {})`
- `cancel_all_orders_ws(self, symbol: Str = None, params: dict = {})`
- `cancel_order_ws(self, id: str, symbol: Str = None, params: dict = {})`
- `edit_order_ws(self, id: str, symbol: str, type: OrderType, side: OrderSide, amount: Num = None, price: Num = None, params: dict = {})`
- `fetch_order_ws(self, id: str, symbol: Str = None, params: dict = {})`
- `fetch_open_orders_ws(self, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_closed_orders_ws(self, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `fetch_orders_by_status_ws(self, status: str, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `watch_order_book(self, symbol: str, limit: Int = None, params: dict = {})`
- `un_watch_order_book(self, symbol: str, params: dict = {})`
- `get_cache_index(self, orderBook: dict, cache: list)`
- `watch_ticker(self, symbol: str, params: dict = {})`
- `watch_tickers(self, symbols: Strings = None, params: dict = {})`
- `un_watch_ticker(self, symbol: str, params: dict = {})`
- `un_watch_tickers(self, symbols: Strings = None, params: dict = {})`
- `watch_bids_asks(self, symbols: Strings = None, params: dict = {})`
- `un_watch_bids_asks(self, symbols: Strings = None, params: dict = {})`
- `subscribe_watch_tickers_and_bids_asks(self, symbols: Strings = None, callerMethodName: Str = None, params: dict = {})`
- `un_subscribe_tickers_and_bids_asks(self, symbols: Strings, callerMethodName: str, prefix: str, topic: str, params: dict = {})`
- `watch_trades(self, symbol: str, since: Int = None, limit: Int = None, params: dict = {})`
- `watch_trades_for_symbols(self, symbols: list[str], since: Int = None, limit: Int = None, params: dict = {})`
- `un_watch_trades_for_symbols(self, symbols: list[str], params: dict = {})`
- `un_watch_trades(self, symbol: str, params: dict = {})`
- `watch_ohlcv(self, symbol: str, timeframe: str = '1m', since: Int = None, limit: Int = None, params: dict = {})`
- `un_watch_ohlcv(self, symbol: str, timeframe: str = '1m', params: dict = {})`
- `watch_my_trades(self, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `watch_balance(self, params: dict = {})`
- `watch_positions(self, symbols: Strings = None, since: Int = None, limit: Int = None, params: dict = {})`
- `set_positions_cache(self, client: Client, type: str, symbols: Strings = None)`
- `load_positions_snapshot(self, client: Client, messageHash: str, type: str)`
- `watch_orders(self, symbol: Str = None, since: Int = None, limit: Int = None, params: dict = {})`
- `watch_my_liquidations(self, symbol: str, since: Int = None, limit: Int = None, params: dict = {})`
- `watch_my_liquidations_for_symbols(self, symbols: list[str], since: Int = None, limit: Int = None, params: dict = {})`
- `stock_ws_id(self, market: Market)`
- `ws_market_ids(self, symbols: list[str], stock: bool)`
- `get_url_by_market(self, market: Market)`
- `get_type_by_market(self, market: Market)`
- `get_url_by_market_type(self, type: Str, isInverse: Bool = False)`
- `get_market_type_by_url(self, url: str)`
- `subscribe_public(self, url: Str, messageHash: str, payload: list, channel: Str, params: dict = {}, subscription: dict | None = None)`
- `subscribe_public_multiple(self, url: Str, messageHashes: list[str], payload: list, channel: Str, params: dict = {})`
- `un_subscribe_public_multiple(self, url: Str, topic: str, symbols: list[str], messageHashes: list[str], subMessageHashes: list[str], payload: list, channel: Str, params: dict = {})`
- `authenticate(self, url: Str, messageType: str)`
- `subscribe_private(self, url: Str, messageHash: str, payload: list | None, channel: str, params: dict, requiresUid: Bool = False)`

## Contribution
- Give us a star :star:
- Fork and Clone! Awesome
- Select existing issues or create a new issue.