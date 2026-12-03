# Tonight's Call List

A one-page decision tool for a hotel front-office manager: **which upcoming bookings should the front desk call first** when there is only time to call about 20% of them?

**Open it:** https://junran-z.github.io/tonights-call-list/

- Drag the capacity slider to see which bookings make the list and what share of likely cancellations that list reaches, compared with today's rule of thumb (longest lead time first) and random calls.
- Risk scores come from a gradient-boosting model evaluated with 5-fold cross-validation on the training data (average precision 0.926 vs. 0.775 for logistic regression). The rows shown are held-out validation bookings; the test set was never used.
- Limits: the model predicts who *may* cancel; it does not show that a call prevents a cancellation. Data: public [Kaggle Hotel Reservations dataset](https://www.kaggle.com/datasets/ahsan81/hotel-reservations-classification-dataset) (2017–2018), with no booking IDs.

Built for the QM 47400 Predictive Analytics Poster-to-Product sprint (Group 06), Mitch Daniels School of Business, Purdue University.
