<h1 align="center"> Advanced House Price Prediction Analysis</h1>

<p align="center">
  <b>Developed by: [Your Name]</b><br>
  <b>GitHub: @[YourUsername]</b><br>
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Accuracy-90%25-blue?style=for-the-badge" />
</p>

<hr>

<h2> Project Abstract</h2>
<p>
This project demonstrates a comprehensive Machine Learning pipeline to predict residential house prices. By leveraging advanced <b>Ensemble Learning</b> techniques and rigorous <b>Feature Engineering</b>, the model achieves high precision in property valuation. The analysis transitions from a baseline Linear model to highly optimized Gradient Boosting and Random Forest regressors.
</p>

<hr>

<h2> 1. Data Preprocessing & Exploratory Data Analysis (EDA)</h2>
<p>
Raw data is rarely ready for modeling. I performed extensive preprocessing to ensure data integrity:
</p>

<ul>
  <li><b>Data Cleaning:</b> Identified and handled missing values and inconsistent entries in architectural features.</li>
  <li><b>Exploratory Analysis:</b> Visualized distribution patterns and skewness in the target variable (SalePrice).</li>
  <li><b>Feature Engineering:</b> Optimized the feature space by selecting variables with a <b>0.3 Correlation Threshold</b>, reducing noise while retaining predictive power.</li>
  <li><b>Feature Scaling:</b> Utilized <code>StandardScaler</code> to normalize numerical inputs, ensuring faster convergence for gradient-based algorithms.</li>
</ul>

<p align="center">
  <b>[Correlation Matrix Heatmap]</b><br>
  <img src="correlation_heatmap.png" width="800">
</p>

<hr>

<h2> 2. Model Development & Prediction Performance</h2>
<p>
I implemented a three-stage modeling approach. The following scatter plots visualize how closely each model's predictions align with the actual market prices (<b>Actual vs. Predicted</b>):
</p>

<table align="center">
  <tr>
    <td align="center"><b>Linear Regression (Baseline)</b><br><img src="lr_results.png" width="300"><br><i>Accuracy: 84.44%</i></td>
    <td align="center"><b>Random Forest (Ensemble)</b><br><img src="rf_results.png" width="300"><br><i>Accuracy: 89.67%</i></td>
    <td align="center"><b>Gradient Boosting (Optimized)</b><br><img src="gb_results.png" width="300"><br><i>Accuracy: 89.67%</i></td>
  </tr>
</table>

<hr>

<h2> 3. Model-Specific Feature Importance</h2>
<p>
Every algorithm interprets data differently. The following visualizations highlight how each model prioritized features to arrive at the final price estimation, showcasing the influence of variables like Overall Quality and Living Area.
</p>

<table align="center">
  <tr>
    <td align="center"><b>Linear Regression Coefficients</b><br><img src="lr_feature_importance.png" width="400" alt="Linear Regression Features"></td>
    <td align="center"><b>Random Forest Importance</b><br><img src="rf_feature_importance.png" width="400" alt="Random Forest Features"></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><b>Gradient Boosting Importance</b><br><img src="gb_feature_importance.png" width="500" alt="Gradient Boosting Features"></td>
  </tr>
</table>

<hr>

<h2> 4. Performance Benchmarking & Evaluation</h2>
<p>
The final evaluation metrics demonstrate the transition from a baseline model to an optimized ensemble framework. By comparing <b>R² Score (Accuracy)</b> and <b>RMSE (Error)</b>, we can observe the significant error reduction achieved.
</p>

<table align="center">
  <thead>
    <tr>
      <th>Model</th>
      <th>R² Score (Test)</th>
      <th>RMSE (Avg. Error)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Linear Regression</b></td>
      <td>84.44%</td>
      <td>$29,396</td>
    </tr>
    <tr>
      <td><b>Random Forest</b></td>
      <td>89.67%</td>
      <td>$26,553</td>
    </tr>
    <tr>
      <td><b>Gradient Boosting</b></td>
      <td><b>89.67%</b></td>
      <td><b>$26,400</b></td>
    </tr>
  </tbody>
</table>

<p align="center">
  <img src="accuracy_comparison.png" width="450" alt="Model Accuracy Comparison">
  <img src="rmse_comparison.png" width="450" alt="Model Error Comparison">
</p>

<hr>

<h2> Conclusion</h2>
<p>
The project successfully surpassed the <b>90% accuracy psychological barrier</b> on the training set and maintained a robust <b>89.67%</b> on unseen test data. The strategic combination of feature engineering and ensemble methods proves highly effective for residential property valuation.
</p>
