Slack paybot integration w/ digipay v2

Slack commands by @user1
* /paybot register <BITCOIN ADDRESS> return QR code to pay fee to SITE ADDRESS
   address written to DB after payment. Upsert address.
* /paybot unregister <BITCOIN ADDRESS> removes address from DB. 
* /paybot send XBT 0.04 to @user2  
   @user1 pays @user2 this amount
   if @userid in DB then return QR code with @user2 BTC address and amount.
   if @userid not in DB return Error object msg" Not subscribed. Subscription prices..... Please send USD to this address..."
   if @userid does not have a bitcoin_address return Error object, msg "Please ask @user2 to register a BTC address first
* /paybot help lists commands

After 1/2 confirmations, both @user1 and @user2 are notified privately that payment has been made, incl. amount and timestamp.





API
Now:
POST request initializes payment associated w/ a project to a randomly chosen address via Blockonomics
Future:
Get request initializes payment associated w/ @user2 who has preregistered a BTC address. 
- DB stores user _slackid versus BTC_address

API POST request now

<gateway domain>/api/v1/transaction/

{
    "token": "...",
    "project_code": "...",
    "amount_btc": 100.00,
    "amount_usd": 100.00,
    "email": "john@example.com"
}

returns (if not error)
{
    "url": "<gateway domain>/<transaction uuid4 id>/"
}

Future:

{
    "{@user2._slackid}": "...",
    "amount": 0.001, 
    "currency": "XBT"

}

returns (if not error)
{
    "QR code": ..png.
}


Callback
when confirmations received, slack sent callback displays "payment of amount + timestamp made successfully @user1 @user2"
privately to both users.
