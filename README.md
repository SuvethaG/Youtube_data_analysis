# YouTube Channel Data Analysis — Tech With Tim

A data analysis project using the YouTube Data API, Python, and Pandas to extract, clean, transform, and analyze key metrics from a YouTube channel.


## Table of Contents

1) Objective
2) Project Overview
3) Tech Stack
4) Data Collection
5) Data Preparation
6) Exploratory Analysis
7) Visualizations
8) Key Insights
9) Summary

## 1) Objective

Analyze Tech With Tim’s complete video performance using the YouTube Data API to uncover factors influencing views, engagement, posting patterns, and overall audience behavior.
The insights help optimize content strategy and support channel growth.


## 2) Project Overview

This project extracts and analyzes all uploaded videos from the Tech With Tim YouTube channel.
Using the YouTube Data API, the analysis explores:
 * What type of content performs best
 * How video duration affects views & engagement
 * Posting trends across months and weekdays
 * Correlations between video metrics (likes, comments, views, duration)
 * Engagement patterns

## 3) Tech Stack
 * Python
 * YouTube Data API v3
 * Pandas & NumPy
 * Matplotlib & Seaborn
 * python-dotenv
 * isodate
 * Google API Client

## 4) Data Collection

The YouTube Data API is used to:
1) Fetch channel statistics
2) Retrieve all video IDs
3) Fetch detailed stats for every video
* Title
* Published date
* Duration
* Views
* Likes
* Comments

### API Key Hidden
The project loads the API key securely:
```
from dotenv import load_dotenv
import os

load_dotenv()
api_key = os.getenv("API_KEY")
youtube = build("youtube", "v3", developerKey=api_key)
```

The key is stored safely in .env, which is not uploaded to GitHub.


## 5) Data Preparation
After API extraction:
* Data is converted into a Pandas DataFrame
* Published dates converted to datetime
* Duration converted from ISO format into minutes
* Additional columns created:
   * Month
   * DayOfWeek
   * Engagement Rate (%)


## 6) Exploratory Analysis

The analysis includes:
* Top 10 most viewed videos
* Bottom 10 least viewed videos
* View distribution (violin plot)
* Upload frequency per month
* Average views by weekday
* Duration vs. Views
* Duration vs. Engagement Rate
* Correlation matrix of major metrics


## 7) Visualizations

Here are the key plots generated in the notebook:

#### Top 10 Performing Videos
Shows which topics & video types attract the most viewers.
#### Bottom 10 Videos
Helps identify low-interest content.
#### Distribution of Views
Shows how view counts vary across all uploads.
#### Videos Uploaded per Month
Shows the channel’s posting frequency.
#### Average Views by Day of Week
Identifies best days to upload.
#### Scatter: Duration vs Views
Examines whether longer videos perform better.
#### Scatter: Duration vs Engagement Rate
Studies if shorter videos get more interaction.
#### Correlation Matrix
Shows relationships between:
 * Duration
 * Views
 * Likes
 * Comments
 * Engagement

## 8) Key Insights
#### 1. Longer videos do NOT guarantee higher views
There is no strong correlation between video duration and performance.
#### 2. Shorter videos often show higher engagement
They get more likes/comments relative to views.
#### 3. Content topic matters far more than length
High-performance videos are topic-driven.
#### 4. Engagement varies widely
Some topics trigger strong interaction, while others do not.
#### 5. Posting trends
Certain months and weekdays perform better, indicating optimal upload timings.

## 9) Summary
* Content type & relevance drive performance—not duration.
* Short, sharp videos tend to engage users more.
* Posting strategies can be optimized using monthly/weekday trends.
* Engagement rate analysis reveals which video categories connect best with the audience.
* This analysis provides practical insights the channel can use to plan future uploads.
