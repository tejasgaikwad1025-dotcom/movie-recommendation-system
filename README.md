Movie Recommendation System Using Content-Based Filtering

1. Project Overview

This project implements a Content-Based Movie Recommendation System using Python and Machine Learning techniques.

The system recommends movies based on similarities in their plot overviews, genres, and original languages. It uses TF-IDF Vectorization to convert textual information into numerical features and Cosine Similarity to identify movies with similar characteristics.

The project also explores feature weighting to give greater importance to movie genres and compares different recommendation approaches.

2. Problem Statement

With thousands of movies available, finding movies similar to a user's interests can be challenging.

The objective of this project is to develop a recommendation system that analyzes movie metadata and suggests similar movies based on their content.

3. Dataset

## Dataset

This project uses the `mymoviedb.csv` dataset containing information about 9,827 movies and 9 columns.

The dataset includes:
- Movie titles
- Release dates
- Movie overviews
- Popularity scores
- Vote counts and average ratings
- Original languages
- Genres
- Poster URLs

**Dataset Source:** The dataset was obtained from TheiScale's YouTube project resources.

**Important:** The dataset is not included in this repository. Download `mymoviedb.csv` from the original source and place it inside the `data` folder before running the notebook.

4. Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

SciPy

Jupyter Notebook

5. Project Workflow

Data Loading and Exploration

Data Cleaning and Preprocessing

Exploratory Data Analysis (EDA)

Feature Selection and Content Preparation

TF-IDF Vectorization

Cosine Similarity Calculation

Content-Based Movie Recommendations

Weighted Feature Engineering

Model Comparison and Evaluation

6. Recommendation Techniques

TF-IDF Vectorization

TF-IDF (Term Frequency-Inverse Document Frequency) converts movie descriptions and other textual information into numerical feature vectors.

Cosine Similarity

Cosine Similarity measures the similarity between movie feature vectors. Movies with higher similarity scores are considered more closely related in the feature space.

Weighted Feature Model

Separate TF-IDF matrices were created for movie overviews, genres, and original languages.

Different weights were applied to these features to experiment with their influence on recommendations.

7. Model Evaluation

The recommendation system was tested using three sample movies:

The Batman

Encanto

Scream (1996)

The manually assessed Precision@5 results were:

Movie

Precision@5

The Batman

60%

Encanto

100%

Scream (1996)

80%

Average

80%

Note: These results are based on manually assigned relevance labels for three test movies. They represent an illustrative evaluation, not an independently validated measure of model accuracy.

8. Limitations

Recommendations depend on the quality and availability of movie metadata.

The system does not consider individual user viewing histories or preferences.

Cosine similarity measures feature similarity, which does not necessarily represent personal preference.

Feature weights were experimentally selected rather than systematically optimized.

Evaluation was performed on a small number of manually assessed examples.

9. Future Improvements

Incorporate additional features such as actors, directors, and keywords.

Implement Collaborative Filtering.

Develop a Hybrid Recommendation System.

Experiment with advanced NLP techniques and sentence embeddings.

Perform evaluation using larger relevance-labelled datasets.

Develop a web application for interactive recommendations.

10. How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

   ```bash
   pip install -r requirements.txt
   ```

3. Download `mymoviedb.csv` from the dataset source mentioned above.
4. Place the downloaded CSV file inside the project's `data` folder.
5. Open Jupyter Notebook and run `Movie_Recommendation_System.ipynb` from the `notebooks` folder.

11. Author

Tejas Gaikwad

BE Computer Engineering | Aspiring Data Scientist
