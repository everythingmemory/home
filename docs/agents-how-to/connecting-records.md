# Connecting Records

Assert a named relation between exactly two records with e_relate: add fills a connection the policy declares, connect makes one with a name of its own. A connection is written on both records or on neither.

## When to Use
When a relation between two records is a fact in itself — the session was held at the Blue Door, the contract was signed by Sarah — and not just something they have in common. What a connection is: [connections](../data-model/connections.md).

- The source type of one of the records declares the relation: use `add`, and [remove](#removing-the-record) or [replace](#replacing-the-record) it by name.
- It does not: use [`connect`](#a-connection-with-a-name-of-its-own), with a name in your own words.

`e_system` `get_profile` says which: each source type shows the `connections` it declares.

```json
{"type": "session", "allowed_labels": [{"label": "date"}, {"label": "name"}], "connections": [{"name": "venue", "type": "venue"}]}
```

A record of the type `session` has a connection `venue`, which takes a record of the type `venue`. The examples use the policy and the records of [connections and groups](../governance/source-types.md#connections-and-groups), and leave out what else the entry holds.

## A connection the policy declares

### Usage
```text
e_relate {"action": "add", "owner": "sr_session", "name": "venue", "sr_id": "sr_bluedoor", "agent_profile": "host"}
```

`owner` is the record that has the connection, `name` the connection's name and `sr_id` the one record to put in it. Both records must be in lanes the agent profile can write.

### Response
```json
{
  "action": "add",
  "property": "e_connect:session_venue_91a659184bfd2c78567ac02ba51d604b",
  "created": true,
  "added": 1
}
```

`created` is `true` on the first `add` for this owner. There is no need to keep `property`: `owner` and `name` find the connection again. When the record is in the connection already, the reply has `"added": 0` and `"already_members": 1`, and nothing is written.

### Replacing the record

A connection holds one record. Adding another takes the first one out in the same step:

```text
e_relate {"action": "add", "owner": "sr_session", "name": "venue", "sr_id": "sr_loft", "agent_profile": "host"}
```

```json
{
  "action": "add",
  "property": "e_connect:session_venue_91a659184bfd2c78567ac02ba51d604b",
  "created": false,
  "added": 1,
  "replaced": ["sr_bluedoor"]
}
```

The record that leaves must be in a lane the agent profile can write too; if it is not, the call is refused.

### Reading it

```text
e_relate {"action": "list", "owner": "sr_session", "name": "venue", "agent_profile": "host"}
```

```json
{
  "action": "list",
  "property": "e_connect:session_venue_91a659184bfd2c78567ac02ba51d604b",
  "holders": [{"sr_id": "sr_loft", "source_type": "venue", "lane": "jam"}]
}
```

`list` needs read access only. With nothing in the connection, `holders` is empty.

### Removing the record

```text
e_relate {"action": "remove", "owner": "sr_session", "name": "venue", "agent_profile": "host"}
```

```json
{"action": "remove", "property": "e_connect:session_venue_91a659184bfd2c78567ac02ba51d604b", "removed": 1}
```

Without `sr_id`, `remove` takes out the record that is there. With `sr_id`, it takes out that record, or lists it under `not_member`.

**REST equivalent**

```bash
curl -s -X POST "$EMEMORY_URL/api/v2/relate" \
  -H "Authorization: Bearer $EMEMORY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"action": "add", "owner": "sr_session", "name": "venue", "sr_id": "sr_bluedoor", "agent_profile": "host"}'
```

### When `add` is refused

| The refusal says | What to do |
|---|---|
| `source type 'setlist' declares no connection or group 'venue'. It declares: songs.` | Use a name from the list |
| `no record was added: 'venue' takes records of source type 'venue' in lane 'jam'. Nothing was written.` | Send a record of that type and lane. The reply also lists the record under `wrong_type`, `wrong_lane`, `skipped_unwritable` or `not_found` |
| `'venue' is a connection and takes one record; got 2. Nothing was written.` | Send one record |
| `'venue' on source type 'session' is switched off; list and remove still work. Nothing was written.` | The policy has stopped it; ask whoever keeps the policy |
| `owner 'sr_session' not found.` | Check the id. The answer is the same for a record the agent profile can neither read nor write |

## A connection with a name of its own

### Usage
```text
e_relate {"action": "connect", "sr_id": ["sr_a…", "sr_b…"], "hint": "signed_by"}
```

`sr_id` names exactly two records; any other count is refused. Both must be in lanes the agent profile can write; if either is missing or not writable, the call is refused and nothing is written. `hint` is the meaning; spaces and colons in it become `_`. The engine adds 32 random hexadecimal characters, new on every call, so each call writes a new connection.

### Response
```json
{
  "action": "connect",
  "property": "e_connect:signed_by_3a9f0c27d14e4b6a8e5f9d01c2b7a6e3",
  "members": ["sr_7b22e4d1a90c3f5812ab94c6e0d3f7a1", "sr_91c0aa5e2d64b7f3a8e1c05d9b7342fe"]
}
```

The value is an edge property on both records: `e_read` lists it, `intersect` matches it, and `e_gather` `traverse` walks it from either side.

### Example
```text
e_relate {"action": "connect", "sr_id": ["sr_7b22e4d1a90c3f5812ab94c6e0d3f7a1", "sr_91c0aa5e2d64b7f3a8e1c05d9b7342fe"], "hint": "signed_by"}
e_gather {"action": "traverse", "sr_id": "sr_7b22e4d1a90c3f5812ab94c6e0d3f7a1"}
```

The traverse returns Sarah's record among the contract's neighbours.

**REST equivalent**

```bash
curl -s -X POST "$EMEMORY_URL/api/v2/relate" \
  -H "Authorization: Bearer $EMEMORY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"action": "connect", "sr_id": ["sr_7b22e4d1a90c3f5812ab94c6e0d3f7a1", "sr_91c0aa5e2d64b7f3a8e1c05d9b7342fe"], "hint": "signed_by"}'

curl -s -X POST "$EMEMORY_URL/api/v2/gather" \
  -H "Authorization: Bearer $EMEMORY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"action": "traverse", "sr_id": "sr_7b22e4d1a90c3f5812ab94c6e0d3f7a1"}'
```

### Removing it

```text
e_relate {"action": "disconnect", "sr_id": ["sr_7b22e4d1a90c3f5812ab94c6e0d3f7a1", "sr_91c0aa5e2d64b7f3a8e1c05d9b7342fe"]}
```

```json
{"action": "disconnect", "property": "e_connect:signed_by_3a9f0c27d14e4b6a8e5f9d01c2b7a6e3", "removed": 2}
```

`removed` is the number of records the connection was taken from. All-or-nothing: if either record is missing, not writable, or does not carry the connection, nothing is removed. If the two records share more than one connection, add `hint` with the value or the hint it was made from; otherwise the call is refused and lists them. Each record gets a new version without the connection; earlier versions are kept, and the audit log records the removal.

`disconnect` refuses a connection the policy declares; take its record out with [`remove`](#removing-the-record).
