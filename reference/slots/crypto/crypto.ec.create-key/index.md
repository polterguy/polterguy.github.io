---
title: "[crypto.ec.create-key]"
description: "crypto.ec.create-key is a slot in the crypto namespace of Magic Cloud. Generates a fresh elliptic curve key pair; returns the public key and private key as separate child nodes for storage or distribution."
generated: true
llms: false
slot_json: "/reference/slots/crypto/crypto.ec.create-key/slot.json"
---

`crypto.ec.create-key` is a slot in the `crypto` namespace, in Hyperlambda, the language of Magic Cloud. Generates a fresh elliptic curve key pair; returns the public key and private key as separate child nodes for storage or distribution.

* **Returns**: Resolves to the generated elliptic curve key pair as child nodes

### Arguments

Required arguments come first, then the optional ones in the order they are declared.

| Argument | Type | Required | Description |
|---|---|---|---|
| `[curve]` | string | no | Elliptic curve: P-256, P-384, or P-521. Default: `P-256`. |
| `[seed]` | string\|byte[] | no | Optional extra seed for the random generator. |
| `[raw]` | bool | no | Whether to return raw bytes instead of encoded text. Default: `false`. |

### Guide

[How to use `crypto.ec.create-key`](/plugins/magic.lambda.crypto/crypto.ec.create-key/)

### JSON declaration

This is the complete declaration of `crypto.ec.create-key`, as the running system describes it. It is also published as [slot.json](slot.json).

<details markdown="1" class="slot-declaration">
<summary>JSON declaration</summary>

```json
{
  "name": "crypto.ec.create-key",
  "description": "Generates a fresh elliptic curve key pair; returns the public key and private key as separate child nodes for storage or distribution",
  "signature": {
    "children": {
      "curve": {
        "type": "string",
        "kind": "ec-curve",
        "description": "Elliptic curve: P-256, P-384, or P-521",
        "required": false,
        "mode": "ValueOrExpression",
        "cardinality": "ZeroOrOne",
        "default": "P-256",
        "role": "Option",
        "projection": "Value"
      },
      "seed": {
        "type": "string|byte[]",
        "kind": "crypto-seed",
        "description": "Optional extra seed for the random generator",
        "required": false,
        "mode": "ValueOrExpression",
        "cardinality": "ZeroOrOne",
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
      "mode": "Lambda",
      "kind": "ec-key-pair,lambda-tree",
      "description": "Resolves to the generated elliptic curve key pair as child nodes"
    }
  }
}
```

</details>

---

[&larr; `crypto.decrypt`](/reference/slots/crypto/crypto.decrypt/) | [all `crypto.*` slots](/reference/slots/crypto/) | [`crypto.ec.decrypt` &rarr;](/reference/slots/crypto/crypto.ec.decrypt/)

