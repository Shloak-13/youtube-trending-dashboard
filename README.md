# YouTube Trending Videos — Power BI Dashboard

This dashboard analyzes US YouTube trending video data (2017-2018, ~40,000 rows) to uncover patterns in viewership, engagement, channel performance, and trending velocity across categories.

## Key Findings

- Music dominates average views, significantly ahead of all other categories
- Friday records the highest trending video volume by day of week
- Shows category takes the longest to trend on average
- Nonprofits & Activism leads in average comment count despite lower view counts
- Strong negative correlation between avg views and engagement rate — mega-channels have lower engagement rates

## Skills Demonstrated
- Data modeling in Power BI (relationships, calculated columns)
- DAX measures: Avg Views, Avg Engagement Rate, Avg Days to Trend, Top Category, Min Days to Trend
- Power Query data transformation and column type management
- Multi-page dashboard design with cross-visual consistency
- Visual-level Top N filtering and aggregation customization
- Deriving time intelligence features (Day of Week) from date columns

## Dashboard Pages

### 1. Overview

Four KPI cards (Avg Views, Avg Engagement Rate, Avg Days to Trend, and Top Category) summarize the dataset at a glance, backed by a bar chart of average views by category and a line chart tracking trending video volume over time.

![Overview page](screenshots/page1-overview.png)

### 2. Channel Performance

Ranks the top 10 channels by trending video count and by average views, and plots average engagement rate against average views per channel to surface how reach and engagement relate across the channel landscape.

![Channel Performance page](screenshots/page2-channels.png)

### 3. Category Deep Dive

Breaks down average days-to-trend, average likes vs. average views, and average comment count by category, highlighting which categories trend fastest and which drive the deepest audience engagement.

![Category Deep Dive page](screenshots/page3-categories.png)

### 4. Trending Velocity

Examines trending volume by day of week and identifies the fastest-trending videos by minimum days-to-trend, revealing weekly patterns in when content breaks out.

![Trending Velocity page](screenshots/page4-velocity.png)

## Tools Used

- Power BI Desktop
- DAX
- Power Query

## Data Source

[Kaggle — YouTube Trending Videos dataset (US)](https://www.kaggle.com/datasets/datasnaek/youtube-new)

## Author

**Shloak Shetty**
[contra.com/shloak_shetty_q3u3uu9t](https://contra.com/shloak_shetty_q3u3uu9t) · [github.com/Shloak-13](https://github.com/Shloak-13)
