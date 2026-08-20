**Project:** Pharma Event Study



**Goal:**

To understand how drug approval and rejection news affects the stock prices of pharmaceutical companies.



**What I did:**

* Downloaded daily stock prices for 3 pharma companies (Sun Pharma, Dr Reddy, Cipla) using Python (yfinance).
* Created a small list of example drug approval/rejection events.
* Plotted stock price paths around each event (from 20 days before to 20 days after).
* Calculated average returns 10 and 20 days after events, separately for approvals and rejections.



**Tools used:**

Python, pandas, numpy, yfinance, matplotlib, seaborn (in Google Colab).



**Key finding:**

In this toy dataset, approvals tended to have positive returns after the event, while rejections had negative returns. This shows how event-driven analysis can help investors think about risk and opportunity.



**Note:**

Event dates and drug names in this project are examples for learning. In a real project, I would use verified FDA/company announcement data.



**Link to code:**

https://colab.research.google.com/drive/14--qZyTVydcYVsvn1ga7lpnkR5grMuct?usp=sharing

