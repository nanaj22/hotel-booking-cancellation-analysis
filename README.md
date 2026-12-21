# Hotel booking cancellations in Portugal

I led a five-person university project and was responsible for cleaning, preprocessing and exploring 119,390 booking records from two hotels. For this portfolio version, I used AI assistance to revisit the cleaning decisions, rebuild the models and check the results.

[View the notebook with results](hotel-cancellations.ipynb)

## Should identical rows be removed?

This was the cleaning decision that changed the results most visibly. Removing 31,994 repeated rows brought the cancellation rate down from **37.04% to 27.49%**. Without unique booking IDs, I couldn't tell whether identical rows represented duplicate entries or separate reservations with the same details. I kept all rows for the main analysis and reported both rates. The dataset counts no-shows as cancellations.

## How far ahead did guests book?

![Cancellation rates by lead time, from 9.6% within a week to 57.0% over 180 days ahead](lead.png)

For bookings made more than 180 days ahead, I would test whether a reminder helps guests cancel earlier, giving the hotel more time to resell rooms. I'd measure how many room nights the hotel recovered.

## Can we flag cancellations at booking?

The original classifier had access to the final reservation status, which gave away the answer. The revised notebook excludes it and tests on 7,245 later bookings from April to June 2017.

At the default threshold, the gradient boosting model reached **74.96% accuracy** and caught 35.90% of cancellations. Lowering the threshold to 0.28 caught 81.49%, but 1,571 of the 3,319 alerts were false alarms. I'd test low-cost reminders before using these scores for anything that affects a reservation.

## Run the analysis

Download [Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) and use the 32-column hotel_bookings.csv. Open the notebook in Colab and upload the CSV when prompted. To run locally, put the CSV beside the notebook, install the dependencies with `pip install -r requirements.txt` in a Python 3.12 Jupyter environment and run all cells. The notebook creates the results folder.

Original dataset by Nuno Antonio, Ana Almeida and Luis Nunes, [Hotel booking demand datasets](https://doi.org/10.1016/j.dib.2018.11.126).
