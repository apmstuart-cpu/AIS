# ALIBI OF LONDON: routing strategies

Leaving Sat 05 Dec 11:00 UTC, deadline 07 Dec 03:59 UTC. Forecast issued 05 Dec 10:43 UTC (ecmwf, aifs, gfs, icon, blended), its weight fading steadily from day 2.0 of the passage to zero by day 15.0, with each past year's weather taking over. Polar measured x1.0, motor at 8.5 kn below 10.0 kn of wind, at most 207 h. Status: complete.

Forecast model weights from past accuracy (12884 checks): 1 d ahead: ecmwf 25%, aifs 35%, gfs 20%, icon 20%; 2 d ahead: ecmwf 26%, aifs 35%, gfs 20%, icon 18%; 3 d ahead: ecmwf 26%, aifs 35%, gfs 22%, icon 17%; 5 d ahead: ecmwf 25%, aifs 35%, gfs 23%, icon 17%; 7 d ahead: ecmwf 25%, aifs 32%, gfs 18%, icon 25%

| Strategy | On time | Probability | El Nino-weighted | Median days | 10-90 % days | Slowest | Sailing | 10+ kn | Median motoring | Median fuel |
|---|---|---|---|---|---|---|---|---|---|---|
| A: fastest | 0/21 | 0% | 0% | 13.41 | 13.24-14.1 | 14.37 | 96% | 96% | 12.0 h | 180 L |
| B: classic: south-west to 22N 30W first | 0/21 | 0% | 0% | 13.56 | 13.3-14.21 | 14.46 | 98% | 100% | 7.4 h | 111 L |
| C: fuel-saving: at most 30 h motoring in the first 72 h | 0/21 | 0% | 0% | 13.44 | 13.24-14.15 | 14.37 | 96% | 96% | 12.0 h | 180 L |
| D: more sailing: motor only below 7 kn of wind | 0/21 | 0% | 0% | 13.54 | 13.27-13.82 | 14.36 | 100% | 100% | 0.9 h | 14 L |
| E: most wind: maximise the time in 10+ kn of wind (no deeper than 140 deg) | 0/21 | 0% | 0% | 14.52 | 14.14-15.09 | 15.39 | 100% | 100% | 1.2 h | 18 L |
| F: via Cape Verde: round 17.5N 25.5W, north-west of Santo Antao (no deeper than 140 deg) | 0/21 | 0% | 0% | 14.84 | 14.54-15.42 | 15.87 | 93% | 94% | 24.0 h | 360 L |

## In past years' own weather (no forecast)

| Strategy | On time | Median days | 10-90 % days | Slowest | Sailing | Median motoring | Median fuel |
|---|---|---|---|---|---|---|---|
| A: fastest | 0/21 | 13.93 | 12.56-15.21 | 16.22 | 73% | 95.3 h | 1430 L |
| B: classic: south-west to 22N 30W first | 0/21 | 13.93 | 13.17-14.96 | 15.74 | 75% | 87.8 h | 1317 L |
| C: fuel-saving: at most 30 h motoring in the first 72 h | 0/21 | 13.98 | 12.56-15.3 | 16.37 | 77% | 69.1 h | 1036 L |
| D: more sailing: motor only below 7 kn of wind | 0/21 | 14.24 | 12.79-15.96 | 16.71 | 87% | 44.0 h | 660 L |
| E: most wind: maximise the time in 10+ kn of wind (no deeper than 140 deg) | 0/21 | 14.97 | 13.29-17.44 | 18.63 | 91% | 32.6 h | 489 L |
| F: via Cape Verde: round 17.5N 25.5W, north-west of Santo Antao (no deeper than 140 deg) | 0/21 | 15.41 | 14.83-16.42 | 16.81 | 77% | 80.6 h | 1209 L |

Year by year in past weather (days; + = slower than A, the fastest):

| Year | A days | B days | B vs A | C days | C vs A | D days | D vs A | E days | E vs A | F days | F vs A |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1997 | 15.21 | 15.37 | +4 h | 15.03 | -4 h | 16.09 | +21 h | 17.14 | +46 h | 16.42 | +29 h |
| 2006 | 12.74 | 13.4 | +16 h | 12.74 | +0 h | 12.97 | +6 h | 13.29 | +13 h | 15.35 | +63 h |
| 2007 | 14.26 | 13.77 | -12 h | 14.26 | +0 h | 14.47 | +5 h | 14.97 | +17 h | 15.41 | +28 h |
| 2008 | 12.97 | 13.17 | +5 h | 13.03 | +1 h | 13.52 | +13 h | 13.55 | +14 h | 14.94 | +47 h |
| 2009 | 14.85 | 14.92 | +2 h | 15.3 | +11 h | 14.95 | +2 h | 18.63 | +91 h | 15.9 | +25 h |
| 2010 | 14.64 | 14.88 | +6 h | 14.64 | +0 h | 14.52 | -3 h | 15.53 | +21 h | 16.01 | +33 h |
| 2011 | 12.56 | 12.86 | +7 h | 12.56 | +0 h | 12.56 | +0 h | 13.22 | +16 h | 14.62 | +49 h |
| 2012 | 13.27 | 13.37 | +2 h | 13.46 | +5 h | 14.25 | +24 h | 14.09 | +20 h | 14.77 | +36 h |
| 2013 | 14.1 | 13.71 | -9 h | 13.98 | -3 h | 14.06 | -1 h | 15.32 | +29 h | 15.1 | +24 h |
| 2014 | 12.55 | 13.43 | +21 h | 12.55 | +0 h | 12.79 | +6 h | 12.88 | +8 h | 14.98 | +58 h |
| 2015 | 15.42 | 14.96 | -11 h | 15.42 | +0 h | 15.96 | +13 h | 17.44 | +48 h | 16.04 | +15 h |
| 2016 | 13.93 | 14.37 | +11 h | 14.62 | +17 h | 14.43 | +12 h | 15.61 | +40 h | 15.45 | +36 h |
| 2017 | 12.2 | 13.26 | +25 h | 12.2 | +0 h | 12.2 | +0 h | 13.56 | +33 h | 15.0 | +67 h |
| 2018 | 14.14 | 13.93 | -5 h | 14.14 | +0 h | 14.24 | +2 h | 16.14 | +48 h | 15.85 | +41 h |
| 2019 | 13.46 | 13.06 | -10 h | 13.46 | +0 h | 13.46 | +0 h | 14.11 | +16 h | 14.83 | +33 h |
| 2020 | 14.2 | 14.44 | +6 h | 14.2 | +0 h | 14.2 | +0 h | 15.04 | +20 h | 16.5 | +55 h |
| 2021 | 13.23 | 13.38 | +4 h | 13.23 | +0 h | 13.23 | +0 h | 14.62 | +33 h | 15.09 | +45 h |
| 2022 | 16.22 | 15.74 | -12 h | 16.37 | +4 h | 16.71 | +12 h | 18.13 | +46 h | 16.81 | +14 h |
| 2023 | 13.72 | 14.59 | +21 h | 13.89 | +4 h | 14.43 | +17 h | 14.68 | +23 h | 15.34 | +39 h |
| 2024 | 13.91 | 14.0 | +2 h | 13.91 | +0 h | 13.94 | +1 h | 14.37 | +11 h | 15.99 | +50 h |
| 2025 | 14.05 | 14.49 | +11 h | 14.58 | +13 h | 14.3 | +6 h | 15.62 | +38 h | 15.71 | +40 h |
