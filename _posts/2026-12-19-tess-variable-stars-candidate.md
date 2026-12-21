---
layout: post
title: "Hunting for new variable stars in NASA TESS data: one false start, three confirmations, one candidate"
date: 2026-12-19
categories: astronomy
tags: [astronomy, tess, variable-stars, python, data]
---

> **Update, 20 Dec:** Gaia Data Release 4 (published 2 December) already flags TIC 269402330 as variable, though with no period or type, so the candidate below isn't a new variable. The two periods are still unpublished, and Gaia DR4 resolves the star into two sources half an arcsecond apart, which supports the two-star explanation. More in [the follow-up post]({{ site.baseurl }}/astronomy/2026/12/20/tess-first-night-survey/).

This week I started using free NASA data to look for stars that change brightness but that nobody has catalogued yet. So far it's gone one false start, three independent confirmations of someone else's work, and one candidate that might actually be new. The false start taught me the most, so it's all here.




## The setup

NASA's TESS satellite photographs most of the sky every few weeks, and processed light curves (brightness over time) for millions of stars are public on MAST. I wrote a Python pipeline that runs on my Fedora machine:

- downloads light curves for every star in a patch of sky
- searches each one for repeating signals (Lomb-Scargle and box-least-squares periodograms)
- throws out instrument junk. TESS has its own rhythms, like a 13.7-day orbit, and the same artefact periods turn up in unrelated stars across the sky, so the pipeline now keeps a running list of every period it has seen and flags ones that keep repeating
- cross-checks the known-variable catalogues (VSX, ASAS-SN, Gaia DR3 and others)
- checks the raw pixels to make sure the signal comes from the target star and not a neighbour bleeding in
- measures period, amplitude, epoch and likely type, in the format the AAVSO's variable star index (VSX) wants

It now runs unattended every night from 10 pm, working outward one sky field at a time, and leaves me a report in the morning. All the code and results are on [GitHub](https://github.com/willowombat/tess-variables) and archived on [Zenodo](https://doi.org/10.5281/zenodo.25392258).

## The false start

The first field turned up TYC 8143-3220-1, a sun-like star brightening and dimming by about 1% every 1.54 days: starspots rotating in and out of view. It wasn't in VSX, Gaia's variability tables, ASAS-SN, or anything else VizieR or SIMBAD could find. I archived it on Zenodo with a DOI and called it a discovery.

It wasn't. The next day, while checking another star, I found the **TESS All-Sky Rotation Survey** (TARS; Boyle, Bouma & Mann 2026), a professional catalogue of rotation periods for about a million stars within 500 parsecs, posted earlier this year. It's not indexed in VizieR or SIMBAD yet, which is why every check I'd run missed it. My star is in it, at 1.5376 days. So are two more of mine:

| Star | My period | TARS period |
|---|---|---|
| TYC 8143-3220-1 | 1.5388 d | 1.5376 d |
| TYC 8143-457-1 | 1.3738 d | 1.3558 d |
| TIC 269477297 | 0.3715 d | 0.3716 d |

I published a corrected version of the Zenodo record saying exactly that. The upside: a home-built pipeline independently landed on the same periods as a professional survey for three stars, which is a good sign the measurements are right. The lesson for anyone doing this: **check TARS directly.** The pipeline now downloads its catalogue and drops anything already in it, and the nightly survey now targets stars farther than 500 pc, outside the TARS volume.

(TIC 269477297 turned out to be interesting anyway. It's a member of Alessi 34, an open cluster only about 20 million years old, which is why it spins once every 9 hours.)

## The candidate: TIC 269402330

One star from the second field wouldn't behave. Its period seemed to jump from about 0.53 days in 2019–2021 to 0.62 days in 2023–2025. A star's rotation period shouldn't change by 17%, so at first I flagged it as probable junk.

Fitting both periods in every sector showed what's going on. **Both signals are there the whole time**, from 2019 to 2025; they just take turns being the stronger one:

<img src="{{ site.baseurl }}/images/tess-tic269402330-two-periods.png" alt="TIC 269402330: light curve folded at each period with the other removed, and both periods measured in every TESS sector" width="100%">

*Left and middle: the same 2023 TESS data folded at each period, with the other signal subtracted. Both give clean waves. Right: both periods measured in every sector from 2019 to 2025, with dot size showing amplitude.*

A few other clues:

- **Both signals come from the star's position**, within about half a TESS pixel, and the only other star within 20 arcseconds is about 190 times fainter (nearly 6 magnitudes).
- **Gaia's data suggests it isn't a single star.** Its RUWE, a measure of how badly a single-star model fits its motion, is 7. Anything above about 1.4 usually means an unresolved companion.
- **Both periods wander slightly** from year to year, which starspots do and orbits and pulsations don't.

My best explanation is **two young, spotted, fast-rotating stars too close together to separate**, one spinning every 0.528 days and the other every 0.621 days, with each one's spots waxing and waning on its own schedule.

As far as I can tell it isn't catalogued anywhere. It's not in VSX, Gaia's variability or binary tables, ASAS-SN, the TESS eclipsing and ellipsoidal binary catalogues, a full VizieR search, or TARS, which has no period for it. TARS fits a single period per star, so a star with two probably failed their quality cuts. SciX/ADS, NASA's astronomy literature search, finds no papers on it either. The one check left is SIMBAD, which has been down all day.

So it's a **candidate**, not a discovery. I've learned that lesson this week. If SIMBAD comes back clean, it goes to VSX when VSX 2.0 opens next year (they've paused new submissions until then).

## Next

The overnight survey keeps grinding through fields beyond 500 pc. I'll post again if anything survives all the checks, or if this one makes it into VSX.
