[(click here to see the original documentation of libhydrogen)](https://github.com/jedisct1/libhydrogen/wiki/Secret-key-encryption)

## Example

```javascript
// The message to encrypt. Can be a string of arbitrary length.
msg = "message";
// The key is a Uint8Array of 32 byte length. Here it is generated securely by hydrogen.
key = hydrogen.secretbox_keygen();
// The message id, can be used as a nonce.
msgId = 0;
// The context is a 8-byte-long string. Read the Contexts Wiki-Page for further information.
context = "testtest";

// secretbox_encrypt will return a Uint8Array.
const ciphertext = hydrogen.secretbox_encrypt(msg, key, msgId, context);

// secretbox_decrypt will decrypt the message and return a new string.
try {
  const decipheredMessage = hydrogen.secretbox_decrypt(ciphertext, key, msgId, context);
} catch {
  // message forged!
}
```
## Purpose

This operation:
- Encrypts a message with a secret key to keep it confidential
- Computes a nonce and an authentication tag. This tag is used to make sure that the message hasn't been tampered with before decrypting it.

A single key is used both to encrypt/sign and verify/decrypt messages. For this reason, it is critical to keep the key confidential.

## Usage

```javascript
const key = hydrogen.secretbox_keygen();
```

The `hydrogen.secretbox_keygen()` function generates a secret key suitable for the `secretbox` API. It is a Uint8Array, the length is `hydrogen.secretbox_keybytes_size`.

```javascript
const decipheredMessage = hydrogen.secretbox_decrypt(ciphertext, key, msgId, context);
```

The `hydrogen.secretbox_decrypt()` function encrypts a message `ciphertext` with arbitrary length using an [[context|Contexts]] `context`, a secret key `key` and a message counter `msgId`.

It returns the ciphertext, whose length is `hydrogen.secretbox_headerbytes_size + new Blob([message]).size`.

The header includes an automatically-generated 160-bit nonce as well as a 128-bit authentication tag.

A nonce doesn't have to be provided: it is automatically computed using the output of the PRNG and a keyed hash of the message and its metadata. This prevents catastrophic failures even if the PRNG cannot be trusted. 

`msgId` is an optional message tag. For example, if 3 messages are sent to the same recipient using the same key, these messages can sequentially use `0`, `1` and `2` as identifiers.

If the recipient expects message `2`, but receives a message with a different identifier, it will not decrypt it even if it was encrypted with the correct key.

This can be used to discard duplicate or old messages.

A `msgId` doesn't have to be secret and it doesn't have to be sequential either. Some applications might prefer a coarse timestamp instead. Any value up to 2^64-1 is acceptable.

If this mechanism is not required by an application, using a constant `msgId` such as `0` is also totally fine. Message identifiers are optional and do not have to be unique.

```c
const decipheredMessage = hydrogen.secretbox_decrypt(ciphertext, key, msgId, context);
```

The `hydrogen.secretbox_decrypt()` function decrypts the ciphertext `ciphertext` using the secret key `key`, the context `context` and the message identifier `msgId`. 

If the authentication tag can be verified using these parameters, the function returns the decrypted message. The length of this decrypted message is `ciphertext.length() - hydrogen.secretbox_headerbytes_size`.

If the authentication tag doesn't appear to be valid for these parameters, the function throws an Error.

## Probes

*Not yet supported*

## Constants

```c
hydrogen.secretbox_keybytes_size // 32
hydrogen.secretbox_headerbytes_size //  36
```

## Algorithm

The construction is similar to the nonce misuse-resistant version of the NORX v3.0 AEAD construction, with the following differences:
- The header includes all the metadata, including the nonce
- Gimli is the permutation function
- Since this API doesn't delegate nonce generation to users, the synthetic nonce used for encryption is returned instead of the random nonce used to compute it.
