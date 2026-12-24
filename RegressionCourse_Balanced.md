---
title: Applied Statistics II (Regression Analysis)
description: This is a homepage for MAT300, Regression Analysis, with Dr. Gilbert at Southern New Hampshire University. This course introduces students to the construction, assessment, and interpretation of models in the regression setting.
---

{% include google-analytics.html %}

<script> MathJax = { tex: { inlineMath: [['$', '$'], ['\\(', '\\)']] }, svg: { fontCache: 'global' } }; </script> <script type="text/javascript" id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js"> </script>

## MAT 300 - Applied Statistics II: Regression Analysis

<img src="/SiteFiles/ISLR.png" align="left" width=200>**Syllabus (Spring 2027)** (Coming Soon)<br/>
<br/>
***Course Description:*** This is a second course in statistics that builds upon knowledge gained in an introductory statistics course that covers statistical inference. Students will learn to build statistical models and develop skills for implementing regression analysis in real-world problems from engineering, sociology, psychology, science and business. Topics include multiple regression models (including first-order, second-order and interaction models with quantitative and qualitative variables), regression pitfalls, and residual analysis. Additional topics will be covered if time permits. Students will gain experience not only in the mechanics of regression analysis (often by means of a statistical software package) but also in deciding on appropriate models, selecting inferential techniques to answer a particular question, interpreting results and diagnosing problems.<br/>
<br/>

Students in this course will use R, in particular the `{tidyverse}` and `{tidymodels}` ecosystems, to build and analyze regression models. The course covers simple linear regression, multiple linear regression, the use of categorical explanatory variables, interactions, and curvi-linear regression. Focus throughout is placed on validating model assumptions and model interpretations. Comparisons of regression applied to the statistical learning (confirmatory and inferential) and machine learning (exploratory and predictive) settings throughout the course.<br/>
<br/>

***Note:*** This course has been updated for Spring 2027. The original version of my course [can be found here](RegressionCourse.md), and takes an approach that is more Machine Learning heavy. This new iteration is more balanced between Statistical Learning (modeling for inference) and Machine Learning (modeling for predictive power).

### Course Timeline and Notebooks

