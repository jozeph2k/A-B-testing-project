# A/B Test: Content 

This project simulates a complete, production-style A/B test measuring the causal impact 
of a personalized content recommendations widget on user engagement for a streaming platform. 
Before collecting any data, the experiment was designed with pre-registered hypotheses and a 
power analysis to determine the required sample size  875 users per group at 80% power and 
5% significance. The experiment ran with 5,000 users per group (10,000 total), split 50/50 
between control (no recommendations) and treatment (recommendations shown). Prior to reading 
results, Sample Ratio Mismatch (SRM) and covariate balance checks confirmed the randomization 
was valid.

Statistical testing follows a strict 4-step hypothesis testing framework. Session duration 
was tested with a Welch two-sample t-test (t = 15.17, p < 0.001, 95% CI [+21.9s, +28.3s], 
Cohen's d = 0.30). Click-through rate was tested with a two-proportion Z-test (z = 8.97, 
p < 0.001, 95% CI [+2.5pp, +4.0pp]). Both metrics were evaluated under Bonferroni correction 
for simultaneous testing and remained significant. Segment analysis by device and user type 
confirmed consistent effects across all subgroups.

Both metrics exceeded their pre-registered MDEs, leading to a clear recommendation to ship 
the feature. The analysis also discusses key real-world caveats  novelty effect, SUTVA 
assumptions, and long-term monitoring plus an introduction to CUPED (variance reduction 
technique used at Netflix, Airbnb, and Google) as an advanced next step. Built in Python 
using SciPy, Statsmodels, Matplotlib, and Seaborn.

## Stack
Python · SciPy · Statsmodels · Pandas · Matplotlib · Seaborn
