Many functions from this library require the presence of a context.

Similar to a type, a context is a 8 characters string describing what the function is going to be used for.

Its purpose is to mitigate accidental bugs by separating domains. The same function used with the same key but in two distinct contexts is likely to generate two different outputs.

Therefore, a key designed to encrypt data used in a specific context will not be able to decrypt data if accidentally used in another context.

Contexts don't have to be secret and can have a low entropy. Examples of contexts include `UserName`, `__auth__`, `pictures` and `userdata`.

If more convenient, it is also fine to use a single global context for a whole application. This will still prevent the same key from being mistakenly used by another application.

If you invoke a function with an invalid context (e.g. to small or too big), the function throws.

## Example

```javascript
msg = "message";
key = hydrogen.secretbox_keygen();

const ciphertext1 = hydrogen.secretbox_encrypt(msg, key, 0, "test1111");
const ciphertext2 = hydrogen.secretbox_encrypt(msg, key, 0, "test2222");

/* ciphertext1 != ciphertext2, even if the message, key and msgId are the same */
```