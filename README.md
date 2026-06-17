# Cross-Platform Social Media Performance Dashboard

An executive-level Power BI dashboard analyzing post performance, virality, sentiment, and content trends across Instagram, TikTok, X, and YouTube Shorts. Built to help a social/marketing team understand *what type of content goes viral and where*.

![Dashboard Preview](assets/dashboard_preview.png)

## Overview

This project takes raw social media post data through cleaning and feature engineering in Python, then visualizes it in an interactive Power BI report. The dashboard answers four core questions:

- Which platform produces the highest average virality?
- Which content types and topics perform best?
- What's the overall viral rate, and how is sentiment distributed across posts?
- How do these patterns shift when filtered by platform?

## Key Insights

- **69.9%** of all posts in the dataset were classified as viral.
- **TikTok** has the highest average virality score (**8.1%**), narrowly ahead of X, YouTube Shorts, and Instagram (all ~6.8–6.9%).
- **Lifestyle** and **Politics** content generate the highest average virality among all topics, ahead of Education, Entertainment, Technology, and Sports.
- Content types (carousel, image, text, video) are fairly evenly distributed across platforms, suggesting format alone doesn't drive virality as much as topic and platform do.
- Sentiment is split almost evenly between Negative (20.75%), Positive (39.7%), and Neutral (39.55%), with no single sentiment dominating viral posts.

## Dashboard Features

- **KPI cards:** Total Posts, Viral Posts, Viral Rate %, Average Virality
- **Average Virality by Platform** — horizontal bar chart comparing TikTok, X, YouTube Shorts, Instagram
- **Average Virality by Topic** — horizontal bar chart across Lifestyle, Politics, Education, Entertainment, Technology, Sports
- **Distribution of Type of Content** — donut chart (carousel, image, text, video)
- **Distribution of Sentiment** — donut chart (Negative, Positive, Neutral)
- **Distribution of Virality** — donut chart (Viral vs Non-Viral)
- **Platform filter (slicer)** — cross-filters every visual on the page by Instagram or TikTok

## Repository Structure

```
social-media-performance-dashboard/
├── data/
│   └── social_media_posts.csv          # raw / cleaned dataset
├── notebooks/
│   └── data_preprocessing.ipynb        # cleaning, feature engineering (virality score, viral label, sentiment category)
├── dashboard/
│   └── social_media_dashboard.pbix     # Power BI report file
├── assets/
│   └── dashboard_preview.png           # screenshot used in this README
└── README.md
```

> Rename the files above to match what's actually in your folder before pushing.

## Tools & Tech Stack

- **Python** (Pandas, NumPy) — data cleaning and feature engineering in Jupyter Notebook
- **Power BI Desktop** — data modeling, DAX measures, and dashboard design
- **Power Query** — additional in-Power BI transformations 

## How to Use This Project

1. Clone the repo: `git clone https://github.com/<your-username>/social-media-performance-dashboard.git`
2. Open `notebooks/data_preprocessing.ipynb` to see how the raw data was cleaned and engineered.
3. Open `dashboard/social_media_dashboard.pbix` in Power BI Desktop to explore the live, interactive report.
4. (Optional) View the published, browser-based version here: **[add your Publish to Web / NovyPro link]**

## Possible Next Steps

- Add a time/date dimension to track virality trends over time
- Break down virality by audience demographics, if available
- Add a predictive element like a simple classifier estimating viral probability from content type, topic, and platform

## Author

**Tanishkka Jadhav** — B.Tech IT , Vishwakarma Institute of Technology

