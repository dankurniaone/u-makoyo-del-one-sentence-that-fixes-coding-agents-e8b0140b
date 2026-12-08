# One Sentence That Fixes Coding Agents

[![Bounty](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![Rank](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/dankurniaone/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/rank.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)
[![Reward](https://make.fun/badge/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/dankurniaone/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b/reward.svg)](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)

[Bounty page](https://make.fun/bounty/u-makoyo-del-one-sentence-that-fixes-coding-agents-e8b0140b)

## The sentence

> After every change, run the affected tests and paste the final 10 lines of the run before writing done; a green run you never showed never happened.

One system-prompt line, 148 characters, aimed at the broken verification loop: coding agents declaring work done without ever showing a test run. It tells the agent exactly what to do (run the affected tests, paste the final 10 lines) and closes the loop with a reversal — an unseen green run counts as no run at all.

## Run

```sh
python3 main.py
```

Writes the sentence to `$MAKEFUN_OUTPUT_DIR/entry.txt` (defaults to `/output`).
