# Stochastic predator-prey model

Course project, Stochastic Methods, SPEIT (Shanghai Jiao Tong University), June 2026.
Written with Yanis Rabia.

A Lotka-Volterra system where the prey population is disturbed by a random
"virus" term `X_t`:

```
dV = V (2/3 - 4/3 P + X_t) dt
dP = P (-1 + V) dt
```

From one observed trajectory, the goal is to identify the process `X_t`, then
estimate the probability that each population goes extinct.

## Model 1: identifying X_t

1. The time step is recovered from the predator equation, which has no noise:
   `dt = 0.015`, so the horizon is `tau = 30`.
2. Inverting the prey equation gives `X_t` exactly (reconstruction error 0).
3. Four candidate processes are compared. `X_t` stays bounded and returns to a
   mean value, so only the Ornstein-Uhlenbeck process fits.

![Candidate processes vs observed X_t](figures/candidate_processes.png)

4. Fitted parameters: `gamma = 0.069`, `m = -0.657`, `s = 0.052`.
5. The residuals have heavier tails than a Gaussian (4th moment 6.3 instead of
   3). An OU process with Laplace noise matches this better (6.0).

## Extinction probability

A population is extinct when it drops below 0.01. With Euler-Maruyama
simulations of the full system:

| Population | P(extinction before t = 30) | Extinction time |
|---|---|---|
| Prey | 0.0002 | Gamma law, mean about 131 |
| Predators | 0.34 | Gamma law, KS p-value 0.33 |

![Distribution of the predator extinction time](figures/extinction_time.png)

## Model 2: system with an extra noise term

The prey equation gets an extra term `sigma dX_t`.

- `sigma` is estimated from the quadratic variation: about 0.28.
- `X_t` is the same Ornstein-Uhlenbeck process as in model 1.
- `X_tau` follows a normal law (mean -0.58, std 0.14, KS p-value 0.96).

## Files

```
notebooks/model1_ornstein_uhlenbeck.ipynb   model 1 and extinction study
notebooks/model2_noisy_system.ipynb         model 2
figures/                                    figures used above
archive/                                    drafts and the unfinished report
```

The data files `virus4.csv` and `virus6.csv` were provided by the course and
are not included. Place them next to the notebooks to run them.

```bash
pip install numpy scipy matplotlib jupyter
```
