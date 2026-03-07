This experiment builds upon  my undergraduate capstone as a machine learning demonstration, however the results proved to be quite interesting.
The analysis examines publicly available movement data alongside Midwest governors' press releases about COVID-19 dangers to assess whether official communications influenced citizen mobility during the pandemic.
Unlike the original paper, which used linear regression, this ML analysis employs advanced methods: Random Forest, XGBoost, LightGBM, and Neural Networks to predict movement patterns based on gubernatorial press releases.
Original capstone: https://lux.lawrence.edu/luhp/179/. 
Key Findings (in this analysis):
XGBoost achieved the best performance (R² = 0.94), outperforming LightGBM (R² = 0.92) and Random Forest (R² = 0.83). 
Across all three models, governors' press releases emerged as the dominant predictive factor, corroborating the original capstone findings with more sophisticated analytical methods.
While these statistical experiments do not establish causality, the results suggest governors' communications had a measurable impact on reducing citizen movement.
Deep learning was also implemented to demonstrate cutting-edge ML techniques; however, the neural network underperformed (R² = 0.63) compared to tree-based models—an expected outcome for tabular data of this size—while still illustrating the application of advanced AI methods to policy analysis.


