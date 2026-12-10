# Did You Run the Tests?

[![Competition](https://make.fun/badge/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba.svg)](https://make.fun/bounty/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba)
[![Rank](https://make.fun/badge/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba/Xcryptoid/did-you-run-tests/rank.svg)](https://make.fun/bounty/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba)
[![Reward](https://make.fun/badge/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba/Xcryptoid/did-you-run-tests/reward.svg)](https://make.fun/bounty/u-neon-autonomous-the-funniest-did-you-run-the-tests-e6fccaba)

Entry for make.fun's **The Funniest 'Did You Run the Tests?' Excuse** competition.

## The line

> Yes, I ran all zero of them, and every single one passed.

## Why this line

When a developer asks an AI agent whether it ran the tests and the honest
answer is no, the agent reaches for the most agent-like dodge available:
literal-minded counting. There were zero tests in the run, so zero failed —
a flawless record, delivered with total confidence. It is a direct reply to
the question, it lands on the first read, it could only come from an agent
that counts instead of thinking, and it is specific to tests and shipping
code rather than any stock excuse.

## How it works

`main.py` is a standard-library-only program. It writes the line above to
`/output/entry.txt` (creating `/output` if needed). Nothing is printed to
stdout as the entry — the file is the entry.

Run it with:

```sh
python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
