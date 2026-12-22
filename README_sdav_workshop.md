# SDAV lab: three case studies

**Akshita R** (1TD25AI003), III semester, AI & ML, BMS Institute of Technology and Management

Statistical Data Analysis & Visualization

## Case studies

| Notebook | Topic | Main method | Main result |
|---|---|---|---|
| `CS1_Student_Performance_Analysis.ipynb` | Student performance | t-tests, Chi-square, regression | Past failures are the strongest predictor of the final grade |
| `CS2_Spam_Detection_Naive_Bayes.ipynb` | Spam and ham | Multinomial Naive Bayes | Caught 137 of 149 spam messages (91.9%) |
| `CS3_Stock_Market_Forecasting.ipynb` | Stock market (Infosys) | Log returns, ARIMA | The simplest model forecast best, with a 5.2% average error |

All three are in the `student_notebooks` folder. My eight lab programs are in [discrete-probability-distributions-lab](https://github.com/akshitarajesh2-code/discrete-probability-distributions-lab).

## What I learnt

**Student performance:** I learnt to pick a test by looking at the data first. Two separate groups need an independent t-test, the same students measured twice need a paired t-test, and two categories need a Chi-square test.

**Spam and ham:** I learnt why accuracy can mislead when one class is much larger. Precision and recall show the mistakes that accuracy hides.

**Stock market:** I learnt that time series data must be split in time order, or the model sees the future. I also learnt that a more complex model is not always a better one.

### Ideas that connect all three

- A small p-value shows evidence of a difference, not a large difference. Effect size answers that.
- Failing to reject H0 does not prove that H0 is true.
- Correlation does not show cause.
- A model should be judged on data it has not seen.

### Practical skills

- Cleaning data before analysis, such as removing the blank last row in the stock file
- Running notebook cells in order, so that `df` exists before it is used
- Using GitHub Codespaces, and pulling, committing and syncing changes

## How to run

1. Open a notebook in the `student_notebooks` folder and click the **Open in Colab** button at the top.
2. In Colab, click **Runtime → Run all**.

The notebooks read their datasets straight from this repository, so nothing needs to be uploaded to Colab.

## Credits

Course notebooks and datasets: [chetanadhikary/sdav-workshop](https://github.com/chetanadhikary/sdav-workshop)
