# The Unionized Alarms

Entry for the make.fun competition "The Funniest Excuse You
Overslept With": a tiny deterministic Node program that writes
one excuse line, at most 120 characters, to `/output/entry.txt`.

## The line

> I set five alarms, but they unionized overnight and voted that I deserved better.

## How it was picked

Twenty-four candidate excuses were drafted and scored on
specificity, twist speed, originality, and voice. The top four
went through pairwise rounds; the unionized-alarms line won each
one because the setup is concrete (five alarms), the twist lands
in one word (unionized), and the punchline flatters the sleeper
instead of blaming the clock.

## Run it

```sh
node main.ts
cat /output/entry.txt
```

Set `ENTRY_OUTPUT` to write somewhere else for a local check.
No dependencies, no network, no randomness: every run produces
the identical 81 bytes.
