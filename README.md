# Movie Recommender System

## Overview

This project implements various recommendation algorithms to predict movie ratings and provide personalized movie recommendations. The project uses the MovieLens 100k dataset and explores different approaches including baseline models and collaborative filtering techniques.

## Dataset

The project uses the MovieLens 100k dataset, which contains:
- **Ratings**: User-movie ratings from the `u1.base` file
- **Movies**: Movie metadata from the `u.item` file including titles, release dates, and genres
- **Users**: 943 users
- **Movies**: 1,682 movies (after filtering)
- **Ratings**: 73,131 ratings

### Data Processing

The system performs several preprocessing steps:
1. **Data Cleaning**: Removes unknown movies from the dataset
2. **Feature Engineering**: Extracts release years from movie titles
3. **Data Merging**: Combines movie metadata with ratings data
4. **Train/Test Split**: Splits data into training (80%), validation (16%), and test (4%) sets

## Models Implemented

### 1. Baseline Models

#### Per-User Average
- **Approach**: Predicts ratings based on each user's historical average rating
- **RMSE**: 1.3915

#### Per-Movie Average  
- **Approach**: Predicts ratings based on each movie's average rating across all users
- **RMSE**: 1.0259

### 2. Collaborative Filtering

#### Item-Item Collaborative Filtering
- **Approach**: Uses cosine similarity between movies to make recommendations
- **RMSE**: 0.9777

### 3. Description Embedding DNN
- **Approach**: Uses a deep neural network to learn movie embeddings from descriptions and predict ratings
- **RMSE**: 0.9850

### 4. Hybrid System 
- **Approach**: Combines collaborative filtering with Description Embedding DNN to predict ratings
- **RMSE**: 0.9472


### Model Performance Comparison

| Model | RMSE |
|-------|------|
| Per-User Average | 1.3915 |
| Per-Movie Average | 1.0259 |
| Item-Item CF | 0.9777 |
| Description Embedding DNN |0.9850 | 
| Hybrid System | 0.9472 |

## Data Visualization

The project includes several visualizations:

1. **Movie Release Distribution**: Shows the number of movies released each year
2. **Rating Distribution**: Displays the frequency of each rating (1-5 stars)
3. **User-Movie Matrix**: Sparse matrix visualization showing the rating patterns

## Project Structure

```
RecommenderSystem/
├── README.md                 # This file
├── Recommender.ipynb        # Main Jupyter notebook with implementation
├── flake.nix               # Nix development environment
└── .envrc                  # Environment configuration
```

## Dependencies

The project requires the following Python libraries:
- `pandas` - Data manipulation and analysis
- `numpy` - Numerical computing
- `matplotlib` - Data visualization
- `scikit-learn` - Machine learning utilities
- `random` - Random number generation

## Usage

1. **Setup Environment**: 
   ```
   pip install pandas numpy matplotlib scikit-learn
   ```

2. **Data Loading**: The notebook automatically downloads data from:
   - Ratings: `http://files.grouplens.org/datasets/movielens/ml-100k/u1.base`
   - Movies: `http://files.grouplens.org/datasets/movielens/ml-100k/u.item`

