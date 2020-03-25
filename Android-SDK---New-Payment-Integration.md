# Monri Android SDK - New Payment Integration
Our Android libraries let you easily accept mobile payments inside any Android app.

Monri has created a Java library for Android, allowing you to easily submit payments from an Android app. With our mobile library, we address PCI compliance by eliminating the need to send card data directly to your server. Instead, our libraries send the card data directly to our servers, where we can convert them to tokens.

Recently we've added a new way of simplified payment integration in your app.

It consist of two steps:
- create new payment on merchant's backend
- confirm created payment on merchant's mobile application using SDK

New integration is designed to guide customer through payment process in app. 

It reduces integration time significantly simple by requiring implementation of two endpoints on merchant's backend.

Continue following this wiki to learn how to create payment on backend.

## Creating new payment on merchant's backend

This step is preferably executed when you have enough information to create customer's order.

For simplicity we'll show example using [curl](https://curl.haxx.se/).

To create payment on our backend you'll need:
- `merchant_key` (available on merchant's dashboard)
- `authenticity_token` (available on merchant's dashboard)

Additionally we require following fields:
- `amount: Integer` - amount is in minor units, ie. 10.24 USD is send as 1024
- `order_number: String(min_length: 2, max_length: 40)` - unique order identifier
- `currency: String(min_length: 3, max_length: 3)` - One of supported currencies (BAM, HRK, EUR, USD, CHF etc)
- `transaction_type: String` - possible values are: `authorize` or `purchase`
- `order_info: String(min_length: 3, max_length: 100)` - short description of order being processed

Optionally we offer setting payment scenario, which can be one of:
- `scenario: String` - possible values are: `charge` or `add_payment_method` 

Scenario `charge` charges customer amount. Depending on `transaction_type` amount is reserved (authorize) or captured (purchase).

Scenario `add_payment_method` provides simple way to implement 'Save card for future payments' functionality.