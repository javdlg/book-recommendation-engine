# Book Recommendation Engine

This project is a book recommendation system built using Python, Pandas, and Scikit-learn.

The engine takes a book title as input and returns a list of five similar books based on user ratings.

## How It Works

The recommendation logic is based on the **k-Nearest Neighbors (k-NN)** algorithm.

1. **Data Source**: The model uses the [Book-Crossings dataset](http.www2.informatik.uni-freiburg.de/~cziegler/BX/), which contains 1.1 million ratings of 270,000 books by 90,000 users.
2. **Preprocessing**: To ensure recommendation quality, the dataset is filtered to include only users with at least 200 ratings and books with at least 100 ratings.
3. **Modeling**: The data is structured into a user-item matrix where rows are books and columns are users. A k-NN model is then trained on this matrix to find the "distance" between books based on rating patterns.
4. **Recommendation**: When a book title is provided, the function `get_recommends()` finds its nearest neighbors in the model and returns them as recommendations.

## Usage

To run the project, you need Python and the following libraries:

* pandas
* numpy
* scipy
* scikit-learn

The main function to use is `get_recommends(book_title)`.
