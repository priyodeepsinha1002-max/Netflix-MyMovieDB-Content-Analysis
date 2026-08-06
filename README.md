# Netflix & MyMovieDB Content Analysis

An Exploratory Data Analysis using Python to clean, restructure, and categorize a large movie database dataset. This project focuses on managing multi-value attributes (Genres) and engineered vote-based categorization.

## 📊 Objective
To parse raw movie data, restructure data structures (exploding genres), engineer new categorization features (Vote Category), and visualize trends in popularity, genre frequency, and release volume over time.

## 🛠️ Tech Stack
*   **Language:** Python
*   **Libraries:** Pandas (Data cleaning, restructuring, feature engineering), NumPy (NaN handling), Seaborn & Matplotlib (Visualization logic).

## 📂 Datasets Included
*   `mymoviedb.csv`: Dataset containing movie titles, release dates, popularity metrics, vote counts, vote averages, and combined genre strings. *Required engine='python' for import.*

## ✨ Critical Analysis Steps
1.  **Data Cleaning:** Handled missing values (`NaN`) programmatically. Cleaned `Release_Date` by replacing placeholder '0's and converting to numeric Year format. Programmatically converted Vote features to numeric. Dropped metadata columns (`Overview`, `Poster_Url`).
2.  **Feature Engineering (Categorization):** Defined a function (`categorise_col`) to apply custom `pd.cut` bins on `Vote_Average`, categorizing movies into 'below\_avg', 'average', and 'above\_average' segments based on percentile boundaries.
3.  **Multi-Value Attribute Handling (Genre):** Applied `str.split` programmatic logic to convert the comma-separated Genre string into lists, followed by the Pandas `.explode()` method to create unique rows per movie/genre combination.
4.  **Visual Analytics:** Used Seaborn `catplot` (`count`) to visualize most frequent genres and Vote Categories. Created histograms to visualize release date volume. Identified outliers (Max/Min Popularity).

## 🚀 Key Insights from Data
*   **Genre Frequency:** The visualization confirms **Drama**, **Comedy**, and **Thriller** are the most frequent genres produced in this dataset.
*   **Release Volume Trend:** Histogram shows an exponential increase in the number of movies released per year starting from the late 1990s, peaking programmatically around 2020.
*   **Content Quality (Votes):** The distribution of the engineered `Vote_Category` reveals the largest volume of movies falls into the **Average** quality segment based on user ratings.
*   **Genre Isolation:** By restructuring the data (explode), it was programmaticly confirmed that the most 'frequent genre of movie released' matches the top descriptive statistics (Drama).
