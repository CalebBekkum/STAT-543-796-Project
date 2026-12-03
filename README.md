# STAT-543-796-Project
Hotel cancellations create uncertainty in room availability, staffing, and revenue planning, so this project examined whether reservation information could identify bookings at greater risk of cancellation. A logistic regression model provided an interpretable risk assessment, while a Random Forest benchmark achieved the strongest test-set discrimination, with an area under the ROC curve of 0.754. Longer booking lead times and histories of prior cancellations were particularly useful indicators of elevated cancellation risk. These results could help hotels concentrate reminder campaigns and other revenue-management actions on higher-risk reservations rather than intervening with every guest.

Full Report
https://calebbekkum.github.io/STAT-543-796-Project/543-796-Grad-Project.html

# Reproducibility

The dataset used in this analysis is publicly available from the TidyTuesday repository. 
To download the data used in this project, run:

```r
source("download_data.R")


