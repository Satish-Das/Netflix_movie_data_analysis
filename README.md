# Netflix Movie Data Analysis 🎬

A data analysis project exploring Netflix movie trends, genres, ratings, and release patterns using Python and data visualization.

## 📊 Project Overview

This project analyzes a dataset of 9,827 Netflix movies to discover insights about content distribution, popularity trends, and audience preferences using exploratory data analysis and visualizations.

## 🎯 Analysis Questions

1. **Most Popular Genres**: What are the most frequent movie genres?
2. **Rating Distribution**: How are movies distributed across rating categories?
3. **Highest Popularity Movie**: Which movie has the highest popularity score?
4. **Lowest Popularity Movie**: Which movie has the lowest popularity score?
5. **Peak Release Year**: Which year had the most movie releases?

## 📁 Project Structure

```
Netflix_movie_data_analysis/
├── README.md                           # Project documentation
├── Netflix_movie_data_analysis.ipynb   # Main analysis notebook
├── mymoviedb.csv                      # Dataset (9,827 movies)
├── requirements.txt                   # Python dependencies
```

## 📈 Dataset

- **File**: `mymoviedb.csv`
- **Size**: 9,827 movies
- **Columns**: Title, Genre, Release_Date, Popularity, Vote_Average, Vote_Count

## 🛠️ Technologies

- **Python**: pandas, numpy, matplotlib, seaborn
- **Environment**: Jupyter Notebook

## 📊 Key Results

### Genre Analysis
- **Drama** is the most popular genre (14%+ of content)
- **Comedy** and **Action** are the next most frequent genres

### Rating Distribution  
- **25.5%** of movies are rated as "popular"
- Ratings are well-balanced across all categories

### Top Performer
- **Spider-Man: No Way Home** (Action, Adventure, Sci-Fi genres)

### Release Trends
- **2020** was the peak year for movie releases

## 🚀 How to Run

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Open the notebook:
```bash
jupyter notebook Netflix_movie_data_analysis.ipynb
```

3. Run all cells to see the analysis

## 📋 Notebook Sections

1. **Import Libraries** - Load required packages
2. **Load Data** - Import the CSV dataset
3. **Explore Dataset** - Basic data examination
4. **Data Cleaning** - Process and clean the data
5. **Analysis & Visualization** - Answer questions with charts
6. **Key Findings** - Summary of results