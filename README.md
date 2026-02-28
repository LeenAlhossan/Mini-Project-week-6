What I Did in the EDA
First, I analyzed the numeric features (age, income, spend) using histograms and KDE plots to understand their distribution and check for skewness or extreme values.
I calculated skewness and found that income is clearly right-skewed, so I noted that it may require a log transformation before modeling.
Then, I performed group analysis using the segment column. I compared median and IQR values across segments to see behavioral differences. One segment showed a higher median spend and wider variability, which indicates distinct spending behavior.
Next, I computed the correlation matrix and visualized it with a heatmap. I observed a strong positive correlation between income and spend, which may indicate multicollinearity if both are used in the model.
Finally, I summarized the findings into modeling decisions:
Apply transformation where needed.
Monitor correlated features.
Consider segment-based interactions in the model.
The goal of this EDA was to turn observed patterns into clear modeling decisions before moving to the modeling phase.
