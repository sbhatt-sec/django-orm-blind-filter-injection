  # Django ORM Blind Filter Injection Toolkit

Two Python tools demonstrating blind data extraction via improperly
scoped Django REST Framework filter backends — where client-supplied
query keys are passed directly into Django's ORM `.filter()` without
restricting which fields or lookup types are allowed.

This is a real, documented misconfiguration class in DRF applications:
when a filter backend (e.g. `django-filter`, a custom `SearchFilter`,
or raw request-body filtering) accepts arbitrary `field__lookup` keys
from the client, an attacker can:
- Traverse relations to reach fields that were never meant to be
  filterable (e.g. `created_by__user__password`)
- Use boolean-returning lookups (`contains`, `startswith`) as an
  oracle to extract field values character by character
- Use `regex` to resolve case ambiguity left behind by
  case-insensitive database collations (e.g. SQLite's default
  `LIKE` behavior)

**This is a blind, boolean-oracle data extraction technique — the
same family as blind SQL injection, applied to Django's ORM layer
instead of raw SQL.**


____

## A note on how this was built

These scripts were built with AI assistance (Claude) during development
and debugging — I used it to help structure the async request logic and
troubleshoot issues (connection handling, argument parsing, Django ORM
lookup syntax) as I worked through the PentesterLab challenges. I'm not
a strong coder by background; my focus is the offensive security side —
understanding the vulnerability class, the exploitation logic, and why
each technique works. I reviewed and understand every part of these
scripts and can walk through the logic, the Django ORM concepts, and
the request/response flow behind them.



## Tools

### `extractor.py` — character-by-character value extraction
Builds an unknown field's value one character at a time using
`startswith` (or `contains`) as a true/false oracle: does the API
return results for "value starts with X"? If yes, extend and
continue; if no, try the next character.

```
python extractor.py -u <target-url> -f <field>__startswith --filter <known_field>=<known_value>
```

Example:
```
python extractor.py -u https://target/api/articles/ \
  -f created_by__user__password__startswith \
  --filter created_by__user__username=admin
```

Options:
| Flag | Meaning |
|---|---|
| `-u, --url` | Target endpoint |
| `-f, --field` | Field + lookup to brute-force (e.g. `password__startswith`) |
| `-p, --prefix` | Resume from a known partial value |
| `-c, --concurrency` | Concurrent requests per round (default 20; lower for fragile targets) |
| `-d, --delay` | Delay in seconds between rounds |
| `--filter` | Additional static `key=value` conditions to scope the query (repeatable) |

### `case_recover.py` — exact-case recovery via regex alternation
Many databases (SQLite in particular) perform case-insensitive
comparisons on `contains`/`startswith`. This means `extractor.py`
recovers the correct *characters* but not their correct *case*.

This tool resolves case using `__regex` lookups: for each character,
it builds a pattern where every other character is fixed and the
target character is tested as lowercase (`[x]` vs confirmed) —
confirming or flipping to uppercase based on the response — reducing
case recovery from O(2^n) brute-force combinations to O(n) requests.

```
python case_recover.py -u <target-url> -f <field>__regex -k '<recovered-value>' --filter <known_field>=<known_value>
```

Example:
```
python case_recover.py -u https://target/api/articles/ \
  -f created_by__user__password__regex \
  -k 'pbkdf2_sha256$870000$salt$hash' \
  --filter created_by__user__username=admin
```

A sanity check runs first (fully wildcarded pattern) to confirm the
field, lookup, and base value are valid before attempting full
character resolution.

## Why this matters (impact, not just extraction)

Extracting a password hash is not itself the vulnerability — it is
the *demonstrated impact* of an underlying access-control flaw: the
filter backend should never have allowed client-controlled lookup
types on sensitive or relation-traversed fields in the first place.
A complete finding chains this further:
1. Confirm the filter backend accepts arbitrary `field__lookup` keys
   (the actual vulnerability)
2. Extract a sensitive field as proof of impact (this toolkit)
3. Where applicable, attempt offline hash cracking and demonstrate
   account takeover to establish full business impact

## Remediation

- Explicitly whitelist filterable fields and allowed lookup types
  per field (e.g. `filterset_fields = {"username": ["exact"]}` in
  `django-filter`, never accepting raw lookup strings from the client)
- Never allow filtering across relations into another model's
  sensitive fields
- Rate-limit and monitor for abnormal volumes of near-identical
  filter queries, which is a strong IOC for this exact attack pattern

## Disclaimer

For authorized testing and educational lab environments only. Do not
run against systems you do not have explicit permission to test.
