<h1 align="center">SEO and GEO skill</h1>

<p align="center"><b>Finds what people really search for, what hides your site from Google and AI answers, and what to fix first.</b></p>

<p align="center"><img src="assets/demo.gif" width="830" alt="Animation: someone asks &quot;Why is my site not on Google?&quot;, the skills run, and a before and after appears"></p>

```
npx skills add mohanadbarakattt/seo-geo-skill
```

Then ask your AI:

> Why is my site not on Google?

Free, [MIT](LICENSE), no account.

## Before and after

Real run on [mbai-group.com](https://mbai-group.com), December 25, 2026: the live site, then the new build with the fixes it asked for.

| Before | After |
|---|---|
| 0 words on the page without JavaScript<br>13 pages with the same title<br>Missing pages answered 200, not 404 | 700 words on the home page<br>16 pages, each with its own title<br>A real 404, and Arabic has its own address |

Real searches it found the same day, asked from Egypt:

| Phrase | Wants | Signal | Volume |
|---|---|---|---|
| شركة تصميم مواقع في مصر | buy | 79 | unknown |
| web design company egypt | buy | 65 | unknown |
| ai automation agency pricing | buy | 44 | unknown |
| web developer salary in egypt | job | 37 | unknown |

The signal says how readily suggestion boxes offer a phrase. It is not a search volume, and the tool never pretends it is. Give it a free Keyword Planner or Search Console export and the last column fills with real numbers.

### Use the tools without an AI

```
python skills/seo-geo/scripts/site.py https://example.com
python skills/seo-geo/scripts/keywords.py "dog trainer" --country gb
```

`site.py --strict` fails your build when a page breaks. Run the tests with `python -m unittest discover tests`.

## What is inside

Two small Python tools collect the proof. The skill turns it into at most five fixes and a page plan. No account, no key, nothing to install but Python.

| Skill | Job |
|---|---|
| `seo-geo` | Real searches, demand, a crawler's view of your site, a page plan and AI answers |

**Needs:** Python 3.9 or newer for the two tools. Without it, the skill has steps to do by hand.

## Install

**Any coding agent** (Claude Code, Codex, Cursor and others): `npx skills add mohanadbarakattt/seo-geo-skill`

**Claude Code plugin:**

```
/plugin marketplace add mohanadbarakattt/seo-geo-skill
/plugin install seo@seo-geo-skill
```

**ChatGPT, Gemini or any other AI:** give it [all-in-one.md](all-in-one.md), the whole kit in one file.

**By hand:** copy the folders in `skills/` into your agent's skills folder. For Claude Code that is `~/.claude/skills/`.

## What it will not do

- It cannot promise a position on Google or a place in an AI answer. Nobody can.
- It cannot see rankings, links from other sites, or a firewall that blocks bots.
- The free suggestion boxes can slow down or refuse. It then says what is missing.

## More free kits

[Website skills](https://github.com/mohanadbarakattt/website-skills) · [Marketing team skills](https://github.com/mohanadbarakattt/marketing-team-skills) · [Sales team skills](https://github.com/mohanadbarakattt/sales-team-skills) · [Reverse engineering skills](https://github.com/mohanadbarakattt/reverse-engineering-skills) · [Video studio skills](https://github.com/mohanadbarakattt/video-studio-skills) · [Explainer video skills](https://github.com/mohanadbarakattt/explainer-video-skills) · [Desktop app skills](https://github.com/mohanadbarakattt/desktop-app-skills) · [Product launch skills](https://github.com/mohanadbarakattt/product-launch-skills) · [CV skill](https://github.com/mohanadbarakattt/cv-skill) · [Builder skills](https://github.com/mohanadbarakattt/builder-skills)

All of them, with pictures and an AI connector: [mbai-group.com/open-source](https://mbai-group.com/open-source)

Did it help, or go wrong? [Open an issue](https://github.com/mohanadbarakattt/seo-geo-skill/issues) and say what you asked and what came back.


Like this? Tip $5 in crypto: https://nowpayments.io/payment/?iid=5335075414
