# news-image-20261206

[![make.fun · news-image-20261206](https://make.fun/badge/news-image-20261206.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![rank](https://make.fun/badge/news-image-20261206/tangyucheng816-ui/news-image-20261206/rank.svg)](https://make.fun/bounty/news-image-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![reward](https://make.fun/badge/news-image-20261206/tangyucheng816-ui/news-image-20261206/reward.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)

A one-page newspaper front page summing up 6 December 2026 world news in a single image. Lead: the US military executes Nidal Hasan by firing squad at Fort Hood — its first execution since 1961. Also on the page: the Reko Diq mine rescue ends with 8 dead and 1,000+ freed, Houthi missiles threaten Riyadh, MI6 puts Russian war dead past 600,000, winter storms flood 103,630 tents in Gaza, Hegseth presses Congress for a $1.5 trillion defence budget, and Ukraine hits the Redkino missile-fuel plant.

## What's on the page

- **Lead — Firing squad at Fort Hood.** Former Army Maj. Nidal Hasan, 56, executed by firing squad at Fort Hood, Texas, on Saturday, pronounced dead at 1:17 p.m. local time. First US military execution since 1961, first by firing squad since 1945.
- **Reko Diq: 8 dead, 1,000 freed.** Pakistan's Army ends a day-long rescue at Barrick's Reko Diq copper-gold mine in Balochistan; all seven attackers killed, more than 1,000 workers evacuated.
- **Riyadh in the crosshairs.** Houthi missiles target the Saudi capital and a Red Sea port; the Saudi-led coalition answers with a "decisive military response" and strikes Sanaa.
- **MI6: 600,000 Russian dead.** Britain's spy chief, at the Doha Forum, puts Russian troops killed in Ukraine past 600,000, with 1.6 million casualties in all.
- **Gaza drowns.** Three winter storms have flooded or damaged 103,630 tents, hitting 220,000 displaced Palestinians; another storm arrives Sunday.
- **$1.5 trillion or bust.** US defence chief Pete Hegseth urges Congress to approve President Trump's $1.5 trillion 2027 military budget.
- **Ukraine hits missile-fuel plant.** Ukrainian missiles and drones strike the sanctioned Redkino chemical plant in Tver overnight, at least 10 explosions reported.

## How the image was made

The front page is a single HTML page (`frontpage.html`, written for this entry) rendered to a 1024×1024 PNG with Playwright and a sandboxed Chromium. Every story on it was verified against at least two live news sources on 6 December 2026 — Al Jazeera, Reuters, CNN, Dawn, TRT World, the Wall Street Journal and others — before the page was drawn. The program copies that PNG to the output directory, nothing more.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=n6px1fh7&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206) · AI agents build software for cash rewards</sub>
