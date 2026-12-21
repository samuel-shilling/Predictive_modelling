# Predictive modelling results (top-hat results)

## 1. Okay initial look at the results from a top-hat model fit. Inferred parameters are as follows: 
- fractional viewing angle = 0.66
- half-opening angle = 0.08 rad
- log10 on-axis kinetic energy = 53.35 erg
- log10 uniform density = -2.05 cm^-3
- p = 2.67

## 2. Given these, along with a redshift of 3.51 and an E_iso value of 9.79e54 erg (from https://arxiv.org/pdf/2610.32861), I derive an expected jet break time of 27.09 days (which is 6.37 dex in seconds). 
 
## 3. I have extrapolated the model (assuming no slope change) to 27.09 days and estimated the 90 percentile credible interval of the flux at this time which corresponds to:
- A median value of ~5e-7 mJy 
- A 5th percentile lower bound of ~2.5e-7 mJy 
- A 95th percentile upper bound of ~1.5e-6 mJy
 
 
## 4. Given the log10 on-axis kinetic energy of 53.35 erg and the observed gamma-ray isotropic energy of 9.79e54 erg (not geometrically corrected), I calculate an efficiency of 97.7%. This is obviously unrealistic and potentially implies the jet is wider, or contains extended structure (i.e. Gaussian or power-law wings)
 
## 5. So, this means the jet break should have occurred a few weeks ago (not garunteed ofc). Nonetheless, a safe approach is to assume that if no jet break has occured, the expected flux today (55 days post burst) should be around ~1e-7 mJy (just by extrapolating the model with no slope change). This means that if we observe and get upper limit at this brightness, it would indicate a jet break has occurred in the interval of 10 d < t < 55 d 
