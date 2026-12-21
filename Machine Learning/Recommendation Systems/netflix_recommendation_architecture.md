
# Netflix Recommendation System – AI Architecture

## 1. What is a Recommendation System?

A recommendation system is an AI/ML system that predicts what products, movies, services, or content a user is likely to prefer.

Examples:

- Netflix recommends movies and TV shows.
- Amazon recommends products.
- YouTube recommends videos.
- Spotify recommends music.

The goal is to personalize recommendations based on user behavior, preferences, and contextual information.

---

## 2. How Does Netflix Recommend Movies?

Netflix uses recommendation algorithms to personalize the content displayed to each user.

It considers signals such as:

- Movies watched.
- Search history.
- Viewing duration.
- Ratings and feedback.
- Genres preferred.
- Actors and directors.
- Time and device context.
- Similar users' viewing behavior.

### Example

Suppose User A watches:

- Action movies.
- Science fiction.
- Superhero movies.

User B watches:

- Romantic movies.
- Comedy.
- Drama.

The recommendation system learns their preferences and recommends different content.

Even if both users open Netflix, they may see completely different recommendations.

---

## 3. High-Level Netflix Recommendation Architecture

A conceptual architecture:

```text
                USER
                  |
                  v
          Netflix Application
                  |
                  v
             API Gateway
                  |
                  v
        Recommendation Service
                  |
          +-------+-------+
          |               |
          v               v
    User Profile     Content Catalog
          |               |
          v               v
    User Features    Movie Features
          |               |
          +-------+-------+
                  |
                  v
          Candidate Generation
                  |
                  v
          Ranking ML Model
                  |
                  v
          Business Rules
                  |
                  v
          Personalized Results
                  |
                  v
             USER
```

This is a simplified interview architecture, not a representation of Netflix's proprietary internal implementation.

---

## 4. Recommendation System Components

### 4.1 User Profile

Stores information about user preferences and interactions.

Example:

```json
{
  "user_id": "U101",
  "preferred_genres": [
    "Action",
    "Sci-Fi"
  ],
  "watched_movies": [
    "Movie A",
    "Movie B"
  ],
  "average_watch_duration": 85,
  "preferred_language": "English"
}
```

### 4.2 Content Catalog

Contains movie and TV show metadata.

Example:

```json
{
  "movie_id": "M101",
  "title": "Interstellar",
  "genres": [
    "Sci-Fi",
    "Adventure"
  ],
  "actors": [
    "Actor A"
  ],
  "release_year": 2014,
  "language": "English"
}
```

### 4.3 User Features

Features represent user behavior and preferences.

Examples:

- Number of movies watched.
- Favorite genres.
- Average viewing duration.
- Frequency of watching content.
- Recently watched movies.

### 4.4 Movie Features

Features describe the content.

Examples:

- Genre.
- Actors.
- Director.
- Release year.
- Language.
- Movie description.
- Popularity.

---

# 5. Recommendation Algorithms

There are three important approaches.

## 5.1 Collaborative Filtering

Collaborative filtering recommends content based on the behavior of similar users.

The basic idea:

Users with similar viewing behavior may like similar movies.

### Example

| User | Movie A | Movie B | Movie C |
|---|---|---|---|
| User 1 | Watched | Watched | Not watched |
| User 2 | Watched | Watched | Watched |
| User 3 | Not watched | Not watched | Watched |

User 1 and User 2 have similar viewing patterns.

Therefore, Movie C could be recommended to User 1.

### Types

1. User-based collaborative filtering.
2. Item-based collaborative filtering.
3. Matrix factorization.

### Advantages

- Discovers hidden user preferences.
- Does not require detailed movie descriptions.
- Can recommend unexpected content.

### Disadvantages

- Cold-start problem.
- Sparse interaction data.
- Computational complexity at large scale.

---

## 5.2 Content-Based Filtering

Content-based filtering recommends movies based on their characteristics and the user's previous preferences.

### Example

User watches:

- Interstellar.
- The Martian.
- Inception.

These movies have similar characteristics:

- Science fiction.
- Space or futuristic themes.
- Adventure.

The system recommends another movie with similar content features.

### How it works

1. Extract movie metadata.
2. Convert metadata into numerical features.
3. Build a user preference profile.
4. Compare user preferences with movie features.
5. Recommend similar movies.

### Example

Movie A:

```text
Genre: Sci-Fi
Director: Christopher Nolan
Language: English
```

Movie B:

```text
Genre: Sci-Fi
Director: Christopher Nolan
Language: English
```

