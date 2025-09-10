# 🎬 Movie Recommendation System with Collaborative Filtering (PyTorch)

## 📌 Overview
This project implements a **Movie Recommendation System** using **Collaborative Filtering** with **Matrix Factorization in PyTorch**.  
The model learns embeddings for users and movies to predict ratings and recommend movies.

Dataset: [MovieLens 100k](https://files.grouplens.org/datasets/movielens/ml-100k/)

---

## 🚀 Features
- Uses **PyTorch** for building and training the model
- Implements **Matrix Factorization** with embedding layers
- Trains on **MovieLens 100k dataset**
- Predicts user ratings for unseen movies
- Step-by-step Jupyter Notebook

---

## 🛠️ Tech Stack
- Python 3  
- PyTorch  
- Pandas  
- Scikit-learn  

---

## ⚙️ Setup & Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/mohammad-javaher/movie-recommendation-system-with-collaborative-filtering.git
   cd movie-recommendation-system-with-collaborative-filtering
   ````

2. Install dependencies:

   ```bash
   pip install torch pandas scikit-learn jupyter
   ```

3. Run the notebook:

   ```bash
   jupyter notebook Collaborative_Filtering.ipynb
   ```

---

## 📂 Project Structure

```
├── Collaborative_Filtering.ipynb   # Main notebook with implementation
├── README.md                       # Documentation
```

---

## 📊 Model Details

* **Embeddings**: Separate embeddings for users and movies
* **Loss Function**: Mean Squared Error (MSE)
* **Optimizer**: Adam
* **Training**: Runs on MovieLens 100k dataset with 80/20 train-test split

---

## 🔮 Possible Improvements

* Add evaluation metrics like RMSE
* Implement regularization / dropout
* Try Item-based and User-based CF for comparison
* Extend to **Neural Collaborative Filtering**
* Deploy as a simple web app (Flask/Streamlit)

---

## ✨ Author

**Mohammad Javaher**
[GitHub](https://github.com/mohammad-javaher) | [Website](https://mohammad-javaher.github.io/)

---

⭐ Don’t forget to star this repo if you find it useful!
