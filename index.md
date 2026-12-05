---
layout: portfolio
title: NG SAM NEI — Data Science Portfolio
---

<section class="hero">
  <p class="eyebrow">University of Macau · CISC7204</p>
  <h1>NG SAM NEI</h1>
  <p class="lede">Data Science Portfolio</p>
  <p>I’m a University of Macau student developing skills in data analysis, model evaluation and visual storytelling. As Team 04’s coordinator and project tracker, I helped organise how we documented and communicated our semester project.</p>
  <a href="#semester-project" class="button">Explore the semester project</a>
</section>

## Technical skills

<ul class="skills">
  <li>Python and pandas</li><li>Jupyter notebooks</li><li>Matplotlib and seaborn</li><li>scikit-learn and LightGBM</li><li>Cross-validation and model interpretation</li><li>GitHub project documentation</li>
</ul>

## Semester project

### LightGBM-Based House Price Prediction in Ames, Iowa

**Status:** Completed · Class E, Team 04

**Research question:** How accurately can a refined LightGBM model predict home sale prices in Ames, and how does it compare with baseline models on the same folds?

We used historical Ames sales, explored missing values and the sale-price distribution, engineered housing features and compared models using five fixed folds. We fitted learned preprocessing within training folds and evaluated errors on log sale prices.

<div class="metrics">
  <div><strong>0.12473</strong><span>Selected model’s mean log RMSE</span></div>
  <div><strong>0.13554</strong><span>Baseline LightGBM mean log RMSE</span></div>
  <div><strong>7.97%</strong><span>Relative reduction in mean log RMSE</span></div>
</div>

<figure>
  <a href="{{ '/images/lgbm_20_final_full_cv_selection.png' | relative_url }}"><img src="{{ '/images/lgbm_20_final_full_cv_selection.png' | relative_url }}" alt="Mean five-fold log RMSE for the candidate models. The selected LightGBM configuration has the lowest mean log RMSE." loading="lazy"></a>
  <figcaption>The selected LightGBM averaged 0.12473 log RMSE across five fixed folds, compared with 0.13554 for the ordinal LightGBM baseline. Lower is better. The 7.97% reduction is relative to the baseline’s error. Error bars show the standard deviation across folds.</figcaption>
</figure>

<figure>
  <a href="{{ '/images/lgbm_21_final_treeshap_summary.png' | relative_url }}"><img src="{{ '/images/lgbm_21_final_treeshap_summary.png' | relative_url }}" alt="TreeSHAP feature contribution chart with QualityTotalSF ranked first." loading="lazy"></a>
  <figcaption>QualityTotalSF had the highest average absolute contribution to model predictions across the first 300 test rows.</figcaption>
</figure>

Limitation: The same five folds were used to compare and select models, so the reported error comes from historical Ames data used in model selection. A simple next step is to hold out a separate set of newer sales records and test the final model once on that untouched set to check generalisability.

### My contribution

I coordinated the schedule, tracked the deliverables, checked completion evidence and prepared an individual demo explaining how the team moved from data exploration to model comparison.

<div class="actions">
<a class="button" href="https://github.com/mc653292/data-science-project">Code, results and reproduction guide</a>
<a href="https://youtu.be/aHz-6d9U8PM">Individual demo</a>
<a href="https://youtu.be/ojF2JFD4qnI">Full Individual FinalStory</a>
<a href="https://youtu.be/j8Phahu1J94">Team demo</a>
</div>