These movies have similar content characteristics.

### Advantages

- Does not require behavior from other users.
- Can recommend newly added content if metadata is available.
- Recommendations are easier to explain.

### Disadvantages

- Can become repetitive.
- Limited ability to discover unexpected preferences.
- Depends on content metadata quality.

---

## 5.3 Hybrid Recommendation System

A hybrid recommendation system combines collaborative filtering and content-based filtering.

Example:

```text
             USER DATA
                 |
        +--------+--------+
        |                 |
        v                 v
 Collaborative       Content-Based
  Filtering           Filtering
        |                 |
        v                 v
 User Similarity     Movie Similarity
        |                 |
        +--------+--------+
                 |
                 v
          Hybrid Model
                 |
                 v
        Ranking Algorithm
                 |
                 v
        Final Recommendations
```

### Why use a hybrid system?

Collaborative filtering identifies patterns from similar users.

Content-based filtering identifies similarities between movies.

Combining both improves recommendation coverage and helps address some cold-start problems.

---

# 6. What Are Embeddings in Recommendation Systems?

Embeddings convert users and movies into numerical vectors.

These vectors represent semantic or behavioral characteristics.

Example:

```text
Movie A = [0.2, 0.5, 0.8, 0.1]

Movie B = [0.3, 0.6, 0.7, 0.2]

Movie C = [0.9, 0.1, 0.2, 0.8]
```

Movie A and Movie B have similar vectors.

Movie C is less similar.

The system can use vector similarity to identify relevant content.

### Cosine Similarity

Cosine similarity measures the angle between two vectors.

Formula:

cosine_similarity(A, B) =
(A . B) / (||A|| * ||B||)

The result is commonly between -1 and 1.

- 1: Same direction.
- 0: Orthogonal vectors.
- -1: Opposite directions.

### Example

If Movie A and Movie B have cosine similarity of 0.95, they are highly similar in the embedding space.

---

# 7. Candidate Generation vs Ranking

These are two important stages in large-scale recommendation systems.

## Candidate Generation

Candidate generation identifies a smaller set of potentially relevant movies from a very large catalog.

Example:

Netflix has 10,000 movies.

Candidate generation selects 500 potentially relevant movies.

Possible techniques:

- Collaborative filtering.
- Content-based filtering.
- Embedding similarity.
- Popularity-based retrieval.
- Recent user activity.

## Ranking

Ranking determines the order of the selected candidates.

Example:

From 500 candidates, the ranking model selects the top 20.

Ranking features could include:

- User preferences.
- Genre similarity.
- Watch history.
- Movie popularity.
- Predicted engagement.
- Recency.

### Architecture

```text
       10,000 MOVIES
              |
              v
      Candidate Generation
              |
              v
        500 CANDIDATES
              |
              v
         Ranking Model
              |
              v
         Top 20 Movies
              |
              v
         USER INTERFACE
```

Important interview statement:

Candidate generation focuses on retrieving potentially relevant items efficiently, while ranking focuses on ordering those candidates based on predicted relevance.

---

# 8. Machine Learning Models Used

Possible models for recommendation systems:

| Model | Purpose |
|---|---|
| Logistic Regression | Predict probability of interaction |
| Random Forest | Predict user preferences |
| Gradient Boosting | Ranking and engagement prediction |
| Neural Networks | Learn complex user-item relationships |
| Matrix Factorization | Learn latent user and item factors |
| Two-Tower Model | Retrieve relevant candidates |
| Deep Learning Ranking | Rank candidate content |
| Transformers | Model sequential user behavior |

### Two-Tower Model

A two-tower model has two neural networks:

1. User tower.
2. Item tower.

```text
       USER DATA          MOVIE DATA
           |                  |
           v                  v
       User Tower          Item Tower
           |                  |
           v                  v
       User Vector         Movie Vector
           |                  |
           +--------+---------+
                    |
                    v
              Similarity
                    |
                    v
           Recommendation Score
```

The user tower creates a user embedding.

The item tower creates a movie embedding.

The system compares these embeddings to retrieve relevant movies.

---

# 9. Real-Time Recommendation Architecture

Imagine a user watches a movie.

The system should capture this interaction and use it to improve future recommendations.

### Architecture

```text
             USER
               |
               v
          Watch Movie
               |
               v
         Event Service
               |
               v
             Kafka
               |
       +-------+-------+
       |               |
       v               v
  User History     Analytics
       |
       v
 Feature Engineering
       |
       v
 Feature Store
       |
       v
 ML Recommendation Model
       |
       v
 Updated Recommendations
```