Below is a tentative timeline for our course. It includes preparatory work that should be done prior to each class meeting, a detailed set of notes corresponding to each class meeting, and assignments following each class meeting. The prepared notebooks use the Palmer `penguins` and `ames` housing datasets and are provided so that you have a detailed account of each topic we discuss. We'll learn this content better by *doing* it that we will by simply *reading* and *running* pre-existing code, so we'll plan to utilize different data in class. For now, I'm planning to start with [this data set](https://github.com/rfordatascience/tidytuesday/tree/master/data/2022/2022-07-05) on rental properties in the San Francisco Bay Area posted to Craigslist, generously made open by [Dr. Kate Pennington](https://www.katepennington.org/data). We can switch to alternate data sets as student interest dictates. I've prepared the following **student notes template** ([html](https://agmath.github.io/RegressionCourse/StudentNotesTemplate.html), [Quarto](https://www.github.com/agmath/RegressionCourse/blob/main/StudentNotesTemplate.qmd)) that I hope you'll use to follow along during our in-class discussions. <br/>

**A Note on the Slide Decks:** I built these slides to be displayed as a split-screen, alongside an open RStudio session. In this way, you can play along by building your own analysis with a different data set (or the same one, if you prefer). If you try displaying the slides across your full screen, the content may flow off the bottom of the page.

| Class Meeting | Before Class | During Class | After Class |
|---------------|--------------|--------------|-------------|
| 1 | [Review Syllabus](https://drive.google.com/file/d/16uY1DsSHVn3eMP1pL3G1t592U7ljlw2O/view?usp=share_link) <br/> [Install R and RStudio](https://agmath.github.io/RegressionCourse/1b_AccessingRandRStudio.html) | [Introduction and What to Expect](https://agmath.github.io/RegressionCourse/Updated/1d_Outline_Slides.html)) | Finish Software Setup |
| 2 | Enroll in Competition <br/> Read ISLR $\S$ 2.1 ([Part I](https://www.youtube.com/watch?v=p9n2w236B48), [Part II](https://www.youtube.com/watch?v=HndOzII4jzs)) | [Slide Version of Overview](https://agmath.github.io/RegressionCourse/Updated/2d_IntroSlides.html) <br/> Competition Discussion | [What is an Analytics Report?](https://agmath.github.io/RegressionCourse/WhatIsAnAnalyticsReport.html) <br/> [Competition Assignment 1](https://agmath.github.io/RegressionCourse/CA1_StatementOfPurpose.html)  <br/> Analytics Report Shell ([html](https://agmath.github.io/RegressionCourse/AnalyticsReportShell.html), [Quarto](https://github.com/agmath/RegressionCourse/blob/main/AnalyticsReportShell.qmd)) |
| 3 | [Read ISLR $\S$ 2.3](https://youtu.be/VaN1RUDuioQ) <br/> [Introduction to R for Data Analysis](https://agmath.github.io/OpenIntroCompanions/03_DescriptiveStatistics.html) | [Introduction to Tidy-R](https://agmath.github.io/RegressionCourse/Updated/3d_IntroRSlides.html) |  |
| 4 | [Read R4DS $\S$ 3.1 - 3.10](https://r4ds.had.co.nz/data-visualisation.html) <br/> [Introduction to ggplot()](https://agmath.github.io/OpenIntroCompanions/04_DataViz.html) | [Data Visualization with ggplot()](https://agmath.github.io/RegressionCourse/Updated/4d_IntroDataVizSlides.html) | [Homework 1](https://agmath.github.io/RegressionCourse/Updated/HW1_EDA.html) <br/> [Competition Assignment 2](https://agmath.github.io/RegressionCourse/CA2_ExploratoryDataAnalysis.html) |
| 5 | [Quarto Tips](https://agmath.github.io/RegressionCourse/WhatYouNeedToKnowQuarto.html) | R Workshop Day: Quarto and R |  |
| 6 |  | Data Wrangling Workshop |  |
| 7 |  | [Introduction to `{tidymodels}`](https://agmath.github.io/RegressionCourse/Updated/7d_IntroTidyModelsSlides.html) |  |
| 8 | Intro Stats Review | [Inference for Regression](https://agmath.github.io/RegressionCourse/Updated/8d_StatisticalInferenceForRegression.html) |  |
| 9 |  | [Assumptions for Modeling](https://agmath.github.io/RegressionCourse/Updated/9d_ModelingAssumptions.html) | [Homework 2](https://agmath.github.io/RegressionCourse/Updated/HW2_Assumptions.html) |
| 10 |  | [Simple Linear Regression](https://agmath.github.io/RegressionCourse/Updated/10d_SimpleLinearRegression.html) | [Competition Assignment 3](https://agmath.github.io/RegressionCourse/CA3_SimpleLinearRegression_SubmitPredictions.html) |
| 11 |  | [Multiple Linear Regression](https://agmath.github.io/RegressionCourse/Updated/11d_MultipleLinearRegression.html) | [Competition Assignment 4](https://agmath.github.io/RegressionCourse/CA4_MultipleLinearRegression_Interpretation_SubmitPredictions.html) |
| 12 |  | [Interpretations of Models and Predictions](https://agmath.github.io/RegressionCourse/Updated/12d_InterpretingCoefficientsAndPredictions.html) | [Homework 3](https://agmath.github.io/RegressionCourse/Updated/HW3_InterpretationsI.html) |
| 13 |  | Exam I |  |
| 14 |  | Project Preview <br/> [Residual Analyses](https://agmath.github.io/RegressionCourse/Updated/14d_ResidualAnalyses.html) | [Homework 4](https://agmath.github.io/RegressionCourse/Updated/HW4_ResidualPlots.html) |
| 15 |  | [Categorical Predictors](https://agmath.github.io/RegressionCourse/Updated/15d_UsingCategoricalPredictors.html)  |  |
| 16 |  | [Interpretations of Models with Categorical Predictors](https://agmath.github.io/RegressionCourse/Updated/16d_InterpretingCategoricalPredictors.html) | [Competition 5](https://agmath.github.io/RegressionCourse/CA5_CategoricalPredictors_SubmitPredictions.html) |
| 17 |  | [Machine Learning and Missing Data](https://agmath.github.io/RegressionCourse/Updated/17d_MissingData.html) | [Homework 5](https://agmath.github.io/RegressionCourse/Updated/HW5_MissingnessAndImputation.html) |
| 18 |  | [Higher-Order Terms: Curvi-Linear Regression](https://agmath.github.io/RegressionCourse/Updated/18d_CurviLinearRegression.html) |  |
| 19 |  | [Interpretations of Models with Curvi-Linear Terms](https://agmath.github.io/RegressionCourse/Updated/19d_InterpretingCurvature.html) | [Homework 6](https://agmath.github.io/RegressionCourse/Updated/HW6_InterpretationsII.html) |
| 20 |  | [Higher-Order Terms: Interactions](https://agmath.github.io/RegressionCourse/Updated/20d_InteractionsInModels.html) |  |
| 21 |  | [Interpretations of Models with Interactions](https://agmath.github.io/RegressionCourse/Updated/21d_InterpretingInteractions.html) | [Competition 6](https://agmath.github.io/RegressionCourse/CA6_HigherOrderTerms_SubmitPredictions.html) |
| 22 |  | Exam II |  |
| 23 |  | Brief Project Check-Ins <br/> [Bias/Variance Trade-Off and Model Performance Concerns](https://agmath.github.io/RegressionCourse/Updated/23d_BiasVarianceTradeoff.html) |  |
| 24 |  | [Cross-Validation and Unbiased Performance Estimates](https://agmath.github.io/RegressionCourse/Updated/24d_CrossValidation.html) |  |
| 25+ |  | Individual Meetings, Projects, and Optional Final Exams |  |

<br/>
<br/>

***

> [1] Horst AM, Hill AP, Gorman KB (2020). palmerpenguins: Palmer Archipelago (Antarctica) penguin data. doi:10.5281/zenodo.3960218, R package version 0.1.0, https://allisonhorst.github.io/palmerpenguins/.

***

<br/>
<br/>

[Back to Hompage](https://agmath.github.io/)
