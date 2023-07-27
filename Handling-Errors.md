# Handling Errors
Errors are currently returned as **StardustErrorCode**s which are unsigned integers corresponding to the **STARUDUST_ERROR_CODES** enum. If an operation completed succesfully then the return code will equal **STARDUST_ERROR_SUCCESS**, which is defined as zero.

## Translating Errors
If an error occurs and the user wishes to communicate a reason of faliure the function below can be used.
```C
STARDUST_FUNC const char* sd_TranslateError(StardustErrorCode error);
```
This will take an error code and translate it into a **const char*** format. They are currently not very verbose.