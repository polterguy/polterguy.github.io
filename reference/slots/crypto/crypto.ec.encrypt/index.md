---
title: "[crypto.ec.encrypt]"
description: "crypto.ec.encrypt is a slot in the crypto namespace of Magic Cloud. Encrypts data for an elliptic curve public key using ECIES (ECDH, HKDF-SHA256 and AES-GCM)."
generated: true
llms: false
slot_json: "/reference/slots/crypto/crypto.ec.encrypt/slot.json"
---

`crypto.ec.encrypt` is a slot in the `crypto` namespace, in Hyperlambda, the language of Magic Cloud. Encrypts data for an elliptic curve public key using ECIES (ECDH, HKDF-SHA256 and AES-GCM).

* **Value** (`text,binary-content`), required: Content to encrypt
* **Returns**: Resolves to the encrypted package as base64 text or raw bytes when [raw] is true

### Arguments

Required arguments come first, then the optional ones in the order they are declared.

| Argument | Type | Required | Description |
|---|---|---|---|
| `[public-key]` | string\|byte[] | yes | Public key for the elliptic curve operation. |
| `[raw]` | bool | no | Whether to return raw bytes instead of encoded text. Default: `false`. |

### Guide

[How to use `crypto.ec.encrypt`](/plugins/magic.lambda.crypto/crypto.ec.encrypt/)

### JSON declaration

This is the complete declaration of `crypto.ec.encrypt`, as the running system describes it. It is also published as [slot.json](slot.json).

<details markdown="1" class="slot-declaration">
<summary>JSON declaration</summary>

```json
{
  "name": "crypto.ec.encrypt",
  "description": "Encrypts data for an elliptic curve public key using ECIES (ECDH, HKDF-SHA256 and AES-GCM)",
  "signature": {
    "input": {
      "kind": "text,binary-content",
      "description": "Content to encrypt",
      "required": true,
      "mode": "ValueOrExpression"
    },
    "children": {
      "public-key": {
        "type": "string|byte[]",
        "kind": "ec-public-key",
        "description": "Public key for the elliptic curve operation",
        "required": true,
        "mode": "ValueOrExpression",
        "cardinality": "ExactlyOne",
        "role": "Option",
        "projection": "Value"
      },
      "raw": {
        "type": "bool",
        "description": "Whether to return raw bytes instead of encoded text",
        "required": false,
        "mode": "ValueOrExpression",
        "cardinality": "ZeroOrOne",
        "default": "false",
        "role": "Option",
        "projection": "Value"
      }
    },
    "output": {
      "mode": "Value",
      "kind": "ec-encrypted-package,fingerprint-source",
      "description": "Resolves to the encrypted package as base64 text or raw bytes when [raw] is true"
    }
  }
}
```

</details>

---

[&larr; `crypto.ec.decrypt`](/reference/slots/crypto/crypto.ec.decrypt/) | [all `crypto.*` slots](/reference/slots/crypto/) | [`crypto.ec.sign` &rarr;](/reference/slots/crypto/crypto.ec.sign/)

