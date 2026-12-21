---
title: "[crypto.ec.sign]"
description: "crypto.ec.sign is a slot in the crypto namespace of Magic Cloud. Signs data using ECDSA with SHA256."
generated: true
llms: false
slot_json: "/reference/slots/crypto/crypto.ec.sign/slot.json"
---

`crypto.ec.sign` is a slot in the `crypto` namespace, in Hyperlambda, the language of Magic Cloud. Signs data using ECDSA with SHA256.

* **Value** (`text,binary-content`), required: Content to sign
* **Returns**: Resolves to the DER encoded signature as base64 text or raw bytes when [raw] is true

### Arguments

Required arguments come first, then the optional ones in the order they are declared.

| Argument | Type | Required | Description |
|---|---|---|---|
| `[private-key]` | string\|byte[] | yes | Private key for the elliptic curve operation. |
| `[raw]` | bool | no | Whether to return raw bytes instead of encoded text. Default: `false`. |

### Guide

[How to use `crypto.ec.sign`](/plugins/magic.lambda.crypto/crypto.ec.sign/)

### JSON declaration

This is the complete declaration of `crypto.ec.sign`, as the running system describes it. It is also published as [slot.json](slot.json).

<details markdown="1" class="slot-declaration">
<summary>JSON declaration</summary>

```json
{
  "name": "crypto.ec.sign",
  "description": "Signs data using ECDSA with SHA256",
  "signature": {
    "input": {
      "kind": "text,binary-content",
      "description": "Content to sign",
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
      "kind": "ec-signature,fingerprint-source",
      "description": "Resolves to the DER encoded signature as base64 text or raw bytes when [raw] is true"
    }
  }
}
```

</details>

---

[&larr; `crypto.ec.encrypt`](/reference/slots/crypto/crypto.ec.encrypt/) | [all `crypto.*` slots](/reference/slots/crypto/) | [`crypto.ec.verify` &rarr;](/reference/slots/crypto/crypto.ec.verify/)