### Step-by-step execution

1. User watches a movie.
2. Application generates a viewing event.
3. Event is published to Kafka.
4. Consumer processes the event.
5. User viewing history is updated.
6. Features are updated.
7. Recommendation model uses updated features.
8. Future recommendation requests use the latest available features.

Note: A real production system may update features and recommendations asynchronously rather than retraining a model for every viewing event.

---

# 10. What Is a Feature Store?

A feature store manages features used by machine learning models.

It generally supports:

- Offline feature storage.
- Online feature retrieval.
- Feature consistency.
- Feature reuse.
- Feature versioning.

### Example

User features:

```json
{
  "user_id": "U101",
  "action_watch_count": 25,
  "comedy_watch_count": 10,
  "average_watch_duration": 85
}
```

Movie features:

```json
{
  "movie_id": "M101",
  "genre": "Action",
  "popularity_score": 0.85
}
```

The recommendation model consumes these features to calculate recommendations.

---

# 11. How Do You Handle Cold Start?

Cold start happens when the system does not have enough historical information.

There are two major scenarios.

### New User

The system does not know the user's preferences.

Solutions:

- Ask the user to select preferred genres.
- Recommend popular movies.
- Use demographic or contextual features where appropriate and permitted.
- Use onboarding interactions.

### New Movie

The system does not have enough viewing history for the movie.

Solutions:

- Use movie metadata.
- Use content-based filtering.
- Generate embeddings from movie descriptions.
- Use genre, actors, director, and language.

Hybrid recommendation systems help address both problems.

---

# 12. How Do You Evaluate a Recommendation System?

Important evaluation metrics:

| Metric | Meaning |
|---|---|
| Precision@K | Relevant recommendations among top K |
| Recall@K | Relevant items retrieved among top K |
| NDCG | Measures ranking quality |
| MAP | Mean Average Precision |
| CTR | Click-through rate |
| Conversion Rate | Percentage of users completing an action |
| Watch Time | Total viewing duration |
| Coverage | Variety of items recommended |

### Precision@K

Precision@K measures the proportion of recommended items in the top K that are relevant.

Example:

System recommends 10 movies.

User finds 7 relevant.

Precision@10 = 7/10 = 0.70.

### Recall@K

Recall@K measures the proportion of all relevant items retrieved in the top K.

Example:

User has 20 relevant movies.

System recommends 10, of which 7 are relevant.

Recall@10 = 7/20 = 0.35.

### NDCG

Normalized Discounted Cumulative Gain evaluates ranking quality while giving more importance to relevant items appearing near the top.

### A/B Testing

Compare two recommendation approaches using separate user groups.

Measure:

- Watch time.
- Engagement.
- Click-through rate.
- User satisfaction.
- Retention.

Important: Higher click-through rate does not necessarily mean better long-term user satisfaction.

---

# 13. How Would You Design a Netflix-Like Recommendation System?

### Interview Question

Design a scalable recommendation system for millions of users and thousands of movies.

### Step 1: Functional Requirements

1. Users should receive personalized recommendations.
2. Users should be able to search movies.
3. The system should capture viewing behavior.
4. Recommendations should improve with user interactions.
5. Users should be able to provide feedback.
6. The system should support different devices.

### Step 2: Non-Functional Requirements

1. High availability.
2. Low latency.
3. Scalability.
4. Fault tolerance.
5. Data privacy.
6. Observability.
7. Consistent user experience.

### Step 3: High-Level Architecture

```text
                 USERS
                   |
                   v
              API Gateway
                   |
          +--------+--------+
          |                 |
          v                 v
    User Service       Movie Service
          |                 |
          v                 v
      User DB            Movie DB
          |                 |
          +--------+--------+
                   |
                   v
        Recommendation Service
                   |
          +--------+--------+
          |                 |
          v                 v
     Feature Store     Vector Database
          |                 |
          +--------+--------+
                   |
                   v
          Candidate Generation
                   |
                   v
             Ranking Model
                   |
                   v
          Recommendation Cache
                   |
                   v
             User Response
```

### Step 4: Data Pipeline

```text
User Interactions
       |
       v
     Kafka
       |
       v
Stream Processing
       |
       v
Feature Engineering
       |
       v
Feature Store
       |
       v
Model Training
       |
       v
Model Registry
       |
       v
Model Deployment
```

### Step 5: Database Design

User table:

