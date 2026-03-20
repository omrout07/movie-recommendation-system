The Movie Recommendation System is a Python-based application built with Streamlit and Pickle to provide movie recommendations. The system uses a pre-trained similarity matrix to find similar movies based on a given input movie or TV show title. It offers an interactive interface that allows users to select a movie, and the app will display a list of the most similar movies along with their movie posters, release date, genres, and overview.

This recommendation system is useful for discovering new movies based on your preferences or similar to movies you've already watched. The underlying recommendation logic is based on a cosine similarity algorithm which is computed on a pre-loaded similarity matrix.

Key Features:

Movie Selection: Users can select a movie or TV show from a dropdown list.

Recommendations: The system recommends 5 similar movies/TV shows based on the selected title.

Movie Posters: Each recommendation is displayed with a corresponding movie poster.

Movie Details: Along with the movie poster, the system shows the release date, genres, and a short overview of each recommended movie.

Real-Time Updates: The recommendations are generated dynamically as soon as the user selects a movie.

How It Works:

Input: The user selects a movie or TV show from a dropdown list.

Processing: The app looks up the similarity matrix and finds the movies with the highest similarity score to the selected title.

Output: A list of the top 5 similar movies is displayed along with their posters and movie details (release date, genres, and overview).