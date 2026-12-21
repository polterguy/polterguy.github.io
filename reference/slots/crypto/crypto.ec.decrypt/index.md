---
title: "[crypto.ec.decrypt]"
description: "crypto.ec.decrypt is a slot in the crypto namespace of Magic Cloud. Decrypts ECIES encrypted data."
generated: true
llms: false
slot_json: "/reference/slots/crypto/crypto.ec.decrypt/slot.json"
---

`crypto.ec.decrypt` is a slot in the `crypto` namespace, in Hyperlambda, the language of Magic Cloud. Decrypts ECIES encrypted data.

* **Value** (`ec-encrypted-package`), required: Encrypted package to decrypt
* **Returns**: Resolves to the decrypted content as text or raw bytes when [raw] is true

### Arguments

Required arguments come first, then the optional ones in the order they are declared.

| Argument | Type | Required | Description |
|---|---|---|---|
| `[private-key]` | string\|byte[] | yes | Private key for the elliptic curve operation. |
| `[raw]` | bool | no | Whether to return raw bytes instead of encoded text. Default: `false`. |

### Guide

[How to use `crypto.ec.decrypt`](/plugins/magic.lambda.crypto/crypto.ec.decrypt/)

### JSON declaration

This is the complete declaration of `crypto.ec.decrypt`, as the running system describes it. It is also published as [slot.json](slot.json).

<details markdown="1" class="slot-declaration">
<summary>JSON declaration</summary>

```json
{
  "name": "crypto.ec.decrypt",
  "description": "Decrypts ECIES encrypted data",
  "signature": {
    "input": {
      "kind": "ec-encrypted-package",
      "description": "Encrypted package to decrypt",
      "required": true,
      "mode": "ValueOrExpression"
    },
    "children": {
      "private-key": {
        "type": "string|byte[]",
        "kind": "ec-private-key",
        "description": "Private key for the elliptic curve operation",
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
      "kind": "text,binary-content",
      "description": "Resolves to the decrypted content as text or raw bytes when [raw] is true"
    }
  }
}
```

</details>

---

[&larr; `crypto.ec.create-key`](/reference/slots/crypto/crypto.ec.create-key/) | [all `crypto.*` slots](/reference/slots/crypto/) | [`crypto.ec.encrypt` &rarr;](/reference/slots/crypto/crypto.ec.encrypt/)

