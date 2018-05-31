[(click here to see the original documentation of libhydrogen)](https://github.com/jedisct1/libhydrogen/wiki/Secret-key-encryption)

## Example

```javascript
// The message to encrypt. Can be a string of arbitrary length.
const msg = "message";
// The key is a Uint8Array of 32 byte length. Here it is generated securely by hydrogen.
const key = hydrogen.secretbox_keygen();
// The message id, can be used as a nonce.
const msgId = 0;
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

```javascript
const decipheredMessage = hydrogen.secretbox_decrypt(ciphertext, key, msgId, context);
```

The `hydrogen.secretbox_decrypt()` function decrypts the ciphertext `ciphertext` using the secret key `key`, the context `context` and the message identifier `msgId`. 

If the authentication tag can be verified using these parameters, the function returns the decrypted message. The length of this decrypted message is `ciphertext.length() - hydrogen.secretbox_headerbytes_size`.

If the authentication tag doesn't appear to be valid for these parameters, the function throws an Error.

## Probes

In the decryption function, the whole ciphertext has to be processed before the authentication tag can be verified. Attackers can thus send large, invalid ciphertexts that will consume CPU resources before being eventually rejected.

Probes can help mitigate this. A probe is a 128-bit value computed from the MAC and a secret key, that can be quickly verified before decrypting the actual ciphertext if the probe happens to pass verification. The key can be the same as the one used for encryption.

- The sender sends the probe, along with the ciphertext
- The recipient reads the probe, verifies it. If it doesn't pass, the ciphertext can be ignored.
- If it does pass, the recipient can then decrypt the ciphertext, whose MAC will still be verified.

Probes do not replace MACs. They introduce a small overhead and they are just an initial barrier, only useful for online protocols, on servers accepting potentially large, untrusted messages. They do not protect against MITM attacks. However, they help against blind attackers flooding servers with large, invalid ciphertexts.

Only the first `secretbox_headerbytes_size` bytes of the ciphertext are required to create and verify a probe. A recipient can thus choose to only receive the first bytes of the ciphertext before downloading the rest if the probe verification passes.

```javascript
const probe = hydrogen.secretbox_probe_create(ciphertext, context, key);
```

The `hydrogen.secretbox_probe_create()` function computes a probe for the `ciphertext`, using a given `context`and a shared secret `key`.

The probe is put into `probe` whose size is `hydrogen.secretbox_probebytes_size` bytes.

```javascript
hydrogen.secretbox_probe_verify(probe, ciphertext, context, key)
```

The `hydrogen.secretbox_probe_verify()` function verifies that a received `probe` is valid for the `ciphertext`, using the `context` and the shared secret `key` that was initially used to compute the probe.

It throws an exception if the probe didn't pass verification

## Constants

```javascript
hydrogen.secretbox_contextbytes_size // 8
hydrogen.secretbox_headerbytes_size //  36
hydrogen.secretbox_keybytes_size // 32
hydrogen.secretbox_probebytes_size // 16

```

## Algorithm

The construction is similar to the nonce misuse-resistant version of the NORX v3.0 AEAD construction, with the following differences:
- The header includes all the metadata, including the nonce
- Gimli is the permutation function
- Since this API doesn't delegate nonce generation to users, the synthetic nonce used for encryption is returned instead of the random nonce used to compute it.
