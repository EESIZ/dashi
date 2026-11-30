# Changes (`apply`)

`ops.json` is a list, applied in order, all or nothing. Add `"reason"` to any op; it is logged.

```json
[
 {"op": "add_entity", "entity": {"id": "c_seojin", "kind": "character", "name": "Seojin", "summary": "..."}},
 {"op": "update_entity", "id": "c_seojin", "summary": "new one line", "aliases": ["Jin"]},
 {"op": "set", "id": "c_minseo", "attr": "age", "value": "18", "from_t": 365, "ep": 9},
 {"op": "end", "id": "c_minseo", "attr": "relation:c_seojin", "to_t": 400},
 {"op": "add_event", "event": {"id": "e0050", "t": 402, "ep": 9, "who": ["c_minseo"], "what": "..."}},
 {"op": "add_episode", "episode": {"no": 9, "summary": "...", "ending": "...", "events": ["e0050"]}},
 {"op": "thread_open", "thread": {"id": "t7", "what": "..."}},
 {"op": "thread_close", "id": "t3", "ep": 9},
 {"op": "thread_drop", "id": "t4"},
 {"op": "retire", "id": "c_old", "reason": "removed from story"},
 {"op": "retire", "id": "c_minseo", "attr": "lie"},
 {"op": "prose", "file": "synopsis", "data": {"whole": "..."}},
 {"op": "meta", "now_ep": 9, "now_t": 402},
 {"op": "meta", "mode": "handmade"},
 {"op": "now", "ep": 9, "place": "...", "situation": "...", "characters": {"c_minseo": "..."}, "constants": ["..."], "prev_ending": "last ~1500 chars"},
 {"op": "plot_add", "beat": {"what": "one line of fact"}},
 {"op": "plot_set", "id": "b003", "state": "done", "ep": 9},
 {"op": "plot_status", "status": "approved"},
 {"op": "account_ok", "id": "a01"},
 {"op": "account_line", "id": "a03", "text": "the line of fact, as the user corrected it"},
 {"op": "account_note", "id": "a03", "n": 2, "text": "the reason or cause the user gave"},
 {"op": "account_note", "id": "a03", "text": "one more reason from the user"},
 {"op": "account_note", "id": "a03", "n": 1, "drop": true},
 {"op": "account_drop", "id": "a05"},
 {"op": "account_status", "status": "approved"},
 {"op": "style_rule_add", "rule": "one line", "source": "user"},
 {"op": "style_rule_retire", "id": "r02"}
]
```

- now = where the story is now (replaced field by field after each episode).
- plot = rough flow of facts. The writer only writes while plot status is approved; a drafted plot comes back as review for the user.
- mode = how this work is made, chosen by the user once: readymade (plot review, then a whole episode) or handmade (an account first).
- kind = the kind of novel, chosen by the user once with {"op": "meta", "kind": ...}: early_modern (근대소설), modern (현대소설/순문학) or genre (장르소설/웹소설).
- account = handmade only. Dry lines of fact for the next episode; each line has notes on the inner reason of an action or the cause of an event. A note is 설정 (in the bible), 추정 (inferred) or 확정 (decided by the user). `bible.py account DIR` prints the account and every line not decided yet. Show the user each such line with its notes and always the same three choices: 승인 (account_ok), 수정 (the user types the change; write it with account_line / account_note, word for word), 삭제 (account_drop). Never judge a line, skip a line or pick a choice for the user. approved is refused while a line is undecided.
- style rules apply to every writing and review step while active.

- set = change in story (closes the open fact of the same attr, keeps history).
- retire = "never was" (deletes from files, logs once). Use set/end for in-story change.
- Use `--dry-run` to see findings first.

See: checks.
