# Movie Data Analysis (Wikipedia JSON Datasets)

## Project Description

This project focuses on analyzing movie data collected from multiple Wikipedia JSON files.  
The goal is to merge datasets (from different years), clean them, and perform exploratory data analysis (EDA).

The following libraries were used:
- NumPy
- Pandas
- Matplotlib
- Seaborn

## Data

The datasets contain information about movies:

- title — movie title  
- year — release year  
- cast — actors  
- genres — genres  
- href — link to the Wikipedia page  
- extract — short description  
- thumbnail — poster  
- thumbnail_width / thumbnail_height — image dimensions  

## Main Workflow Steps

1. Loading multiple JSON files  
2. Merging data into a single DataFrame  
3. Cleaning and handling missing values  
4. Exploding lists (cast, genres)  
5. Analysis:
   - number of movies by year  
   - most popular genres  
   - most frequent actors  
6. Visualization using Matplotlib and Seaborn  

## Conclusions

The project helps reveal trends in the film industry:
- how genres have changed over time  
- which actors appear most frequently  
- how the number of movies is distributed by year  

## 🧠 Author
Educational data analysis project
