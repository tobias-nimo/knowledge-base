# Properties of Data
Before analyzing data, it helps to know what kind of stuff you are dealing with. Data can be described along three axes: 
- how structured it is, 
- whether it is numeric or labels, and 
- how big it is.

## Structured vs. Unstructured Data
#structured-data is organized like a table in a database or spreadsheet. #unstructured-data records the state of the world in a more heterogeneous way, like Wikipedia (text, images, links) or a medical record (a mix of notes and test results).

This book focuses on **structured data**, usually represented as a **matrix**:
- **Rows** are distinct items or records.
- **Columns** are distinct properties (features) of those items.

## Quantitative vs. Categorical Data
- **Quantitative data** is numerical (height, weight). It plugs directly into formulas and models, and can be shown in conventional graphs and charts.
- **Categorical data** is labels describing the objects (gender, hair color, occupation). It can be just as precise and meaningful, but **you can't work with it using the same techniques**.

## Big Data vs. Little Data
Data science is often conflated with #big-data, the analysis of massive data sets from computer logs and sensors. In principle more data is never worse, since you can always **sample** down to a smaller set. 

But in practice, things get harder as volume grows:
- **Analysis cycle time slows down.** Small spreadsheets respond instantly, so you can experiment and play "what if?". Massive data sets can take hours or days per answer. Clever algorithms help, but staying small generally means faster exploration.
- **Large data sets are hard to visualize.** Plots with millions of points can't be displayed or conceptually understood. How do you understand what you can't see?
- **Simple models don't need massive data.** A decision like "should we offer this person life insurance?" depends on a few variables (age, gender, height, weight, existing conditions). One million people with outcomes should give a good model, and hundreds of millions probably won't improve it substantially.

### Big data is often bad data
Big data is usually the **by-product of some system**, not collected to answer your question, so you may need heroic efforts to make sense of it just because you have it.

Consider gauging voter preferences:
- **Big data approach:** mine massive Twitter/Facebook feeds for clues about opinions.
- **Small data approach:** poll a few hundred people with the specific question.

The poll will likely be more accurate. The right data set is the one **most directly relevant to the task**, not the biggest.

> [!tip] Take-home lesson
> Don't blindly aspire to analyze large data sets. Seek **the right data** to answer a given question, not the biggest thing you can get your hands on.
