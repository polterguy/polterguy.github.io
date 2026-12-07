---
title: "[tasks.delete]"
description: "tasks.delete is a slot in the tasks namespace of Magic Cloud. Removes a stored task by ID along with any of its scheduled future runs."
generated: true
llms: false
slot_json: "/reference/slots/tasks/tasks.delete/slot.json"
---

`tasks.delete` is a slot in the `tasks` namespace, in Hyperlambda, the language of Magic Cloud. Removes a stored task by ID along with any of its scheduled future runs.

* **Value** (`task-id`), optional: Task ID to delete

### Arguments

Required arguments come first, then the optional ones in the order they are declared.

| Argument | Type | Required | Description |
|---|---|---|---|
| `[id]` | string | no | Task ID, used in place of the slot's value. |

### Guide

[How to use `tasks.delete`](/plugins/magic.lambda.scheduler/tasks.delete/)

### JSON declaration

This is the complete declaration of `tasks.delete`, as the running system describes it. It is also published as [slot.json](slot.json).

<details markdown="1" class="slot-declaration">
<summary>JSON declaration</summary>

```json
{
  "name": "tasks.delete",
  "description": "Removes a stored task by ID along with any of its scheduled future runs",
  "signature": {
    "input": {
      "kind": "task-id",
      "description": "Task ID to delete",
      "required": false,
      "mode": "ValueOrExpression"
    },
    "children": {
      "id": {
        "type": "string",
        "kind": "task-id",
        "description": "Task ID, used in place of the slot's value",
        "required": false,
        "mode": "ValueOrExpression",
        "cardinality": "ZeroOrOne",
        "role": "Option",
        "projection": "Value"
      }
    }
  }
}
```

</details>

---

[&larr; `tasks.create`](/reference/slots/tasks/tasks.create/) | [all `tasks.*` slots](/reference/slots/tasks/) | [`tasks.execute` &rarr;](/reference/slots/tasks/tasks.execute/)

