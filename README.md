# ad-format-library

A list of about 150 ad formats, and a method to find the ones a brand has never tried and source one watched reference for each.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/ad-format-library ~/.claude/skills/ad-format-library
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

Nothing to install. The skill is a method plus a catalogue of 150 ad formats in `references/formats.md`.

- A list of the brand's live and recent ads (Ads Manager export, or the brand's page in the Meta Ad Library, which is free to browse).
- A browser to find and watch one live reference ad per format you pick.

## First run

In Claude Code, say:

"Our ads all look the same. Here are our last 60 days of ads: [list or export]. Use the ad format library to find formats we have never tried."

You should get a count of the formats the account runs now, 5 to 8 new formats picked across at least three sections of the catalogue with a reason for each, and one watched reference per pick, or the word `unverified` where no live example was found yet.

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.

- `references/`: longer reference material the skill reads when needed.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
