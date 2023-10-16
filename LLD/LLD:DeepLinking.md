# Deep Linking Ledger Live

## Protocols

Currently, Ledger Live will open with this scheme:

- ledgerlive://

## Routing

Every route is preceded by the protocol `ledgerlive://`.

Some routes allow you to use query params to pass additional context.

⚠️ You **should not** use anchor tag inside your deeplink ⚠️ 

This is especially true for [discover related deeplinks](#discover---live-discover-catalog).
 
Keep in mind that everything after an anchor tag is client side (in this case Ledger Live) and will then not be forwarded to the liveApp (even query params). Have a look at [this](https://stackoverflow.com/questions/12682952/proper-url-forming-with-a-query-string-and-an-anchor-hashtag) resource for more context.

### `portfolio` - Portfolio Page (default landing)

Parameters: None

Examples: 
- `ledgerlive://` _or_ `ledgerlive://portfolio`

### `accounts` - Accounts Page

Parameters: None

Examples:
- `ledgerlive://accounts` will redirect to accounts page

### `account` - Account Page

Parameters:
  - _currency_ (**required**): the ticker or name of the currency 

Examples:
 - `ledgerlive://account?currency=btc` will open the first bitcoin account found

### `send` - Send Flow

Parameters:
  - *currency* (**required**): the ticker of the currency 
  - *amount*: the amount to send
  - *recipient*: the address to send to

Examples:

- `ledgerlive://send` will redirect to send page
- `ledgerlive://send?currency=ethereum` will redirect to send page with the first ethereum account found
- `ledgerlive://send?currency=ethereum&recipient=0xex...xxx&amount=3` will redirect to send page with the first ethereum account found and recipient and amount prefilled

### `receive` - Receive Flow

Parameters:
- *currency* (**required**): the ticker or name of the currency 

Examples:
- `ledgerlive://receive?currency=ethereum` will redirect to receive page with the first ethereum account found

### `delegate` - Delegate Flow

Parameters:
- *currency* (**required**): the ticker or name of the currency 

Examples:
- `ledgerlive://receive?currency=tezos` will redirect to receive page with the first tezos account found

Only currency supported is currently tezos.

### `buy` - Buy Crypto Flow

Parameters: None

Examples:
- `ledgerlive://buy` will redirect to buy page

### `swap` - Swap Crypto Flow

Parameters: None

Examples:
- `ledgerlive://swap` will redirect to swap page

### `myledger` - Device Management Flow

Parameters:
- *installApp*: the search query to be pre-filled when MyLedger opens

Examples:
- `ledgerlive://myledger` will redirect to MyLedger page
- `ledgerlive://myledger?installApp=bitcoin` will redirect to MyLedger page with a pre-filled search for bitcoin

### `discover` - Live Discover Catalog

Parameters:
- *APP_ID*:  the url param app id
- *&{params}*:  the url query params that will be transmitted to the app, you should refer to each apps documentation in order to use them.

Examples:
- `ledgerlive://discover` will redirect to discover page
- `ledgerlive://discover/paraswap` will redirect to the discover catalog page of Paraswap
- `ledgerlive://discover/paraswap?accountId=1` will redirect to the discover catalog page of Paraswap with a pre-selected first account

### `earn` - Earn Dashboard

Examples:
- `ledgerlive://earn` will redirect to earn dashboard page
- `ledgerlive://earn?action=stake` will open staking flow
- `ledgerlive://earn?action=stake-account&accountId=1` will open staking flow with selected account prefilled
- `ledgerlive://earn?action=get-funds&currencyId=ethereum` will open buy drawer with specified currency

### `market` - Live Market Page

Parameters: None

Examples:
- `ledgerlive://market` will redirect to market page