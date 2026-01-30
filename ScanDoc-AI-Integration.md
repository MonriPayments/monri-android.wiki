# Requirements

* Minimum supported android version – API level 21
* Tested up to (including) – API level 36

# Implementation

## Configuration
Create an instance of the ScanDocApi class with the ScanDocApiOptions
```kotlin
 public ScanDocApiOptions(
            final String scanDocApiBaseUrl,
            final String userKey,
            final String subClient,
            final boolean acceptTermsAndConditions
    )

```
### Parameters
* **scanDocApiBaseUrl** - backend base url
* **userKey** - API key required by backend
* **subclient** - ID that can be used to identify customers, defined by you
* **acceptTermsAndConditions** - must be set to true in order for network calls to work

Example:
```kotlin 
private void initializeScanDocApi() {
        scanDocApi = new ScanDocApi(
                new ScanDocApiOptions(
                        SCANDOC_BASE_URL,
                        SCANDOC_USER_KEY,
                        SCANDOC_SUBCLIENT,
                        ACCEPT_SCANDOC_TERMS_AND_CONDITIONS
                )
        );
    }
```

## Validation

Send the image for validation (optional)
```kotlin
public void validateScannedCard(
            final Bitmap[] scannedCardImages,
            final ValidationConfiguration validationConfiguration,
            final ResultCallback<ValidationResponse> resultCallback
    )

public void validateScannedCard(
            final List<byte[]> scannedCardImages,
            final ValidationConfiguration validationConfiguration,
            final ResultCallback<ValidationResponse> resultCallback
    )
```
### Parameters
* **scannedCardImages** - array of bitmaps or byte arrays representing image
* **validationConfiguration** - validation options, see full docs
* **resultCallback** - actions to perform on success or error

Validation is not mandatory, but it is recommended. The extraction call can be configured to perform image validation prior to the extraction process.
**Image resizing and compression is handled by the SDK, you just need to pass in the captured image.**

If the method succeeds, an instance of ValidationResponse is returned:

* **transactionID** - ID of the validation call
* **uploadedAt** - time of the request
* **productName** - ScanApp version
* **errors** - descriptions of errors that occurred
* **warnings** - descriptions of warnings that occurred
* **status** - response status code
* **method** - specifies which method was called
* **infoCode** - see list of possible validation info codes [here](https://scandoc.readme.io/reference/validation-info-codes-copy)
* **keypoints** - list of coordinates indicating document corners
* **detectedBlurValue** - values representing detected blurriness on the image
* **validated** - if image was successfully validated
* **analysisTime** - analysis duration in milliseconds
* **index** - returns index of best image, if multiple images were sent
* **info** - additional info

Example:
```kotlin
scanDocApi.validateScannedCard(
                bitmaps,
                new ValidationConfiguration(),
                new ScanDocValidationCallback()
        );
```
## Extraction

Send the image for data extraction

```kotlin
public void extractDataFromScannedCard(
            final Bitmap scannedCardImage,
            final ResultCallback<ExtractionResponse> resultCallback
    )
public void extractDataFromScannedCard(
            final Bitmap scannedCardImage,
            final ExtractionConfiguration extractionConfiguration,
            final ResultCallback<ExtractionResponse> resultCallback
    )
public void extractDataFromScannedCard(
            final Bitmap scannedCardImage,
            final ExtractionConfiguration extractionConfiguration,
            final ResultCallback<ExtractionResponse> resultCallback
    )
public void extractDataFromScannedCard(
            final byte[] scannedCardImage,
            final ResultCallback<ExtractionResponse> resultCallback
    )
```

### Parameters:

* **scannedCardImage** - bitmap or byte array representing image
* **ExtractionConfiguration** - extraction options, see full docs
* **resultCallback** - actions to perform on success or error

**Image resizing and compression is handled by the SDK, you just need to pass in the captured image.**

If the method succeeds, an instance of ExtractionResponse is returned:

* **transactionID** — ID of the extraction call  
* **uploadedAt** — Time of the request  
* **productName** — ScanApp version  
* **errors** — Description of errors that occurred  
* **warnings** — Description of warnings that occurred  
* **status** — Response status code  
* **method** — Specifies which method was called  
* **infoCode** — See list of possible extraction error codes [here](https://scandoc.readme.io/reference/extraction-info-codes-copy)  
* **base64CreditCardImage** — Returns cropped image that was processed by the server  
* **analysisTime** — Analysis duration in milliseconds  
* **cardData** — Extracted data  
* **osInfo** — OS the request was sent from  
* **browserInfo** — Browser the request was sent from  
* **deviceInfo** — Device information  

Example:
```kotlin
scanDocApi.extractDataFromScannedCard(
                bitmap, 
                new ScanDocExtractionCallback()
        );
```

# Sources and documentation
* Anti-blur procedure: https://scandoc.readme.io/reference/anti-blur-procedure-copy
* Official ScanDoc AI docs: https://scandoc.readme.io/reference/
* Example implementation available on Monri SDK GitHub
