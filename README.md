# daily_energy (English)

English translation (with an EN/DE language toggle and metric/imperial units) of [maria-steps/daily_energy_public](https://github.com/maria-steps/daily_energy_public).
A web app that calculates basal metabolic rate, activity energy, and total daily energy needs.

## Calculations
- Basal metabolic rate: Harris-Benedict equation
- Total energy needs: BMR × (PAL + exercise bonus)
- Water needs: 35–40 ml per kg of body weight (minus 800 ml, roughly what food provides)
- BMI reference ranges: age-based NRC values (USA)

The activity levels follow the DGE (German Nutrition Society) PAL ranges. The
calculation uses the midpoint of the selected PAL range; regular exercise adds 0.3
to the factor.
