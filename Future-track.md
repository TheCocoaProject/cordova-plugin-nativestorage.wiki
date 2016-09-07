# How do we see the future for this plugin?

- ~~We're currently implementing a new API with `getItem`and `setItem`. The old one isn't broken.~~
- ~~Windows platform support~~
- Encryption
 * Based on passphrase of user
 * Based on encryption key (AES) stored in a KeyStore (Android)/KeyChain (iOS) of the native platform

## Encryption API (not yet implemented)

```javascript
NativeStorage.setItem("reference_to_value",<value>, <encryption-configuration>, <success-callback>, <error-callback>);
```

`<encryption-configuration>` is an object:
* mode (String) = password/key/none
* value (String) = password

Examples:
* storing a value with a password:
```javascript
NativeStorage.setItem("reference_to_value",<value>, {mode:"password",value:"NotSoSecretPassword"}, <success-callback>, <error-callback>);
```

* storing a value with a key:
```javascript
NativeStorage.setItem("reference_to_value",<value>, {mode:"key"}, <success-callback>, <error-callback>);
```
