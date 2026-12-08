# Tonight's Call List

A one-page tool for a hotel front-office manager: which upcoming bookings should the desk call first, when there is time to call only some of them?

**Open it:** https://junran-z.github.io/tonights-call-list/ (team launch version: https://hotel-call-list.github.io/)

- Drag the slider to set how many bookings the team can call; the page shows which bookings are on the list and what share of would-be cancellations it reaches, compared with today's rule of thumb (longest lead time first) and random calls.
- Model: gradient boosting, 5-fold cross-validated average precision 0.926 vs. 0.775 for logistic regression, training data only (the test set was never used). The call list shows 2,000 held-out sample bookings with no booking IDs.
- Limit: it predicts who may cancel; it does not show that a call prevents a cancellation.

Data: ahsan81, [Hotel Reservations Dataset](https://www.kaggle.com/datasets/ahsan81/hotel-reservations-classification-dataset), Kaggle. Built as a team project in QM 47400 Predictive Analytics (Poster-to-Product), Purdue University.