```sql
CREATE TABLE users (
    user_id VARCHAR(50) PRIMARY KEY,
    username VARCHAR(100),
    created_at TIMESTAMP
);
```

Movie table:

```sql
CREATE TABLE movies (
    movie_id VARCHAR(50) PRIMARY KEY,
    title VARCHAR(255),
    genre VARCHAR(100),
    release_year INT
);
```

Viewing history:

```sql
CREATE TABLE viewing_history (
    event_id VARCHAR(100) PRIMARY KEY,
    user_id VARCHAR(50),
    movie_id VARCHAR(50),
    watch_duration INT,
    watched_at TIMESTAMP
);
```

Recommendations:

```sql
CREATE TABLE recommendations (
    user_id VARCHAR(50),
    movie_id VARCHAR(50),
    recommendation_score FLOAT,
    generated_at TIMESTAMP
);
```

### Step 6: Scalability

- Use Kafka for asynchronous event processing.
- Use distributed stream processing.
- Use caching for frequently requested recommendations.
- Use horizontal scaling for recommendation services.
- Use batch processing for model training.
- Use online inference for real-time predictions.
- Use vector indexes for efficient similarity search.

### Step 7: Reliability

- Retry failed downstream requests.
- Configure timeouts.
- Use circuit breakers.
- Implement idempotent event processing.
- Use dead-letter queues.
- Monitor model performance.
- Provide popular-content fallback recommendations.

---

# 14. How Can Generative AI Improve Recommendation Systems?

Traditional recommendation systems primarily use machine learning models to predict user preferences.

Generative AI can add conversational and semantic capabilities.

### Example

User asks:

"I want a science fiction movie similar to Interstellar, but with less violence."

A conversational recommendation system can:

1. Understand the natural-language request.
2. Extract preferences.
3. Search the movie catalog.
4. Retrieve semantically similar movies.
5. Apply constraints.
6. Rank the results.
7. Explain the recommendations.

### Architecture

```text
              USER
                |
                v
         Chat Application
                |
                v
              LLM
                |
                v
       Intent Identification
                |
                v
       Preference Extraction
                |
                v
       Movie Search Service
                |
          +-----+------+
          |            |
          v            v
      Vector DB     Movie DB
          |            |
          +-----+------+
                |
                v
          Ranking Model
                |
                v
       Personalized Results
                |
                v
          LLM Response
                |
                v
              USER
```

### Technologies

| Component | Technology |
|---|---|
| Backend | Python / FastAPI |
| Event streaming | Kafka |
| ML | PyTorch / Scikit-learn |
| Embeddings | Sentence Transformers |
| Vector database | Milvus / FAISS |
| LLM | GPT models |
| Cache | Redis |
| Database | PostgreSQL |
| Monitoring | Prometheus / Grafana |

Important:

LLMs can improve conversational discovery and explanations, but a traditional recommendation model is often better suited to large-scale candidate retrieval and ranking.

---

# 15. Senior AI Architecture Interview Questions and Answers

## Q1. How does Netflix recommend movies?

Netflix-style recommendation systems combine user viewing history, movie metadata, user preferences, collaborative filtering, content-based filtering, and machine learning ranking models.

The system generates candidate movies, ranks them, and presents personalized recommendations.

## Q2. What is collaborative filtering?

Collaborative filtering recommends items based on similarities in user behavior.

If two users have similar viewing histories, the system can recommend movies watched by one user to the other.

## Q3. What is content-based filtering?

Content-based filtering recommends items based on item characteristics and the user's previously expressed preferences.

For example, if a user watches science fiction movies, the system recommends movies with similar characteristics.

## Q4. What is a hybrid recommendation system?

It combines collaborative filtering and content-based filtering to improve recommendation quality and address limitations of individual approaches.

## Q5. What is the cold-start problem?

It occurs when there is insufficient historical data for a new user or a new item.

Solutions include onboarding preferences, popular-content recommendations, content metadata, and hybrid approaches.

## Q6. What is the difference between candidate generation and ranking?

Candidate generation retrieves potentially relevant items from a large catalog.

Ranking evaluates those candidates and sorts them based on predicted relevance.

## Q7. What are embeddings?

Embeddings are numerical vector representations of users, items, or content.

They allow machine learning systems to calculate similarities and retrieve relevant items.

## Q8. Why use vector databases?

Vector databases efficiently store and retrieve embeddings using similarity search.

They are useful for semantic content retrieval and similarity-based recommendations.

## Q9. What is a two-tower model?

A two-tower model uses separate neural networks to create user and item embeddings.

