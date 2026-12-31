# Groups

Agents often need records back together that belong under one name — the players at a session, the songs of a set list, the documents of a deal — without copying them or moving them between lanes. A group writes one named membership on one or more records. A source type can declare the groups its records have, or a caller can give one a name of its own; either way any member finds the rest, by traverse or by matching the group's value; members stay in their own lanes; a record that cannot be written is skipped and reported, not fatal to the rest; and each change is audited.

Challenges addressed: [Multi-Agent Coordination](../use-cases/agent-swarm-coordination.md).

## Concepts

A group is a named membership a caller asserts of one or more records, such as "the attendees of the Acme kickoff". The engine writes it as one edge property value every member shares, so the whole group is found from any one member.

Where a [connection](connections.md) states how two records relate, a group states that records belong together under one name. A group of two is still a group: it says the two belong together, not how one relates to the other. A group of one is a group that others can join. A group has no order: the order of the records in a call means nothing.

The tool for both is [`e_relate`](../reference/tools/e_relate.md). There are two ways to make a group:

| | Declared | With a name of its own |
|---|---|---|
| Who names it | The policy: a [source type](source-types.md) declares the groups its records have | The caller, in `hint` |
| Its owner | A record of that type: the players of one session | None |
| Which records | Those of the declared source type | Any |
| Who keeps the token | The engine; the caller names the owner and the group | The caller, from the reply |
| Actions | `add`, `remove`, `list` | `group`, `ungroup` |

In both, the value is `e_group:<words>_<token>`, where the last part is 32 random hexadecimal characters. The label `e_group` is reserved: `e_relate` is the one way to write it and the one way to remove it. Each member must be in a lane the agent profile can write.

## A declared group

A policy says that a session has `players`, who are records of the type `person`; see [connections and groups](../governance/source-types.md#connections-and-groups) for how it is declared. An agent finds the group in `e_system` `get_profile` and fills it by name:

```text
e_relate {"action": "add", "owner": "sr_session", "name": "players", "sr_id": ["sr_sarah", "sr_john"], "agent_profile": "host"}
```

```json
{
  "action": "add",
  "property": "e_group:session_players_a596a5cd49457aa480822d68d4532b96",
  "created": true,
  "added": 2
}
```

- **Each owner has a group of its own.** Two sessions have two groups of players.
- **The type is checked.** Records of another source type, or in another lane, are left out and listed in the reply; the others are added.
- **The owner is marked.** The owner carries the group's value and a second edge property, `e_owner:<token>`, with the same token. It says which record is the owner. `e_owner` is reserved too.
- **It keeps its token.** The engine makes the token with the first `add` and uses it from then on, also after `remove` has emptied the group.

`list` returns the members page by page, without the owner, and `remove` takes the named ones out. The guide with each reply: [grouping records](../agents-how-to/grouping-records.md).

## A group with a name of its own

| Action | Records | Writes | When a record cannot be written |
|---|---|---|---|
| `group`, with a name as `hint` | one or more | `e_group:<hint>_<token>` on each: a new group | the others are written; the reply lists the rest under `skipped_unwritable` and `not_found` |
| `group`, with a group's value as `hint` (`e_group:<token>` or the bare token) | one or more | that same value on each: the records join the group | the same; records already in the group are counted in `already_members` and not written again |
| `ungroup` | the group's value as `hint` (`e_group:<token>` or the bare token); optionally the records in `sr_id` | removes the value from the named records, or from every holder the agent profile can read | the others are removed from; the reply lists the rest under `skipped_unwritable`, `not_member` and `not_found` |

The caller supplies the meaning in `hint`, and the engine adds the token, so `group` with a plain name makes a new group, even when another group has that name. Which of the two a call did is in the reply: `created` is `true` for a new group and `false` for one the records joined.

To join a group, the agent profile must be able to read at least one of its members. `e_group:<token>` that no readable record carries is refused. A hint without `e_group:` in front is a group's token when a readable record carries exactly that token, and otherwise the name of a new group.

`group` and `ungroup` are best-effort: they do what they can and report the rest. Both refuse a declared group, and name the action to use.

### Example

```text
e_relate {"action": "group", "sr_id": ["sr_1a…", "sr_2b…", "sr_3c…"], "hint": "acme kickoff attendees"}
```

The reply returns the group's value, `e_group:acme_kickoff_attendees_<token>`, and in `stamped` the number of records it was written on.

## Implications
**Any member finds the rest.** `e_gather` `traverse` from one member, or `intersect` on the group's value, returns the whole group. For a declared group both also return the owner, which carries the value.

**A group can span lanes.** Members stay in their own lanes; the group is visible to an agent only where it can read the members.

**Each change is a version, and is audited.** Joining or leaving a group writes a new version of the record and keeps the earlier versions. The [audit log](../durability/the-audit-log.md) records a `property_added` or a `property_removed` event for each.

## Reference

How-to: [grouping records](../agents-how-to/grouping-records.md). How a policy declares one: [source types](../governance/source-types.md#connections-and-groups). Every argument: [`e_relate`](../reference/tools/e_relate.md).
