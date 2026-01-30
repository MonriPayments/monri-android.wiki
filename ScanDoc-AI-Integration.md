# Requirements

Minimum supported android version – API level 21
Tested up to (including) – API level 36

# Implementation

1. Create an instance of the ScanDocApi class with the ScanDocApi options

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

2. Send the image for validation (optional)
```kotlin
scanDocApi.validateScannedCard(
                bitmaps,
                new ValidationConfiguration(),
                new ScanDocValidationCallback()
        );
```
3. Send the image for data extraction
```kotlin
scanDocApi.extractDataFromScannedCard(
                bitmap, 
                new ScanDocExtractionCallback()
        );
```

