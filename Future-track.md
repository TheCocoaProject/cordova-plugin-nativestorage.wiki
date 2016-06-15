# How do we see the future for this plugin?

- ~~We're currently implementing a new API with `getItem`and `setItem`. The old one isn't broken.~~
- Windows platform support
- Encryption
 * Based on passphrase of user
 * Based on encryption key (AES) stored in a KeyStore (Android)/KeyChain (iOS) of the native platform

## Encryption API (not yet implemented)

```javascript
NativeStorage.setItem("reference_to_value",<value>, <encryption-configuration>, <success-callback>, <error-callback>);
```

`<encryption-configuration>` is an object:
* mode (String) = password/key/none
* value (String) = password/reference_to_a_key

Examples:
* storing a value with a password:
```javascript
NativeStorage.setItem("reference_to_value",<value>, {mode:"password",value:"NotSoSecretPassword"}, <success-callback>, <error-callback>);
```

* storing a value with a key with the reference `"key2_ref"`:
```javascript
NativeStorage.setItem("reference_to_value",<value>, {mode:"key",value:"key2_ref"}, <success-callback>, <error-callback>);
```
