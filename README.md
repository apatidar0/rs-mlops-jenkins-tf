# Anime Hybrid Recommendation System

An end-to-end MLOps project that trains a collaborative-filtering recommender and combines it with anime content similarity to serve personalized recommendations through a Flask web application.

The project includes DVC-managed datasets and model artifacts, a TensorFlow training pipeline, Docker packaging, Jenkins automation, Google Cloud artifact storage, and Kubernetes deployment.

## System Overview

```mermaid
flowchart LR
    A[Raw Anime and Rating Data] -->|DVC pull| B[Local artifacts/raw]
    B --> C[Data Processing]
    C --> D[Processed datasets and mappings]
    D --> E[TensorFlow Embedding Model]
    E --> F[User and Anime Embeddings]
    F --> G[Hybrid Recommendation Engine]
    G --> H[Flask Web Interface]

    subgraph User Recommendation
        G --> I[Find Similar Users]
        I --> J[Aggregate Preferred Anime]
    end

    subgraph Content Recommendation
        G --> K[Find Similar Anime]
        K --> L[Rank and Combine Results]
    end
```

## Hybrid Recommendation Flow

The recommender combines two signals:

1. **Collaborative filtering**: finds users with similar embedding profiles and recommends anime those users preferred.
2. **Content similarity**: finds anime close to the collaborative recommendations using learned anime embeddings.

```mermaid
sequenceDiagram
    actor User
    participant UI as Flask UI
    participant API as Recommendation Pipeline
    participant UW as User Embeddings
    participant AW as Anime Embeddings

    User->>UI: Enter a user ID
    UI->>API: POST / with user_id
    API->>UW: Find similar users
    UW-->>API: Similar user IDs
    API->>AW: Find anime similar to preferred anime
    AW-->>API: Similar anime titles
    API->>API: Combine scores with equal weighting
    API-->>UI: Top 10 recommendations
    UI-->>User: Display recommended anime
```

## Training Pipeline

```mermaid
flowchart TD
    A[animelist.csv] --> B[Load rating data]
    B --> C[Keep active users]
    C --> D[Scale ratings]
    D --> E[Encode users and anime]
    E --> F[Create train/test arrays]
    F --> G[Save processed artifacts]
    H[anime.csv] --> I[Build anime metadata]
    J[anime_with_synopsis.csv] --> K[Build synopsis metadata]
    I --> L[Save metadata CSV files]
    K --> L
    G --> M[Train embedding recommender]
    L --> M
    M --> N[Save model]
    M --> O[Save user weights]
    M --> P[Save anime weights]
```

The model uses separate embedding layers for users and anime, normalizes embedding weights, computes a dot product, and outputs a sigmoid rating score.

## CI/CD and Deployment

```mermaid
flowchart LR
    A[GitHub Repository] --> B[Jenkins Pipeline]
    B --> C[Create Python Environment]
    C --> D[Pull DVC Data and Artifacts]
    D --> E[Build Docker Image]
    E --> F[Push Image to Container Registry]
    F --> G[Configure Kubernetes Cluster]
    G --> H[Apply Kubernetes Deployment]
    H --> I[LoadBalancer Service]
    I --> J[Flask Recommendation Application]
```

The Jenkins pipeline performs the following stages:

- Checkout the repository.
- Create a Python virtual environment.
- Install the project and DVC.
- Pull versioned artifacts.
- Authenticate securely through Jenkins credentials.
- Build and publish the application image.
- Deploy two replicas to Kubernetes.
- Expose the application through a load balancer.

## Project Structure

```text
application.py             Flask web entry point
pipeline/
  training_pipeline.py     Data processing and model training orchestration
  prediction_pipeline.py   Hybrid recommendation orchestration
src/
  data_processing.py       Filtering, encoding, splitting, and artifact creation
  model_training.py        TensorFlow training and weight extraction
  base_model.py            Embedding recommender architecture
utils/
  helpers.py               Collaborative and content recommendation helpers
config/
  config.yaml              Model and data configuration
  paths_config.py          Shared artifact paths
templates/
  index.html               Web form and recommendation results
artifacts/
  raw/                     DVC-managed source datasets
  processed/               Encoded mappings and training arrays
  model/                   Saved TensorFlow model
  weights/                 Extracted user and anime embeddings
deployment.yaml            Kubernetes Deployment and Service
Jenkinsfile                CI/CD pipeline
Dockerfile                 Application container image
```

## Local Setup

### Prerequisites

- Python 3.8 or later
- A compatible TensorFlow environment
- Git
- DVC
- Docker for containerized execution
- Google Cloud CLI and access to project resources for DVC, registry, or Kubernetes operations

### Create the environment

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -e .
```

If the DVC remote and cloud authentication have been configured for your environment, restore the datasets and artifacts:

```powershell
dvc pull
```

### Train locally

```powershell
python pipeline/training_pipeline.py
```

This processes the raw data and writes training arrays, encodings, metadata, the model, and embedding weights under `artifacts/`.

### Run the web application

```powershell
python application.py
```

Open `http://localhost:5000`, enter a numeric user ID, and submit the form.

## Docker

Build the image:

```powershell
docker build -t anime-recommender:latest .
```

Run the container:

```powershell
docker run --rm -p 5000:5000 anime-recommender:latest
```

The Docker build trains the model before starting the Flask server.

## Kubernetes

The Kubernetes manifest creates:

- Two application replicas.
- A container on port `5000`.
- A `LoadBalancer` service on port `80`.

After configuring `kubectl` for the target cluster:

```powershell
kubectl apply -f deployment.yaml
kubectl get deployments,pods,services
```

Update the image reference in `deployment.yaml` before deploying to a registry or account different from the one used by this project.

## Jenkins Setup

The pipeline expects Jenkins to provide credentials by credential ID:

- GitHub source access
- A Google Cloud service authentication file

Configure them in Jenkins Credential Manager. Do not commit authentication files or their contents to Git.

The Jenkins agent also needs:

- Python 3 and `python3-venv`
- Docker access
- Google Cloud CLI
- `kubectl`
- The GKE authentication plugin
- Network access to the DVC remote and container registry

The pipeline should use placeholders or Jenkins environment variables for cloud project IDs and cluster names rather than embedding environment-specific values in source control.

## DVC

DVC tracks the large data and model files under `artifacts/`. The remote is configured in `.dvc/config`.

Common commands:

```powershell
dvc status
dvc add artifacts/raw
dvc push
dvc pull
```

Run `dvc add` only when artifacts are intentionally changing and need a new DVC version.

## Security

- Never commit service-account JSON files, API keys, passwords, tokens, or private keys.
- Use Jenkins Credential Manager, environment variables, or a cloud secret manager at runtime.
- Do not add real values to Kubernetes YAML, Dockerfiles, Jenkinsfiles, logs, notebooks, or this README.
- Restrict cloud IAM permissions to the resources needed for DVC storage, image publishing, and cluster deployment.
- Rotate any credential that has been exposed and update it in the secret-management system.

## API and UI

The application exposes:

- `GET /`: renders the recommendation form.
- `POST /`: accepts `userID` as form data and renders the top 10 recommendations.

## Notes

- The Docker image currently retrains the model during image build.
- Production use should prebuild a versioned model and separate model training from application startup.
- The current Flask server is suitable for development or an internal deployment; add production serving, health checks, TLS, authentication, and observability as required.
