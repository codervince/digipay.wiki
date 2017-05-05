Slack paybot integration w/ digipay

Slack commands
/paybot register <BITCOIN ADDRESS> (overwrites existing address)
/paybot pay @user2 XBT 0.04 (@user1 implied pays @user2 this amount less 5% fee which goes to pre-defined address)


POST /paybot pay returns QR code in private space to allow @user1 to make payment
When payment is made API callback notifies @user2 and @user1 privately.

Errors
If @user2 has not registered an address write help for /register command to main window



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
