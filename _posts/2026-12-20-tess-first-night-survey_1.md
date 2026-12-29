---
layout: post
title: "First overnight survey of TESS data: 18 hits, two catalogues I didn't know about, and five stars with no published period"
date: 2026-12-20
categories: astronomy
tags: [astronomy, tess, variable-stars, python, data]
---

> **Update, 20 Dec, evening:** an earlier version of this post called these five stars candidate new variables. They aren't. **Gaia Data Release 4**, published on 2 December, already flags all five (and last week's two-period star) as variable. What Gaia doesn't give is a period or a type for any of them, so what I've found is their first periods and classifications, not their variability. The post below is corrected to say so.

[Yesterday's post]({{ site.baseurl }}/astronomy/2026/12/19/tess-variable-stars-candidate/) ended with the pipeline set up to run on its own every night. Last night was its first full run. It covered 14 patches of sky where the southern constellations Puppis, Vela and Carina meet, looking only at stars more than about 500 parsecs away, outside the range of the big TESS rotation survey that caught me out last week.

By morning, 18 stars had passed the pixel check (the signal really comes from that star, not a neighbour). Five are left that no one has published a period for.

## How 18 became 5

**Four were already published.** All four were in a catalogue of TESS pulsating stars by Kliapets and colleagues (2025) that my pipeline wasn't checking. One of them was a pair of stars 8 arcseconds apart showing the identical 1.098-day signal. The pixels couldn't tell which star it came from, but the catalogue could: it's a γ Doradus pulsator. That's TARS all over again, and the fix is the same: the pipeline now checks Kliapets and three other TESS-era catalogues before it shows me anything.

**One wasn't real.** A "variable" with a half-magnitude dip turned out to be sitting 57 arcseconds from a star over 1,000 times brighter. Light from the bright star spills across several TESS pixels, and its own wobbles showed up in its neighbour. The pixel check should have caught it but had a loophole. The pipeline now rejects stars next to a much brighter neighbour, and the loophole is closed.

**Several were too weak** (1–2 thousandths of a magnitude) to propose with a straight face, and the rest fell out in the closer checks.

## The five stars

| Star | Likely type | Period | Brightness change |
|---|---|---|---|
| TIC 269069179 (CD-49 3160) | δ Scuti pulsator | 4.07 hours | 0.5% |
| TYC 8143-2309-1 | δ Scuti pulsator | 1.43 hours | 0.6% |
| TYC 8143-2167-1 | δ Scuti pulsator | 2.02 hours | 0.4% |
| TYC 8143-2597-1 | uncertain: magnetic spotted star or binary | 1.04 days | 0.8% |
| TYC 8143-2928-1 | likely α² CVn (magnetic, chemically peculiar) | 0.83 days | 0.4% |

Three of them are **δ Scuti stars**: stars a bit hotter and bigger than the Sun that pulsate, swelling and shrinking every hour or few. Here's the strongest one, TIC 269069179, with one TESS sector folded on its 4.07-hour period:

<img src="{{ site.baseurl }}/images/tess-tic269069179-fold.png" alt="TIC 269069179: TESS sector 8 light curve folded at 0.1695 days, showing a clean, smooth pulsation about 0.006 mag deep" width="70%">

*Brightness against phase, shown twice over. Red dots are averages, grey dots the individual measurements. The period has held steady to better than 0.01% from 2019 to 2025.*

TYC 8143-2928-1 turned out to have a label already: SIMBAD lists it as a **chemically peculiar star**, one whose surface shows odd abundances of some elements. Those stars often have strong magnetic fields that gather the elements into patches, and as the star turns the patches rotate in and out of view. That makes it very likely an **α² Canum Venaticorum** variable spinning once every 0.83 days. TYC 8143-2597-1 is harder. It's hot (about 10,000 K) with a lopsided light curve repeating every 1.04 days, which could be the same kind of star or a pair of stars orbiting every 2.08 days.

## What I've checked, and what I missed

None of the five is in VSX, ASAS-SN, TARS, the TESS eclipsing-binary and pulsator catalogues, or Gaia DR3's variability tables, and a full VizieR search at their positions found no variability catalogue listing them. SciX/ADS finds no papers mentioning them, and SIMBAD, back on Sunday evening after a weekend outage, lists none of them as variable.

What I missed at first was **Gaia DR4**, released on 2 December, which is too new to be in VizieR or SIMBAD yet. Checking it directly in the Gaia archive, all five are flagged as variable. Gaia's automatic classifier gave each one a set of probabilities (for TYC 8143-2309-1, 97% δ Scuti), but it wasn't confident enough to assign a type to any of them, and it gives no period. The one exception is TYC 8143-2167-1, which Gaia lists with a 31.8-day rotation period. That has nothing to do with the 2-hour pulsation TESS shows.

So Gaia got there first on the fact that these stars vary. What's new here is the **periods and types**, measured from six years of TESS data. That's still useful: it's exactly what the variable-star catalogue (VSX) records, and Gaia didn't provide it. Same lesson as TARS, third time this week: **check the newest catalogues directly**. The pipeline will now check Gaia DR4 too.

One piece of good news. Last week's two-period star, TIC 269402330, was one source in Gaia DR3. In DR4, Gaia resolves it into **two stars half an arcsecond apart**. That's what I'd guessed: two spotted stars too close together to separate, each spinning at its own rate.

Details for every star, including the ones I dropped, are on [GitHub](https://github.com/willowombat/tess-variables/tree/main/results/candidates_2026-12-20) and archived on [Zenodo](https://doi.org/10.5281/zenodo.25392258).

## Next

When VSX reopens next year, I'll submit periods and types for all six. Meanwhile the survey runs again tonight, now checking Gaia DR4 as well.
