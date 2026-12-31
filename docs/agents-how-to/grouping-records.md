# Grouping Records

Assert a named membership of one or more records with e_relate: add fills a group the policy declares, group makes or joins one with a name of its own. It is best-effort: it writes what it can and reports what it skipped.

## When to Use
When records belong together as one named thing — the players at one session, the records of one deal. A group of two is a group, not a connection. What a group is: [groups](../data-model/groups.md).

- The source type of the record that has the group declares it: use `add`, `list` and `remove`, by name.
- It does not: use [`group`](#a-group-with-a-name-of-its-own), with a name in your own words.

`e_system` `get_profile` says which: each source type shows the `groups` it declares.

```json
{
  "type": "session",
  "allowed_labels": [{"label": "date"}, {"label": "name"}],
  "groups": [
    {"name": "players", "type": "person", "lane": "people", "description": "Who played."},
    {"name": "songs", "type": "song"}
  ]
}
```

A record of the type `session` has a group `players`, which takes records of the type `person` in the lane `people`, and a group `songs`, which takes records of the type `song` in its own lane. The examples use the policy and the records of [connections and groups](../governance/source-types.md#connections-and-groups), and leave out what else the entry holds.

## A group the policy declares

### Usage
```text
e_relate {"action": "add", "owner": "sr_session", "name": "players", "sr_id": ["sr_sarah", "sr_john"], "agent_profile": "host"}
```

`owner` is the record that has the group, `name` the group's name and `sr_id` the records to put in it. The owner and each record must be in lanes the agent profile can write.

### Response
```json
{
  "action": "add",
  "property": "e_group:session_players_a596a5cd49457aa480822d68d4532b96",
  "created": true,
  "added": 2
}
```

`created` is `true` on the first `add` for this owner. There is no need to keep `property`: `owner` and `name` find the group again. Records that were in the group already are counted in `already_members` and get no new version.

A record that cannot be added is left out and listed; the others are added:

```text
e_relate {"action": "add", "owner": "sr_session", "name": "players", "sr_id": ["sr_john", "sr_sowhat"], "agent_profile": "host"}
```

```json
{
  "action": "add",
  "property": "e_group:session_players_a596a5cd49457aa480822d68d4532b96",
  "created": false,
  "added": 0,
  "already_members": 1,
  "wrong_type": ["sr_sowhat"],
  "hint": "'players' takes records of source type 'person' in lane 'people'."
}
```

| Listed under | The records |
|---|---|
| `wrong_type`, `wrong_lane` | are of another source type, or in another lane, than the group takes |
| `skipped_unwritable` | are in a lane the agent profile can read and not write |
| `not_found` | do not exist, or are in a lane the agent profile can neither read nor write |
| `is_owner` | are the owner itself, which cannot be in its own group |

If none of the records can be added, the call is refused and nothing is written.

### Reading the group

`list` returns the members a page at a time, in the order of their ids, and leaves the owner out. The set list has three songs:

```text
e_relate {"action": "list", "owner": "sr_setlist", "name": "songs", "page_size": 2, "agent_profile": "host"}
```

```json
{
  "action": "list",
  "property": "e_group:setlist_songs_11a2c3828710a66df4564b6bca730eb6",
  "holders": [
    {"sr_id": "sr_autumn", "source_type": "song", "lane": "jam"},
    {"sr_id": "sr_bluemonk", "source_type": "song", "lane": "jam"}
  ],
  "next": "sr_bluemonk"
}
```

`next` is there when more follow. Pass it as `after` for the next page:

```text
e_relate {"action": "list", "owner": "sr_setlist", "name": "songs", "page_size": 2, "after": "sr_bluemonk", "agent_profile": "host"}
```

```json
{
  "action": "list",
  "property": "e_group:setlist_songs_11a2c3828710a66df4564b6bca730eb6",
  "holders": [{"sr_id": "sr_sowhat", "source_type": "song", "lane": "jam"}]
}
```

A page holds 50 records when the call names no `page_size`. Only members in lanes the agent profile can read are listed.

### Removing from the group

```text
e_relate {"action": "remove", "owner": "sr_session", "name": "players", "sr_id": ["sr_john"], "agent_profile": "host"}
```

```json
{"action": "remove", "property": "e_group:session_players_a596a5cd49457aa480822d68d4532b96", "removed": 1}
```

`removed` is the number of records taken out. Records that were not in the group are listed under `not_member`; `skipped_unwritable` and `not_found` are as for `add`. The group stays, also when it is empty, and the next `add` fills it again.

**REST equivalent**

```bash
curl -s -X POST "$EMEMORY_URL/api/v2/relate" \
  -H "Authorization: Bearer $EMEMORY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"action": "add", "owner": "sr_session", "name": "players", "sr_id": ["sr_sarah", "sr_john"], "agent_profile": "host"}'
```

## A group with a name of its own

### Usage
```text
e_relate {"action": "group", "sr_id": ["sr_a…", "sr_b…", "sr_c…"], "hint": "acme renewal deal"}
```

`sr_id` names one or more records and `hint` is the meaning; spaces and colons in it become `_`. The order of the records means nothing. The engine adds 32 random hexadecimal characters, so a plain name makes a new group each time. To add records to a group that exists, see [adding to a group](#adding-to-a-group).

### Response
```json
{
  "action": "group",
  "property": "e_group:acme_renewal_deal_a71f0d93c6e248b5f17a2c04e9d863b5",
  "created": true,
  "stamped": 2,
  "skipped_unwritable": ["sr_c4e1…"]
}
```

`created` is `true` for a new group, and `stamped` is the number of records this call put in it. Keep `property`: it is how the group is named in later calls. Records in lanes the agent profile can read and not write are left out and listed under `skipped_unwritable`; ids that do not exist, or that the agent profile can neither read nor write, under `not_found`. If none of the records can be written, the call is refused.

### Example
```text
e_relate {"action": "group", "sr_id": ["sr_7b22e4d1a90c3f5812ab94c6e0d3f7a1", "sr_91c0aa5e2d64b7f3a8e1c05d9b7342fe", "sr_3f9a1c20e47b5d16a2e8c0b7d4f19a63"], "hint": "acme renewal deal"}
e_gather {"action": "intersect", "match": ["e_group:acme_renewal_deal_a71f0d93c6e248b5f17a2c04e9d863b5"]}
```

The intersect returns every member of the group.

**REST equivalent**

```bash
curl -s -X POST "$EMEMORY_URL/api/v2/relate" \
  -H "Authorization: Bearer $EMEMORY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"action": "group", "sr_id": ["sr_7b22e4d1a90c3f5812ab94c6e0d3f7a1", "sr_91c0aa5e2d64b7f3a8e1c05d9b7342fe", "sr_3f9a1c20e47b5d16a2e8c0b7d4f19a63"], "hint": "acme renewal deal"}'

curl -s -X POST "$EMEMORY_URL/api/v2/gather" \
  -H "Authorization: Bearer $EMEMORY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"action": "intersect", "match": ["e_group:acme_renewal_deal_a71f0d93c6e248b5f17a2c04e9d863b5"]}'
```

### Adding to a group

```text
e_relate {"action": "group", "hint": "e_group:acme_renewal_deal_a71f0d93c6e248b5f17a2c04e9d863b5", "sr_id": ["sr_91c0aa5e2d64b7f3a8e1c05d9b7342fe", "sr_5d20b8e7f1a94c36b0d7e2f98a14c65b"]}
```

```json
{
  "action": "group",
  "property": "e_group:acme_renewal_deal_a71f0d93c6e248b5f17a2c04e9d863b5",
  "created": false,
  "stamped": 1,
  "already_members": 1
}
```

`hint` is the group's value, as `group` returned it. `created` is `false`: the records joined a group that was there. Records that were in it already are counted in `already_members` and get no new version. If no record the agent profile can read carries the value, the call is refused and nothing is written.

The bare token, without `e_group:`, works too. If no readable record carries it, it is taken as the name of a new group, and `created` is `true`; with `e_group:` in front a call never makes a new group.

### Removing from a group

```text
e_relate {"action": "ungroup", "hint": "e_group:acme_renewal_deal_a71f0d93c6e248b5f17a2c04e9d863b5", "sr_id": ["sr_3f9a1c20e47b5d16a2e8c0b7d4f19a63"]}
```

```json
{"action": "ungroup", "property": "e_group:acme_renewal_deal_a71f0d93c6e248b5f17a2c04e9d863b5", "removed": 1}
```

`hint` is the group's value, as `group` returned it, or the bare token. With `sr_id`, the named records leave the group; without it, every member the agent profile can read does. `removed` is the number that left. Best-effort: records in lanes the agent profile can read and not write are listed under `skipped_unwritable`, with their lanes under `unwritable_lanes`; records that were not members under `not_member`; ids that do not exist, or that the agent profile can neither read nor write, under `not_found`. Each record removed gets a new version without the value; earlier versions are kept, and the audit log records the removal.

`group` and `ungroup` refuse a group the policy declares; use `add` and [`remove`](#removing-from-the-group).
