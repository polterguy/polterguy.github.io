---
title: "Elliptic curve cryptography with Hyperlambda"
description: "Creating elliptic curve keypairs on P-256, P-384 or P-521, signing and verifying with ECDSA, and encrypting and decrypting with ECIES, using the cryptography slots of Hyperlambda."
generated: true
---

This page is part of the [magic.lambda.crypto](/plugins/magic.lambda.crypto/) documentation.

## Elliptic curve cryptography

Elliptic curve cryptography gives you the same security as RSA with much smaller keys, and creating a key pair
is almost instant. A P-256 key is roughly as strong as a 3072 bit RSA key. The following slots are the elliptic
curve equivalents of the RSA slots.

* __[crypto.ec.create-key]__ - Creates a new elliptic curve keypair
* __[crypto.ec.encrypt]__ - Encrypts a message for an elliptic curve public key using ECIES
* __[crypto.ec.decrypt]__ - Decrypts a message encrypted with **[crypto.ec.encrypt]**
* __[crypto.ec.sign]__ - Cryptographically signs a message using ECDSA
* __[crypto.ec.verify]__ - Verifies an ECDSA signature of some message

They take the same arguments as **[crypto.rsa.create-key]**, **[crypto.rsa.encrypt]** and the other RSA slots, except that **[crypto.ec.create-key]** takes a **[curve]**
argument instead of **[strength]**. Supported curves are `P-256` (default), `P-384` and `P-521`. Keys are returned
in the same DER formats as RSA keys, implying SubjectPublicKeyInfo for the public key and PKCS#8 for the private
key, as base64 encoded strings, or raw `byte[]` if you pass in **[raw]**, with the same **[fingerprint]** and
**[fingerprint-raw]** children. Keys using any other curve are rejected, also when you load them from somewhere else.

```
.message:Some message you want to encrypt

crypto.ec.create-key
   curve:P-256

crypto.ec.encrypt:x:@.message
   public-key:x:@crypto.ec.create-key/*/public

crypto.ec.decrypt:x:@crypto.ec.encrypt
   private-key:x:@crypto.ec.create-key/*/private

crypto.ec.sign:x:@.message
   private-key:x:@crypto.ec.create-key/*/private

crypto.ec.verify:x:@.message
   signature:x:@crypto.ec.sign
   public-key:x:@crypto.ec.create-key/*/public
```

Elliptic curve keys cannot encrypt directly, so **[crypto.ec.encrypt]** uses ECIES. It creates an ephemeral key
pair on the recipient's curve, derives a 256 bit AES key from the ECDH shared secret using HKDF-SHA256, with the
ephemeral public key as context, and encrypts the message using AES-GCM. The result is the length of the ephemeral
public key as `int`, the ephemeral public key in DER format, and the AES encrypted content. There is no size
limit on the message, as opposed to **[crypto.rsa.encrypt]** which can only encrypt a few hundred bytes. If the
package is tampered with, or you use the wrong private key, **[crypto.ec.decrypt]** throws an exception.

Signatures are ECDSA with SHA256, DER encoded, using deterministic nonces according to RFC 6979, implying signing
the same message with the same key always produces the same signature. Just like **[crypto.rsa.verify]**,
**[crypto.ec.verify]** throws an exception if the signature does not match, and returns nothing if it does.

You can also use elliptic curve keys with **[crypto.encrypt]**, **[crypto.decrypt]**, **[crypto.sign]** and
**[crypto.verify]**, and with **[auth.ticket.create]** to sign JWT tokens with ES256.

---

[&larr; RSA cryptography with Hyperlambda](/plugins/magic.lambda.crypto/rsa/) | [all of magic.lambda.crypto](/plugins/magic.lambda.crypto/) | [Symmetric cryptography using AES &rarr;](/plugins/magic.lambda.crypto/aes/)
