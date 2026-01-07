## Elo Rating System

**Definition**
- The Elo rating system is used to measure a player’s relative skill level by updating their rating after each match based on the opponent’s strength and the match result. It provides a dynamic way to estimate how likely a player is to win against another.

**Why was this implemented with the models (more specifically the XGBoost model)**
- An Elo rating system improves an XGBoost model’s accuracy by encoding a player’s latent skill into a single, noise-resistant feature that reflects long-term performance better than raw rankings or stats. When computed pre-match and combined with surface-specific Elo, it gives XGBoost a strong, leakage-free signal that significantly improves generalization on future matches.

**How it work's**
- Elo estimates the expected outcome between two players based on their ratings:

```math
E_A = \frac{1}{1 + 10^{(R_B - R_A)/400}}
```

- Ratings are updated after a match using:

```math
R_A' = R_A + K(S_A - E_A)
```

**Symbol Definitions:**
- Ra — current rating of player A  
- Rb — current rating of player B  
- Ea — expected score for player A  
- Sa — actual score for player A  
- Ra' — updated rating of player A  
- K — rating update factor  