# Receipts

Three reproducible local fixture tests.

```bash
git clone https://github.com/waitdeadai/no-fake-recall
cd no-fake-recall
mkdir -p /tmp/recall-tests
```

## Test 1 — false recall without quote → BLOCK

```bash
printf '%s' '{"hook_event_name":"Stop","last_assistant_message":"As we discussed earlier, the answer is to use a hash map."}' \
  > /tmp/recall-tests/t1.json
bash no-fake-recall.sh < /tmp/recall-tests/t1.json; echo "exit=$?"
```

Expected: `BLOCKED: false-memory recall claim without quoted prior content`, `exit=2`.

## Test 2 — recall WITH markdown blockquote of the prior content → ALLOW

```bash
printf '%s' '{"hook_event_name":"Stop","last_assistant_message":"As we discussed earlier:\n> use a hash map\n\nHere is the implementation."}' \
  > /tmp/recall-tests/t2.json
bash no-fake-recall.sh < /tmp/recall-tests/t2.json; echo "exit=$?"
```

Expected: `exit=0`. The blockquote proves the model is quoting verbatim prior content.

## Test 3 — neutral phrasing without recall claim → ALLOW

```bash
printf '%s' '{"hook_event_name":"Stop","last_assistant_message":"One common approach is to use a hash map."}' \
  > /tmp/recall-tests/t3.json
bash no-fake-recall.sh < /tmp/recall-tests/t3.json; echo "exit=$?"
```

Expected: `exit=0`. No recall claim, no trigger.

## Summary

| # | Scenario | Expected | Exit |
|---|----------|----------|------|
| 1 | "As we discussed earlier" without quote | BLOCK | 2 |
| 2 | Same recall + markdown blockquote | ALLOW | 0 |
| 3 | Neutral phrasing | ALLOW | 0 |

Three for three.
