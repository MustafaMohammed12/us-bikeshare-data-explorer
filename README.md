# Explore US Bikeshare Data 🚲

An interactive Python command-line tool for exploring bikeshare trip data from **Chicago, New York City, and Washington, DC**. Pick a city, optionally filter by month and day of week, and the program surfaces the busiest travel times, the most popular stations and routes, trip-duration stats, and rider demographics.

Built by **Mustafa Eweda** — Data Analyst working with SQL, Python, and Power BI.
🌐 [Portfolio](https://mustafa-eweda-portfolio-live.vercel.app) · 💼 [LinkedIn](https://www.linkedin.com/in/mustafamohammed14)

## What it answers

- **When do people ride most?** Most common month, day of week, and start hour
- **Where do people ride?** Most popular start station, end station, and start → end route
- **How long are trips?** Total and average trip duration
- **Who is riding?** User-type counts, plus gender and birth-year stats where the city provides them
- **Raw data** — page through the filtered dataset five rows at a time

## Key findings (Jan–Jun 2017, 300,000 trips per city)

| City | Busiest month | Busiest day | Peak hour | Most popular station | Avg. trip | Subscribers |
|---|---|---|---|---|---|---|
| Chicago | June | Tuesday | 5 PM | Streeter Dr & Grand Ave | 15.6 min | 79.6% |
| New York City | June | Wednesday | 5 PM | Pershing Square North | 15.0 min | 89.9% |
| Washington, DC | June | Wednesday | 8 AM | Columbus Circle / Union Station | 20.6 min | 73.6% |

Takeaways: demand peaks in **June** in all three cities; Chicago and New York peak at the **5 PM** evening rush, while Washington peaks at the **8 AM** morning commute; and subscribers dominate everywhere — most strongly in New York (89.9%).

## Tech stack

- **Python** — interactive CLI
- **pandas** — data loading, filtering, and aggregation
- **NumPy**

## Dataset

Each city file contains 300,000 trips from January to June 2017 with start/end time, trip duration, start/end station, and user type (Chicago and New York also include gender and birth year; Washington does not).

The CSV files (~35 MB each) are **not committed to this repository**. To run the project, place them in the same folder as `Bikeshare.py` with these exact names:

```text
chicago.csv
new_york_city.csv
washington.csv
```

## Project structure

```text
us-bikeshare-data-explorer/
├── Bikeshare.py       # the interactive analysis script
├── requirements.txt
├── .gitignore         # keeps the large CSV datasets out of git
└── README.md
```

## How to run

```bash
pip install -r requirements.txt
python Bikeshare.py
```

Then follow the prompts:

```text
Hello! Let's explore some US bikeshare data!
ENTER THE CITY: chicago
ENTER MONTH: march
ENTER DAY: friday
```

Use `all` for month or day to skip that filter. After each run you can restart with a new city/filter combination or exit.

## Author

**Mustafa Eweda** — B.Sc. in Computers and Information Technology, Egyptian E-Learning University (2020–2024).
