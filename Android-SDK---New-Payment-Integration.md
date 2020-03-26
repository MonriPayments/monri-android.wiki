# Monri Android SDK - New Payment Integration
Our Android libraries let you easily accept mobile payments inside any Android app.

Monri has created a Java library for Android, allowing you to easily submit payments from an Android app. With our mobile library, we address PCI compliance by eliminating the need to send card data directly to your server. Instead, our libraries send the card data directly to our servers, where we can convert them to tokens.

Recently we've added a new way of simplified payment integration in your app.

It consist of two steps:
- create new payment on merchant's backend
- confirm created payment on merchant's mobile application using SDK

New integration is designed to guide customer through payment process in app. 

It reduces integration time significantly simply by requiring implementation of two endpoints on merchant's backend.

Continue following this wiki to learn how to create payment on backend.

## Creating new payment on merchant's backend

This step is preferably executed when you have enough information to create customer's order.

For simplicity we'l show example using [curl](https://curl.haxx.se/) in PHP.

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

Request authentication is via `Authorization` header created from:
- schema: String = `WP3-v2`
- authenticity_token: String = value from merchant's configuration
- timestamp: Integer = unix timestamp (eg PHP's time())
- digest: String = sha512(merchant_key + timestamp + authenticity_token + body_as_string)

When we combine parts Authorization header should look like:
`Authorization: WP3-v2 authenticity_token timestamp digest`

Request endpoint is `<base_url>/v2/payment/new` where base_url is:
- `https://ipgtest.monri.com` for TEST environment
- `https://ipg.monri.com` for PROD environment

`NOTE`: Parametrize merchant_key, authenticity_token and base_url so it can be easily changed when you are ready for production environment.

Payment/new response contains:
- status: String: approved | declined
- id: String - Unique payment identifier used to track payment flow on Monri's side. Useful for debugging if something goes wrong. Save this value in your database.
- client_secret: String - Value you'l send to your application which then will use this secret to confirm payment using Monri Android SDK.

Request example in PHP:

```php
$data = [
  "amount" => 100,
  // unique order identifier
  "order_number" => 'random'. time(),
  "currency" => "EUR",
  "transaction_type" => "purchase",
  "order_info" => "Create payment session order info",
  "scenario" => 'charge'
];
$body_as_string = Json::encode($data); // use php's standard library equivalent if Json::encode is not available in your code
$base_url = 'https://ipgtest.monri.com'; // parametrize this value
$ch = curl_init($base_url . '/v2/payment/new');
curl_setopt($ch, CURLOPT_CUSTOMREQUEST, "POST");
curl_setopt($ch, CURLOPT_POSTFIELDS, $body_as_string);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, 1);
curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, 0);

$timestamp = time();
$digest = hash('sha512', $key . $timestamp .$authenticity_token. $data_string);
$authorization = "WP3-v2 $authenticity_token $timestamp  $digest";
            
curl_setopt($ch, CURLOPT_HTTPHEADER, array(
    'Content-Type: application/json',
    'Content-Length: ' . strlen($data_string),
    'Authorization: '.$authorization
  )
);

$result = curl_exec($ch);

if (curl_errno($ch)) {
  curl_close($ch);
  $response = ['client_secret' => null, 'status' => 'declined', 'error' => curl_error($ch)];
} else {
  curl_close($ch);
  $response = ['status' => 'approved', 'client_secret' => Json::decode($result)['client_secret']];
}

var_dump($response);
```
