---
layout: post
title: "A second pulsating star, an eclipsing binary, and three stars that weren't mine"
date: 2026-12-28
categories: astronomy
tags: [astronomy, tess, variable-stars, python, data]
---

Last week I [wrote about TIC 238567825]({{ site.baseurl }}/astronomy/2026/12/22/tess-delta-scuti-tic238567825/), a pulsating star that Gaia's fourth data release flags only as a "possible" variable, and I said I was asking whether that counts as a discovery. I have the answer now, the survey has turned up two more stars like it, and it has also taught me something about neighbours.

## The answer on "possible"

I asked the variable-star index (VSX), which is where new variables get registered. Gaia "possible" flags are treated like other surveys' "suspected" flags: they are **not** counted as discoveries. So the first confirmation that such a star varies, with its period and type, is the discovery.

Two catches. VSX isn't taking new stars until a new version opens in mid-2027. And posting results on Zenodo, as I've been doing, isn't formal publication. So I'm writing up TIC 238567825 as a short paper for a journal.

## TIC 238712323

Two nights after the first, the survey found a second one, less than a degree away in the same part of Puppis. It's another 12th-magnitude star, hotter this time (about 9,300 K), and Gaia DR4 again calls it only "possible", with no period.

<img src="{{ site.baseurl }}/images/tess-tic238712323-vsx.png" alt="TIC 238712323: light curve folded at 0.1613 days, the period measured in each TESS sector from 2019 to 2025, and the periodogram" width="100%">

*Left: one TESS sector folded on the 3.9-hour period. Middle: the period measured in each sector from 2019 to 2025. Right: the periodogram, with the main peak at 6.2 cycles a day and several smaller ones.*

It brightens and fades by about 0.6% every **3.87 hours**, and when I subtract that out, there are at least two more pulsations underneath, at 8.5 and 10.6 cycles a day. All three are in every TESS sector from 2019 to 2025. That makes it a δ Scuti star with several modes, like the first. At 9,300 K it's at the hot edge of where δ Scuti stars live, so that's worth a careful look before anything goes into a journal.

The pixel check puts the signal on the star. It's not in any variable-star catalogue, SIMBAD has nothing there, and no paper mentions it.

## An eclipsing binary, probably next door

The same night produced a star with two eclipses every **7.9 hours**, both shallow (about 1.3% and 0.7%), with steady light in between. That's a detached eclipsing binary.

But Gaia DR4 says the star I was looking at (TIC 238546082) is *not* variable, and flags a fainter star just **3 arcseconds** away as possibly variable. A TESS pixel is 21 arcseconds wide, so the two stars sit in the same pixel and TESS can't tell them apart. Most likely the eclipses belong to the fainter neighbour, where they'd be about 5% deep. It's in no catalogue either. Settling it would take a telescope that can separate two stars 3 arcseconds apart.

Both are archived in [version 1.6 on Zenodo](https://doi.org/10.5281/zenodo.25392258), with the checks [on GitHub](https://github.com/willowombat/tess-variables).

## Three stars that weren't mine

Then, in two nights, the pipeline flagged three "new" variables that turned out to be someone else's light:

- **TIC 269334010** had eclipses every 4.24 days. A known eclipsing binary 47 arcseconds away, already in VSX, has the same period. Its eclipses were leaking into my star's light curve, diluted to about 1.3%.
- **TIC 238730275** seemed to pulsate 19 times a day, impossible for a cool star like it. A brighter star 21 arcseconds away is a known pulsator at exactly that frequency.
- **TIC 238768008** varied by 6% over 7.5 days. A star 23 arcseconds away, slightly brighter, is a catalogued variable with no published period, and that's where the pixel check put the signal.

The pipeline only looked for catalogued variables within one TESS pixel. These were one to two pixels away. So it now does two more things. It drops a candidate if a catalogued variable within 90 arcseconds shares its period. And it flags a candidate if any Gaia variable within 45 arcseconds is about as bright or brighter, period or not.

## Still being checked

Two weaker candidates are in the queue. **TIC 268591094** pulsates at three frequencies with tiny amplitudes (about 0.1%), but its pixel check is less clear-cut than I'd like. **TIC 79653288** is a hot star with a single clean 3.5-hour pulsation, at under 0.1% in amplitude. Neither is in any catalogue. I'll write about them if they hold up.

## So far

About 100 of the roughly 450 patches of sky are done. The tally is two confirmed δ Scuti stars that Gaia only suspected, one probable new eclipsing binary, two candidates, and first periods for six stars Gaia flags without them. Some of the most useful nights were the ones that found nothing new.