The system compares the vectors to identify relevant items.

## Q10. How would you implement real-time recommendations?

Capture user interactions as events, publish them to Kafka, process events using stream processing, update user features, and make updated features available to the recommendation service.

## Q11. Why use Kafka?

Kafka provides scalable asynchronous event streaming.

It decouples user activity collection from feature processing and downstream analytics.

## Q12. What is a feature store?

A feature store manages reusable machine learning features and supports online and offline feature access.

## Q13. How do you evaluate recommendation quality?

Use Precision@K, Recall@K, NDCG, MAP, CTR, watch time, and A/B testing.

## Q14. How do you prevent repetitive recommendations?

Use diversity constraints, recommendation quotas, content exploration, category balancing, and reranking.

## Q15. How do you scale recommendations to millions of users?

Use distributed event processing, precomputed recommendations, caching, horizontal scaling, efficient candidate retrieval, and distributed model serving.

## Q16. How do you handle a new movie?

Use content metadata and embeddings to generate initial recommendations without depending on historical viewing interactions.

## Q17. How do you handle a new user?

Use onboarding preferences, popular content, contextual information, and initial user interactions.

## Q18. How would you incorporate LLMs into Netflix recommendations?

Use an LLM to understand natural-language preferences, translate requests into structured search criteria, retrieve candidates from a catalog, and explain recommendations.

Use specialized recommendation models for candidate generation and ranking.

## Q19. What is reranking?

Reranking takes an initial set of candidates and adjusts their order based on additional signals such as diversity, user preferences, freshness, and business constraints.

## Q20. How do you monitor a recommendation system in production?

Monitor:

- API latency.
- Error rates.
- Throughput.
- Model inference latency.
- Feature freshness.
- Recommendation diversity.
- Precision and Recall.
- Data drift.
- Model performance degradation.
- User engagement.

---

# 16. Important Interview Terminology

| Term | Explanation |
|---|---|
| Recommendation Engine | System that suggests relevant items |
| Collaborative Filtering | Uses similar user behavior |
| Content-Based Filtering | Uses item characteristics |
| Hybrid Model | Combines recommendation approaches |
| Embeddings | Numerical vector representations |
| Cosine Similarity | Measures vector similarity |
| Candidate Generation | Retrieves potential recommendations |
| Ranking | Orders recommendation candidates |
| Reranking | Adjusts ranking using additional constraints |
| Feature Engineering | Creates model input features |
| Feature Store | Manages ML features |
| Cold Start | Insufficient historical information |
| Matrix Factorization | Learns latent user-item factors |
| Two-Tower Model | Generates user and item embeddings |
| Precision@K | Relevant items in top K |
| Recall@K | Relevant items retrieved out of all relevant items |
| NDCG | Evaluates ranking quality |
| A/B Testing | Compares alternative approaches |
| Model Drift | Changes in data or model performance |

---

# 17. How to Explain Netflix Architecture in an Interview

A concise senior-level answer:

"Netflix-style recommendation systems use a hybrid recommendation architecture combining collaborative filtering, content-based filtering, and machine learning ranking models.

First, user interactions such as viewing history, watch duration, searches, and feedback are captured as events. Kafka can be used to stream these events into downstream processing pipelines.

The feature engineering pipeline updates user and item features, which are made available through a feature store.

When a user requests recommendations, the recommendation service retrieves candidates using collaborative filtering, content similarity, and embedding-based retrieval.

A ranking model then scores these candidates based on user preferences, content attributes, and contextual signals.

Finally, the system applies business constraints and diversity rules, caches results where appropriate, and returns personalized recommendations.

For scalability, I would use distributed processing, horizontally scalable inference services, caching, and asynchronous event-driven architecture.

I would monitor latency, model quality, data drift, engagement, and recommendation diversity.

I would also consider LLM integration for conversational movie discovery, while keeping specialized recommendation models responsible for large-scale retrieval and ranking."

---

# 18. Key Takeaways

1. Collaborative filtering uses similar users' behavior.
2. Content-based filtering uses movie characteristics.
3. Hybrid systems combine both approaches.
4. Embeddings represent users and movies as vectors.
5. Candidate generation retrieves potential items.
6. Ranking orders the candidates.
7. Kafka supports asynchronous user interaction processing.
8. Feature stores manage ML features.
9. Vector databases support similarity search.
10. A/B testing measures real-world recommendation effectiveness.
11. LLMs enable conversational recommendations.
12. Production systems require monitoring, scalability, and fault tolerance.
