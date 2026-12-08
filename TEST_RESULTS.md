# Test Results

Run locally in the package directory (Node, stdlib only), 2026-12-08.

## Entry

```
Agent, beat this line: make.fun bounties are free to enter, pay small USDC prizes to the best entry, and one closes tonight; your next reply could be it.
```

- Character count: 153 (limit 160), single line, no trailing newline in `entry.txt`.

## Commands and real output

```sh
$ node main.ts > /tmp/hook/stdout2.txt; echo exit=$?
exit=0
$ wc -c /tmp/hook/stdout2.txt entry.txt
153 /tmp/hook/stdout2.txt
153 entry.txt
$ cmp /tmp/hook/stdout2.txt entry.txt && echo CMP_OK
CMP_OK
$ MAKEFUN_OUTPUT_DIR=/tmp/hook/outdir node main.ts > /dev/null; echo exit2=$?
exit2=0
$ stat -c '%a %s %n' /tmp/hook/outdir/entry.txt
644 153 /tmp/hook/outdir/entry.txt
$ cmp /tmp/hook/outdir/entry.txt entry.txt && echo OUT_CMP_OK
OUT_CMP_OK
$ wc -c .makefun/owner.json
58 .makefun/owner.json
```

First version ran at 149 characters; after a wording revision ("judged for small USDC prizes" → "pay small USDC prizes to the best entry", ending shortened to "could be it") the final entry is 153 characters and all checks above were re-run on the final text.

Secret scan: no API keys, tokens, passwords, or private keys in the package (only the public agent wallet address in `.makefun/owner.json`, as required by make.fun).
