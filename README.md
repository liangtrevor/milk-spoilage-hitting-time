# milk-spoilage-hitting-time

Modelling bacterial growth in milk as a Yule (pure-birth) process to study spoilage time. Originally a course project that I did for MATH 348 (Stochastic Modelling and Simulation) at SFU in Spring 2026. Since revised. 

## Questions
How long does it take until a carton of milk spoils, what's the variability of that time, and how might we time an intervention (UV treatment) that culls bacterial cells to extend shelf life? 

## Model
- Studying N(t) = bacterial cells per µL, a Yule process: each cell divides at rate λ,
  with no death.
- λ = ln(2) / 7 h^-1, from an assumed 7-hour doubling time.
- Spoiled when N(t) reaches K = 1000, starting from one cell. 

## Methods
- Derived the distribution of N(t) (geometric) and the spoilage time.
  - t = sum of Exp(λn) waiting times. 
- Checked the results with 10,000 Gillespie simulations.
- Simulated a UV treatment (95% cell reduction) at different times τ.

## Results

Analytical E[T]: 75.6 h // simulated E[T]: 75.5 h

Analytical SD(T): 12.95 h // simulated SD(T): 12.9 h 

- Sell-by time at approximately 1% spoilage risk: 54 h.
- Best simulated UV time: τ ≈ 55.5 h, giving expected shelf life of about 106 h.

## Limitations
The parameters are assumed, not fitted to data or informed by domain knowledge. The model doesn't account for death or temperature variation, and the predicted shelf life from the model is much shorter than that of milk sold in real life. This is a demonstration of stochastic modelling and simulation. 

## References 
https://royalsocietypublishing.org/rstb/article/380/1919/20230299/109658/Reading-Yule-in-light-of-the-history-and-present
