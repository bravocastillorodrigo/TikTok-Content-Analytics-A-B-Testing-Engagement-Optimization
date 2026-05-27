# TikTok Content Analytics — A/B Testing & Engagement Optimization

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![pandas](https://img.shields.io/badge/pandas-2.0-lightblue?logo=pandas)
![scipy](https://img.shields.io/badge/scipy-stats-green)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

## Overview

This project applies **statistical hypothesis testing** to identify what drives engagement on TikTok. Using a dataset of 1,200 videos (2018–2022), I explore three questions relevant to content strategy and influencer marketing:

1. **Does video duration impact engagement rate** within Food and Comedy content?
2. **Do micro-influencers outperform mega creators** in engagement?
3. **What is the sweet duration** — the optimal video length for each content type?

The analysis combines A/B testing, ANOVA, and exploratory data analysis to generate actionable insights for content creators and marketing teams.

---

## Key Findings

### 1. Duration vs Engagement (A/B Test)

| Category | Short videos | Long videos | p-value | Significant |
|----------|-------------|-------------|---------|-------------|
| Food     | 11.44%      | 14.11%      | 0.0019  | ✅ Yes      |
| Comedy   | 12.88%      | 15.19%      | 0.00004 | ✅ Yes      |

> Longer videos generate significantly higher engagement in both categories. We reject H₀ in both cases (α = 0.05).

---

### 2. Influencer Size vs Engagement (ANOVA)

| Tier     | Followers   | Mean Engagement |
|----------|-------------|-----------------|
| Micro    | < 100K      | **15.19%**      |
| Mid-tier | 100K – 1M   | 14.82%          |
| Macro    | 1M – 10M    | 13.59%          |
| Mega     | > 10M       | 11.85%          |

> ANOVA confirms a statistically significant difference across tiers (p < 0.0001).  
> Micro-influencers generate **28% more engagement** than Mega creators.  
> Notably, Micro vs Mid-tier is **not significant** (p = 0.58) — the real engagement drop occurs beyond 1M followers.

**Business implication:** For brands targeting niche markets, partnering with Mid-tier creators (100K–1M) may offer the best balance of reach and engagement efficiency.

---

### 3. Sweet Duration

| Category   | Sweet Spot | Mean Engagement |
|------------|------------|-----------------|
| All Videos | 45–60s     | 15.53%          |
| Food       | 45–60s     | 15.43%          |
| Comedy     | 30–45s     | 16.37%          |

> Food content peaks at **45–60 seconds** — enough time to showcase a recipe properly.  
> Comedy peaks earlier at **30–45 seconds** — attention drops faster with entertainment content.

---

## Project Structure

```
tiktok-ab-test/
├── data/
│   └── dataset_free-tiktok-scraper_2022-07-27.xlsx
├── notebook/
│   └── tiktok_ab_test.ipynb      ← main analysis
├── images/
│   ├── duration_ab_test.png
│   ├── influencer_tier_engagement.png
│   └── sweet_duration.png
└── README.md
```

---

## Methodology

### Metric
**Engagement Rate = likes ÷ views**

Used as a proxy for audience retention, since TikTok's watch-time data is not publicly available. A higher engagement rate indicates that viewers not only watched but actively responded to the content.

### Statistical Tests

| Analysis | Test | Why |
|---|---|---|
| Duration vs Engagement | Two-sample t-test | Comparing 2 independent groups |
| Influencer Size | One-way ANOVA + pairwise t-tests | Comparing 4 groups simultaneously |
| Sweet Duration | Descriptive + segmented means | Identifying non-linear patterns |

### Content Classification
Videos were classified into Food and Comedy categories using keyword matching across hashtags and captions:
- **Food:** `food, cook, recipe, sushi, ramen, eating, tiktokfood`
- **Comedy:** `funny, comedy, meme, prank, humor, lol, jokes`

### Influencer Tiers (industry standard)
| Tier | Followers |
|---|---|
| Micro | < 100K |
| Mid-tier | 100K – 1M |
| Macro | 1M – 10M |
| Mega | > 10M |

---

## Limitations

- Engagement rate is a **proxy** for retention — actual watch-time data is not publicly available
- Dataset reflects **2018–2022 trends**; TikTok's algorithm may have evolved significantly
- Content classification relies on hashtags and captions, which may **misclassify** some videos
- Some duration buckets have **small sample sizes** (n < 10), marked as low-confidence in visualizations
- This analysis shows **correlation, not causation** — higher engagement in longer videos may reflect content quality rather than duration itself

---

## How to Run

```bash
# 1. Clone the repository
git clone https://github.com/your-username/tiktok-ab-test.git
cd tiktok-ab-test

# 2. Install dependencies
pip install pandas scipy matplotlib seaborn openpyxl jupyter

# 3. Launch Jupyter
jupyter notebook notebook/tiktok_ab_test.ipynb
```

---

## Dataset

- **Source:** TikTok Scraper (public dataset, July 2022)
- **Size:** 1,200 videos
- **Period:** May 2018 – July 2022
- **Fields:** views, likes, comments, shares, duration, hashtags, author metadata

---

## Author

**Rodrigo Bravo**  
Data Analyst | Kamakura, Japan  
[LinkedIn](https://www.linkedin.com/in/ACoAAC3IHVMBjRt8oyj85i8ywoVNVOx1klLM8_s)

---

*This project is part of my data analytics portfolio. Feedback welcome!*
