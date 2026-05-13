# Requirements

* Minimum supported API level 23

# Setup

1. Add the play-services-wallet dependency to your build.gradle file:

`implementation "com.google.android.gms:play-services-wallet:19.4.0"`

2. In your application manifest, add the metadata for the google pay wallet within the application tags:

`<meta-data
    android:name="com.google.android.gms.wallet.api.enabled"
    android:value="true"/>
`
# Implementation

There are 3 possible approaches to implementing Google Pay with the Monri SDK:

## Implementation flow 1

This approach is the most flexible, but requires the client application to perform the most steps. The client application must:

* Handle the setup of Google Pay
* Call the startGooglePayPayment() method of the MonriApi class to obtain JSON Data
* Call the PaymentsClient isreadyToPay() method
* Prepare and add the PayButton
* Call the PaymentsClient loadPaymentData() method
* Create a GooglePayPayment with the payment method data returned by google
* Call the confirmPayment() method of the Monri class

For a sample implementation, see the GooglePayActivity class in the test application.

## Implementation flow 2 - Use the GooglePayHandler

Create an instance of the GooglePayHandler, and implement the GooglePayHandlerCallbacks. 

With this approach, the GooglePayHandler class prepares an instance of the PayButton and returns it to the client application, via the GooglePayHandlerCallbacks:

```kotlin
private void proceedWithGooglePay() {
    final GooglePayHandler googlePayHandler = createGooglePayHandler();

    final GooglePayPayment payment = new GooglePayPayment(GooglePayPayment.Provider.GOOGLE_PAY);
    
    final ConfirmPaymentParams confirmPaymentParams;
    confirmPaymentParams = ConfirmPaymentParams.create(
            paymentId,
            payment.toPaymentMethodParams(),
            TransactionParams.create().set(testCustomerParams)
    );

    googlePayHandler.startGooglePayPayment(confirmPaymentParams);
}
@NonNull
private GooglePayHandler createGooglePayHandler() {
    final ButtonOptions.Builder buttonOptionsBuilder = ButtonOptions.newBuilder()
            .setButtonTheme(ButtonConstants.ButtonType.ORDER)
            .setButtonType(ButtonConstants.ButtonTheme.LIGHT)
            .setCornerRadius(10);

    return new GooglePayHandler(
            this,
            this,
            WalletConstants.ENVIRONMENT_TEST,
            monri,
            buttonOptionsBuilder,
            this
    );
}
@Override
public void onGooglePayButtonReady(final PayButton payButton) {
    googlePayButtonContainer.addView(payButton);
}
@Override
public void onConfirmGooglePayPaymentDataReady(final ConfirmPaymentParams googlePayConfirmPaymentParams) {
    monri.confirmPayment(googlePayConfirmPaymentParams, this::onConfirmPaymentResult);
}
@Override
public void onGooglePayError(final GooglePayHandlerException googlePayHandlerException) {
    // handle the error
}
```

## Implementation flow 3 - SDK handles everything

The SDK handles the PayButton and data processing completely.

Simply call the confirmPayment method of the Monri class and pass in a GooglePayPayment (without the googlePaymentMethodData parameter). You can also pass in button customization options via the GooglePayButtonOptions.

```kotlin
final GooglePayPayment payment = new GooglePayPayment(GooglePayPayment.Provider.GOOGLE_PAY);

final ConfirmPaymentParams confirmPaymentParams;
confirmPaymentParams = ConfirmPaymentParams.create(
        paymentId,
        payment.toPaymentMethodParams(),
        TransactionParams.create().set(testCustomerParams)
);

final GooglePayButtonOptions googlePayButtonOptions = new GooglePayButtonOptions(
        ButtonConstants.ButtonType.ORDER,
        ButtonConstants.ButtonTheme.LIGHT,
        5
);

monri.confirmPayment(confirmPaymentParams, this::onConfirmPaymentResult, googlePayButtonOptions);

```
