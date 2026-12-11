# Football Match Dynamics: Visual Analytics of Tracking Data

MSc Data Science and Analytics dissertation, Cardiff University (2026, grade 72%).

## What I did

I used positional tracking data from three international matches to measure how teams keep their shape, then built a dashboard to compare them.

- Matches: Netherlands v Senegal, France v Argentina, Germany v Spain
- 15 tracked players per team, about 103 minutes of tracking for Netherlands v Senegal
- 5 team-shape metrics calculated frame by frame: width, depth, compactness, centroid and convex hull area, smoothed with a rolling average

## Key findings

- The Netherlands played widest, averaging 53.78 m, against Spain's 49.28 m (a 4.5 m gap)
- Spain covered the most space, with an average convex hull area of 1,253 m², about 16% more than Argentina (1,082 m²)
- Spain also had the greatest average depth (41.44 m), and Argentina the smallest (37.59 m)

## The dashboard

- Filters for match, metric, half and team
- KPI cards for players tracked, tracked time and average speed
- Automatic insights that describe each chart in plain text
- Pitch view showing the team centroid and convex hull
- CSV download of metric summaries

![Dashboard home](dashboard_home.png)

![Pitch view](Pitch%20Visualisation.png)

![Cross-match comparison](Cross-Match%20Comparison.png)

## Tools

Python, pandas, NumPy, SciPy, Plotly, Streamlit

## Run it

```
pip install -r requirements.txt
streamlit run app.py
```

The tracking data files aren't included in this repo.

## Dissertation

*A Visual Analytics Approach for Analysing Football Match Dynamics Using Positional Tracking Data*
[Read the full dissertation (PDF)](MAT099-25011002-Dissertation.pdf)

## Author

Nischitha Raveendra
MSc Data Science and Analytics, Cardiff University
