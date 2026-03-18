# Modeling Ball-Out-of-Play Intervals in Football Matches

**Course:** Probability, Statistics, and the Structure of Randomness  
**Date:** December 2024  

## Overview

This project studies the time intervals between events where the ball leaves the field of play during two Boca Juniors Feminine football matches in Buenos Aires. Across 180 minutes of match time, 20 inter-event intervals are recorded and analyzed as realizations of a random process.

The goal is to determine whether a simple **memoryless** model (Exponential distribution) is adequate, or whether a more flexible **Gamma distribution** better captures the empirical waiting-time behavior.

## Analysis Steps

- Collect and aggregate 20 observed time intervals (in minutes) across two matches
- Compute descriptive statistics (mean, variance, standard deviation)
- Fit both an Exponential and a Gamma distribution to the data
- Compare:
  - Histograms with fitted PDFs
  - Empirical CDF vs theoretical Exponential/Gamma CDFs
  - Q–Q plots for the Gamma fit
  - Boxplots summarizing central tendency and spread

## Key Findings

- The Gamma PDF and CDF track the empirical distribution much more closely than the Exponential model.
- Q–Q plots show Gamma quantiles aligning closely with empirical quantiles, especially in the central region.
- Boxplots and summary statistics indicate a tight cluster of intervals around 2–3 minutes, consistent with the fitted Gamma shape.
- The process is not well-described by a constant-rate, memoryless model; instead, evolving match conditions (tactics, fatigue, intensity) lead to waiting times better modeled by a Gamma distribution.

## Tech Stack

- Python
- NumPy
- SciPy (Exponential and Gamma fits)
- Matplotlib

