For Model 1, I would explain it at two levels:

Global explanation
I will use SHAP for this, to clearly communicate that variables like age, credit amount, duration, checking account status, and sex-related encoded features have the largest overall impact. I will support this with the following visualizations

SHAP summary beeswarm: this will help explain feature importance + directionality across all samples
Global bar chart of mean absolute SHAP values: This will show a quick ranked importance view
Group fairness bars/disparity charts: This shows the behavior differences across protected groups at population level


Local explanation 

This will help me explain why one specific prediction happened for a single applicant.

I will use LIME  here to show the top features pushing that prediction toward Good or Bad credit. This is easy to present to non-technical users because each feature appears as a signed contribution.

I would also add a SHAP force or waterfall plot for the same individual to give a model-faithful additive breakdown from baseline to final score.

I would support this with:
LIME local bar chart: this gives the most interpretable per-case explanation

SHAP force/waterfall plot: this shows a precise per-feature contribution for one prediction