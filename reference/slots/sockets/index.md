---
title: "sockets.* slots"
description: "The 7 slots named sockets.* in Magic Cloud and Hyperlambda, each with its own page."
generated: true
---

7 slots, each with its own page and JSON declaration. See [how this reference is built](/reference/slots/).

| Slot | Description |
|---|---|
| [`sockets.connection.enter-group`](/reference/slots/sockets/sockets.connection.enter-group/) | Adds the current connection to a socket group. |
| [`sockets.connection.leave-group`](/reference/slots/sockets/sockets.connection.leave-group/) | Removes the current connection from a socket group. |
| [`sockets.signal`](/reference/slots/sockets/sockets.signal/) | Pushes a SignalR message to clients; without [roles], [users], [groups] or [clients] it reaches only sockets connected with /sockets?channel=<channel>. |
| [`sockets.user.add-to-group`](/reference/slots/sockets/sockets.user.add-to-group/) | Adds a user to a socket group. |
| [`sockets.user.remove-from-group`](/reference/slots/sockets/sockets.user.remove-from-group/) | Removes a user from a socket group. |
| [`sockets.users`](/reference/slots/sockets/sockets.users/) | Lists connected socket users, optionally filtered by username. |
| [`sockets.users.count`](/reference/slots/sockets/sockets.users.count/) | Counts connected socket users, optionally filtered by username. |

