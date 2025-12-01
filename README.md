# Ensemble-learning


This project is part of my #100DaysOfAIML challenge.
On Day 10, I explored Ensemble Learning by training individual models and then combining them to compare how ensemble methods improve accuracy.

🚀 What I Did

I trained two different machine learning models on a classification dataset:

Decision Tree Classifier

Logistic Regression

Then I combined them using a Soft Voting Classifier (Ensemble Learning).

This allowed me to check whether combining models → gives better accuracy compared to individual models.

📊 Results
✔ Individual Model Accuracies
Model	Accuracy
Decision Tree	0.8350
Logistic Regression	0.7950
✔ Ensemble Model Accuracy
Model	Accuracy
Voting Classifier (DT + LR)	0.8350
📝 Observation

Logistic Regression performed slightly worse.

Decision Tree did better.

The Voting Classifier matched the best model, showing that ensembles help stabilize predictions and reduce variance.

On more complex or noisy datasets, ensemble accuracy typically improves further.

🧠 Key Takeaways

Ensemble Learning combines multiple models to improve performance.

It reduces variance and stabilizes predictions.

Even when accuracy doesn’t improve, ensembles still offer reliability.

On larger, noisier datasets → ensembles shine even more.
