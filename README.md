# Movie Recommendation System

## Overview

This project implements a Content-Based Movie Recommendation System using Machine Learning techniques. It recommends movies similar to a selected movie by analyzing features such as genres, cast, crew, keywords, and movie descriptions.

## Features

- Content-based movie recommendations
- Data preprocessing and feature engineering
- Text vectorization using CountVectorizer/TF-IDF
- Similarity calculation using Cosine Similarity
- Simple and efficient recommendation engine

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- NLTK

## Dataset

The project uses the TMDB Movie Dataset, which includes movie metadata such as titles, genres, cast, crew, keywords, and overviews.

## Project Workflow

1. Load and preprocess the dataset.
2. Combine relevant movie features.
3. Convert text data into numerical vectors.
4. Compute similarity scores using Cosine Similarity.
5. Recommend movies based on user input.

## Project Structure

```
Movie-Recommendation-System/
│
├── Movie_Recommendation_System.ipynb
├── movies.csv
├── credits.csv
├── README.md
└── requirements.txt
```

## How to Run

1. Clone the repository.
2. Install the required libraries:

```bash
pip install pandas numpy scikit-learn nltk
```

3. Open `Movie_Recommendation_System.ipynb` in Jupyter Notebook.
4. Run all cells to generate movie recommendations.

## Future Improvements

- Hybrid recommendation system
- Web application deployment using Streamlit
- Integration with TMDB API
- Personalized user recommendations

## Author

**Akshay Vadla**

## License

This project is developed for educational and internship purposes.
