[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/YUvA8hIt)
# Integration 2 — PyTorch: Housing Price Prediction

**Module 2 — Programming for AI & Data Science**

See the [Module 2 Integration Task Guide](https://levelup-applied-ai.github.io/aispire-14005-pages/modules/module-2/learner/integration-guide) for full instructions.

---

## Quick Reference

**File to complete:** `train.py`

**Install PyTorch before running:**
```bash
pip install torch --index-url https://download.pytorch.org/whl/cpu
```

**Branch:** `integration-2/pytorch`

**Submit:** PR URL → TalentLMS Unit 8 text field
# PyTorch Housing Price Prediction - Documentation

## 1. What the model predicts
The model predicts the price of an apartment in Jordanian Dinars (price_jod).  
It uses 5 input features:
- `area_sqm`: Apartment area in square meters
- `bedrooms`: Number of bedrooms
- `floor`: Floor number
- `age_years`: Building age in years
- `distance_to_center_km`: Distance to city center in km

## 2. Training configuration
- Number of epochs: 100
- Learning rate: 0.01
- Optimizer: Adam
- Loss function: MSELoss (Mean Squared Error)

## 3. Training outcome
- The loss decreased steadily during training.
- Final loss: 1944616576.0000

## 4. One behavioral observation
- The loss decreased rapidly in the first 20 epochs and then gradually leveled off, indicating the model learned most patterns early on.
