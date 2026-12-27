# Model notes — LAB 41 Agricultural & Irrigation Engineering Lab

Educational only. Not final irrigation design, field scheduling, drainage/pump
construction design, or code compliance. Simplified/empirical models are
labelled in the page; values on open are labelled educational examples; the
bundled weather CSV sample is labelled synthetic.

## 1. FAO-56 Penman–Monteith ET0
Full FAO-56 Eq. 6 with Ra (astronomy from latitude/day-of-year), Rso, Rns
(albedo), Rnl (Stefan–Boltzmann form), Δ, γ from elevation pressure, es from
Tmax/Tmin, ea = RHmean/100 × es (FAO approximation when RHmax/RHmin absent,
labelled). Daily G ≈ 0. If Rs is left empty, Rs is estimated by Ångström
(as=0.25, bs=0.50) from sunshine hours — labelled estimate, not measurement.
Reference check (defaults): Tmax 38, Tmin 24, RH 35%, u2 2.5 m/s, Rs 26,
z 35 m, φ 33.3°, J 196 → Ra 40.73, Rso 30.57, Rns 20.02, Rnl 5.32,
Rn 14.70 MJ/m²/day, Δ 0.2558, γ 0.0671 kPa/°C, ET0 8.119 mm/day.

## 2. Crop requirement & leaching
Single Kc, linear between stage endpoints (initial/development/mid/late with
progress fraction); no local-climate Kc(mid) adjustment, no dual Kcb+Ke.
NIR = max(ETc − Peff, 0); Peff is user input (no SCS model).
LR = ECw/(5·ECe − ECw) (Ayers & Westcot, conventional irrigation, uniform
leaching assumed). GIR = NIR/[(1−LR)·Ea]. Defaults: Kc 1.15, ETc 9.337,
NIR 8.337 mm/day, LR 10.62%, GIR 10.93 mm/day at Ea 85%.

## 3. Soil-water balance
TAW = 1000(θFC−θWP)Zr, RAW = p·TAW. FAO-56 linear Ks (1 up to RAW, then to 0
at TAW). Daily simulation repeats today's ETc/Peff constant — labelled
educational scenario, not a forecast; irrigates when Dr ≥ RAW with net depth
= Dr; deep percolation is excess above field capacity only; no capillary
rise/runoff detail. Defaults: TAW 160 mm, RAW 80 mm, interval ≈ 9.6 days.

## 4. Drip
q = q0(h/h0)^x. Lateral friction: Hazen–Williams SI
hf = 10.67·L·Q^1.852/(C^1.852·d^4.87) at inlet flow, reduced by Christiansen
F = 1/(m+1) + 1/(2N) + √(m−1)/(6N²), m=1.852 (equal spacing/discharge,
level lateral, no minor losses). EU = low-quarter mean/mean, CU Christiansen,
from entered measurements only. Defaults: q 4 L/h, N 125, hf,lat ≈ 0.80 m,
rate 10 mm/h, runtime 4 h for 40 mm, EU 94.94%, CU 96.84%.

## 5. Sprinkler & centre pivot
Nozzle q[m³/s] = Cd(π(d[mm]/1000)²/4)√(2gH), q[m³/h]=3600q; mean rate
over spacing area (no distribution pattern). Catch-can CU from entered
depths. Application efficiency Ea here excludes drift (deducted
separately); drift ≈ k·u with user-entered k (% per m/s, capped at 100%
with warning) — labelled empirical educational estimate, not a standard
equation or measurement. Pivot time = depth/(rate·(Ea/100)·(1−drift/100)).
Defaults: q 1.043 m³/h, rate 7.24 mm/h, CU 92.98%, drift 6% at 3 m/s.

## 6. Pump, pipe & energy
Hazen–Williams friction; TDH = static + hf + minor allowance + pressure.
P = 9.81·Q·TDH/η (kW, Q m³/s). Constant overall efficiency, no pump curve.
Solar sizing labelled simplified: kWp ≈ E_day/(PSH·PR), no hourly simulation
or batteries. Defaults: hf 4.15 m, TDH 36.15 m (static 20 + hf + minor 2 +
pressure 10), P ≈ 10.91 kW at η 65%, Q 20 L/s.

## 7. Drainage, salinity & yield
Hooghoudt labelled simplified: L² = (8K·d_e·h + 4Kh²)/q with user-entered
equivalent depth d_e (no impermeable-layer geometry), homogeneous soil,
steady flow. Defaults: K 0.5 m/day, d_e 1.0 m, h 0.6 m, q 5 mm/day →
L ≈ 24.98 m. LF = drained/applied; EC_drain ≈ ECw/LF (steady salt balance).
FAO Ky: 1 − Ya/Ym = Ky(1 − ETa/ETm), linear, no stage interaction.
WP = Ya/(10·ETa) kg/m³. Defaults: deficit 20%, loss 21%, Ya 4740 kg/ha,
WP 0.846 kg/m³.

## 8. Strict weather CSV
Exact header `date,Tmax,Tmin,RH,wind,Rs,rain`; ≥3 rows; valid increasing
YYYY-MM-DD dates, no duplicates/quotes/spaces/extra columns/non-finite
values; Tmax≥Tmin, RH 0–100, wind/Rs/rain ≥0 with stated caps. Daily ET0 by
the same FAO-56 function with site z/φ/α from section 1 and J from the date.
Bundled 8-row sample is labelled synthetic.
