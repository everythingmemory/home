# Connections

Agents that know how two records relate — this session was held at that venue — need to state that relation outright, so later agents find it rather than guess it from labels the two happen to share. A connection writes a named relation between exactly two records. A source type can declare the connections its records have, or a caller can give one a name of its own; either way it is matched like any edge property, followed ahead of widely shared ones when an agent walks the graph, and audited when it is written or removed.

Challenges addressed: [Context Window Limits and Lossy Compaction](../use-cases/beyond-the-context-window.md), [Multi-Agent Coordination](../use-cases/agent-swarm-coordination.md).

## Concepts

A connection is a named relation a caller asserts between exactly two records, such as "the contract was signed by Sarah". The engine writes it as one edge property value both records share, so it is read, matched and walked like any other edge property.

Two records that carry the same edge property have something in common. That is an inference: `org:Acme` on a contract and on a meeting note says both concern Acme, and nothing about how they relate.

A connection is an assertion: someone declared that two records stand in a named relation. An edge property names what a record is about; a connection names how two records relate. The agent instructions the engine ships keep the two apart, because another record's name written on a record as an edge property reads exactly like that record's own identity.

For a named membership of any number of records, see [groups](groups.md).

The tool for both is [`e_relate`](../reference/tools/e_relate.md). There are two ways to make a connection:

| | Declared | With a name of its own |
|---|---|---|
| Who names it | The policy: a [source type](source-types.md) declares the connections its records have | The caller, in `hint` |
| The two records | An **owner** and the record it has: a session and its venue | Two records of any type, neither the owner |
| How many | One for each owner; a new one replaces the one before | As many as are written |
| Who keeps the token | The engine; the caller names the owner and the connection | The caller, from the reply |
| Actions | `add`, `remove`, `list` | `connect`, `disconnect` |

In both, the value is `e_connect:<words>_<token>`, where the last part is 32 random hexadecimal characters. It is one value, on both records, reading the same from either side. The label `e_connect` is reserved: `e_relate` is the one way to write it and the one way to remove it.

## A declared connection

A policy says that a session has a `venue`; see [connections and groups](../governance/source-types.md#connections-and-groups) for how it is declared. An agent finds it in `e_system` `get_profile` and fills it by name:

```text
e_relate {"action": "add", "owner": "sr_session", "name": "venue", "sr_id": "sr_bluedoor", "agent_profile": "host"}
```

```json
{
  "action": "add",
  "property": "e_connect:session_venue_91a659184bfd2c78567ac02ba51d604b",
  "created": true,
  "added": 1
}
```

- **It holds one record.** Adding another venue replaces the one there, in one step; the reply lists the record that left under `replaced`.
- **The type is checked.** A record of another source type, or in another lane, is not added, and the reply says what the connection takes.
- **The owner is marked.** The owner carries a second edge property, `e_owner:<token>`, with the same token. It says which of the two records is the owner. `e_owner` is reserved too.
- **It keeps its token.** The engine makes the token with the first `add` and uses it from then on, also after `remove` has emptied the connection.

`remove` takes the record out, and `list` returns the record in it. The guide with each reply: [connecting records](../agents-how-to/connecting-records.md).

## A connection with a name of its own

| Action | Records | Writes | When a record cannot be written |
|---|---|---|---|
| `connect` | exactly two, `sr_id=[a, b]` | `e_connect:<hint>_<token>` on both | nothing is written, and the call is refused |
| `disconnect` | exactly two, `sr_id=[a, b]` | removes the `e_connect` value they share from both | nothing is removed, and the call is refused |

The caller supplies the meaning in `hint`; spaces and colons in it become `_`. The engine supplies the token, new on every call, so each call writes a new connection, even with the same hint and the same records.

Both records must be in lanes the agent profile can write.

**Removing.** `disconnect` is all-or-nothing, like `connect`: both records must exist, be writable, and carry the connection. If they share more than one connection, name the one to remove in `hint` — its value or the hint it was made from; the reply to an unnamed call lists the shared connections to choose from.

`connect` and `disconnect` refuse a declared connection, and name the action to use.

### Example
Sarah's record and the signed Acme contract exist. The agent asserts the relation.

```text
e_relate {"action": "connect", "sr_id": ["sr_7b22e4d1a90c3f5812ab94c6e0d3f7a1", "sr_91c0aa5e2d64b7f3a8e1c05d9b7342fe"], "hint": "signed_by"}
```

```json
{
  "action": "connect",
  "property": "e_connect:signed_by_3a9f0c27d14e4b6a8e5f9d01c2b7a6e3",
  "members": ["sr_7b22e4d1a90c3f5812ab94c6e0d3f7a1", "sr_91c0aa5e2d64b7f3a8e1c05d9b7342fe"]
}
```

## Implications
**A connection is read like an edge property.** `e_read` lists it under the record's `properties`, and `e_property` and `e_gather` `intersect` match it like any other `label:value`.

**Traverse walks it from either side.** `e_gather` `traverse` from one record returns the other, because they share the value. A connection is held by few records, so traverse follows it before widely shared edge properties. See [the edge property hypergraph](../architecture/edge-property-graph.md).

**Each change is a version, and is audited.** Writing or removing a connection writes a new version of each record it touches and keeps the earlier versions. The [audit log](../durability/the-audit-log.md) records a `property_added` or a `property_removed` event for each, naming the connection.

## Reference

How-to: [connecting records](../agents-how-to/connecting-records.md). How a policy declares one: [source types](../governance/source-types.md#connections-and-groups). Every argument: [`e_relate`](../reference/tools/e_relate.md).
