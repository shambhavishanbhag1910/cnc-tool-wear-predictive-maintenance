#### Practice Data science interview questions with 80 20 rule.
```text
Data set 1: tool wear dataset

Business problem:

During machining operations, cutting tools gradually wear out. Replacing a tool too early increases tooling cost. Replacing it too late can damage the component, reduce dimensional accuracy, affect surface finish, and cause production downtime.

```
Data set 2: Dynamic Surge Pricing & Demand Forecasting

```text
🛠️ The Implementation Blueprint

1. Data Collection & Simulation (The 20% Effort)
    Instead of a clean Kaggle dataset, use a slightly messy public dataset or generate synthetic data to mimic a real production environment.
        Target Variable: Continuous trip price (Surge Multiplier) or exact Delivery Time (ETA in seconds).
        Features to include: * Temporal: Hour of day, day of week, holiday flags.
            Spatial: Pickup/drop-off coordinates or neighborhood clusters.
            Environmental: Weather conditions (rain, snow, temperature).
            System State: Number of active drivers vs. active riders in a given radius (supply/demand ratio).

2. High-Yield Data Engineering (Where 80% of Interview Questions Come From)
    Interviewers rarely ask about your modeling; they ask about your data choices. Focus heavily here:
        Handling Spatio-Temporal Data: Use target encoding or sinusoids ($\sin$ and $\cos$ transformations) to handle cyclical time features (e.g., mapping hour 23 and hour 0 as close together).
        Extreme Outliers: Real-world surge pricing has massive spikes during storms or concerts. Show how you handle these—using a robust loss function like Huber Loss or MAE instead of standard MSE, which gets skewed by outliers.Collinearity: Deal with features that track together (e.g., rain volume vs. cloud cover) using Variance Inflation Factor (VIF) or PCA.

3. Progressive Modeling Strategy
    Don't just jump to a complex model. Build a narrative of how you iteratively improved your system:
        Baseline: A simple, interpretable Linear Regression or Ridge/Lasso to establish a performance floor.
        Advanced Non-Linear: An ensemble tree-based model like XGBoost or LightGBM to capture complex feature interactions (e.g., if Rain == True AND Supply/Demand < 0.5).

4. Evaluation and Business Metrics
    This is what separates juniors from seniors. Don't just say "My $R^2$ was 0.85." * Statistical Metrics: Use MAE (Mean Absolute Error) for easy business interpretation, and RMSE to heavily penalize massive pricing misses.
    Business Translation: Translate your error into dollars. "An average MAE of $1.20 means our pricing engine deviates slightly, but by segmenting the model by peak hours, we reduced under-pricing errors by 15%, directly protecting driver retention."

5. Explainability
    Implement SHAP (SHapley Additive exPlanations) or LIME.

```