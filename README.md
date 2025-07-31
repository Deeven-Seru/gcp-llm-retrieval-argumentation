# LLM Retrieval Augmentation in Google Cloud

A comprehensive question-answering system that combines Google Cloud's Vertex AI Matching Engine with PaLM (Pathways Language Model) to create an intelligent retrieval-augmented generation (RAG) system. This project demonstrates how to build a production-ready AI application using Google Cloud services.

## 🌟 Live Demo

Access the live demo: [https://llmops-demos-frg.web.app](https://llmops-demos-frg.web.app)

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation Guide](#installation-guide)
- [Step-by-Step Setup](#step-by-step-setup)
- [Usage](#usage)
- [API Documentation](#api-documentation)
- [Development](#development)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

## 🎯 Overview

This project implements a sophisticated question-answering system using:

- **Stanford Question Answering Dataset (SQuAD)**: A reading comprehension dataset with questions posed on Wikipedia articles
- **Vertex AI Matching Engine**: For efficient similarity search using Approximate Nearest Neighbors (ANN)
- **Vertex AI PaLM**: For generating contextual answers using the retrieved documents
- **LangChain**: Framework for creating conversational agents and retrieval augmentation
- **TensorFlow Hub**: For generating embeddings using Universal Sentence Encoder

### Key Features

- 🔍 **Semantic Search**: Find relevant documents using vector similarity
- 🤖 **Intelligent Q&A**: Generate contextual answers using retrieved information
- ☁️ **Cloud-Native**: Fully deployed on Google Cloud Platform
- 🚀 **Scalable**: Built with microservices architecture
- 🎨 **Modern UI**: Clean, responsive web interface built with Svelte

## 🏗️ Architecture

![Architecture](/web/public/arch.jpg)

### Core Services

| Service | Purpose | Technology |
|---------|---------|------------|
| **Vertex AI Matching Engine** | ANN Similarity Search | Google Cloud |
| **Vertex AI PaLM** | Conversational Engine | Google Cloud |
| **Cloud Run** | API Hosting | Google Cloud |
| **Firestore** | Document Database | Google Cloud |
| **Firebase** | Frontend Hosting | Google Cloud |
| **Cloud Build** | CI/CD Pipeline | Google Cloud |

### Frameworks & Libraries

- **Backend**: FastAPI, LangChain, TensorFlow
- **Frontend**: Svelte, Tailwind CSS, Firebase SDK
- **Infrastructure**: Terraform, Docker
- **Embeddings**: Universal Sentence Encoder v3

## 📋 Prerequisites

Before starting, ensure you have the following:

### 1. Google Cloud Project
- A GCP project with billing enabled
- Owner or Editor permissions on the project

### 2. Required Tools
```bash
# Install Google Cloud CLI
curl https://sdk.cloud.google.com | bash
exec -l $SHELL
gcloud init

# Install Terraform
brew install terraform  # macOS
# or download from https://www.terraform.io/downloads.html

# Install Python 3.9+
python3 --version

# Install Node.js 16+
node --version
npm --version

# Install Docker (optional, for local development)
docker --version
```

### 3. Enable Required APIs
```bash
# Enable required Google Cloud APIs
gcloud services enable \
  aiplatform.googleapis.com \
  cloudbuild.googleapis.com \
  run.googleapis.com \
  firestore.googleapis.com \
  firebase.googleapis.com \
  storage.googleapis.com \
  cloudresourcemanager.googleapis.com
```

### 4. Authentication
```bash
# Authenticate with Google Cloud
gcloud auth login
gcloud auth application-default login

# Set your project ID
gcloud config set project YOUR_PROJECT_ID
```

## 🚀 Installation Guide

### Quick Start (Automated Setup)

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/gcp-llm-retrieval-augmentation.git
   cd gcp-llm-retrieval-augmentation
   ```

2. **Configure Terraform variables**
   ```bash
   cd terraform
   cp terraform-example.tfvars terraform.tfvars
   # Edit terraform.tfvars with your project details
   ```

3. **Deploy infrastructure**
   ```bash
   terraform init
   terraform plan
   terraform apply
   ```

4. **Follow the step-by-step setup below**

### Manual Setup

For detailed control over each component, follow the step-by-step guide below.

## 📝 Step-by-Step Setup

### Step 1: Infrastructure Setup (Matching Engine)

**Estimated time: 45-60 minutes**

1. **Navigate to terraform directory**
   ```bash
   cd terraform
   ```

2. **Create terraform.tfvars file**
   ```bash
   cp terraform-example.tfvars terraform.tfvars
   ```

3. **Edit terraform.tfvars**
   ```hcl
   project_id  = "your-gcp-project-id"
   bucket_name = "your-unique-bucket-name"
   region      = "us-central1"  # Optional, defaults to us-central1
   ```

4. **Deploy infrastructure**
   ```bash
   terraform init
   terraform plan
   terraform apply
   ```

5. **Get output values**
   ```bash
   terraform output
   # Note down: index_endpoint_id and index_id
   ```

6. **Deploy index to endpoint**
   ```bash
   gcloud ai index-endpoints deploy-index INDEX_ENDPOINT_ID \
     --index=INDEX_ID \
     --deployed-index-id=squad-index \
     --display-name="SQuAD Index" \
     --region=us-central1
   ```

**What this creates:**
- Service accounts with required permissions
- GCS bucket for embeddings storage
- Vertex AI Matching Engine Index
- Vertex AI Matching Engine Index Endpoint
- Cloud Run service configuration
- Cloud Build triggers

### Step 2: Create Embeddings

**Estimated time: 30-45 minutes**

1. **Navigate to embeddings directory**
   ```bash
   cd embeddings
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.lock
   # or if using rye: rye sync
   ```

3. **Run the embeddings notebook**
   ```bash
   jupyter notebook embeddings.ipynb
   ```
   - Execute all cells to generate embeddings
   - This creates `data/embeddings.json`

4. **Upload embeddings to GCS**
   ```bash
   gsutil cp data/embeddings.json gs://YOUR_BUCKET_NAME/contents/embeddings.json
   ```

5. **Update metadata.json**
   ```bash
   # Edit metadata.json to point to your GCS bucket
   # Replace BUCKET_NAME with your actual bucket name
   ```

6. **Trigger batch index update**
   ```bash
   gcloud ai indexes update INDEX_ID \
     --metadata-file=metadata.json \
     --region=us-central1
   ```

7. **Monitor update progress**
   ```bash
   # Use the operation ID from the previous command
   gcloud ai operations describe OPERATION_ID --region=us-central1
   ```

### Step 3: Firestore Setup

**Estimated time: 15-20 minutes**

1. **Create Firebase project**
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Create a new project or use existing GCP project
   - Enable Firestore Database

2. **Navigate to firestore directory**
   ```bash
   cd firestore
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.lock
   ```

4. **Run indexing notebook**
   ```bash
   jupyter notebook index_docs.ipynb
   ```
   - Execute all cells to index documents in Firestore

### Step 4: LangChain Agent Development

**Estimated time: 20-30 minutes**

1. **Navigate to embeddings directory**
   ```bash
   cd embeddings
   ```

2. **Run agent notebook**
   ```bash
   jupyter notebook agent.ipynb
   ```
   - Test the retrieval and Q&A functionality
   - Verify connections to Matching Engine and Firestore

### Step 5: Cloud Run API Deployment

**Estimated time: 20-30 minutes**

1. **Navigate to api directory**
   ```bash
   cd api
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.lock
   ```

3. **Test locally (optional)**
   ```bash
   python main.py
   # API will be available at http://localhost:8000
   ```

4. **Deploy to Cloud Run**
   ```bash
   # Build and deploy using Cloud Build
   gcloud builds submit --config cloudbuild.yml
   ```

5. **Verify deployment**
   ```bash
   # Get the service URL
   gcloud run services list
   # Test the API endpoints
   ```

### Step 6: Firebase Web UI

**Estimated time: 15-20 minutes**

1. **Navigate to web directory**
   ```bash
   cd web
   ```

2. **Install Node.js dependencies**
   ```bash
   npm install
   ```

3. **Configure Firebase**
   ```bash
   # Get Firebase config from Firebase Console
   # Update src/firebase.js with your config
   ```

4. **Build and deploy**
   ```bash
   npm run build
   firebase deploy
   ```

## 🎮 Usage

### Web Interface

1. **Access the web app**
   - Navigate to your Firebase hosting URL
   - Or use the live demo: [https://llmops-demos-frg.web.app](https://llmops-demos-frg.web.app)

2. **Ask questions**
   - Type your question in the search box
   - View retrieved documents and AI-generated answers
   - Explore the similarity search results

### API Usage

The API provides two main endpoints:

1. **Similarity Search**
   ```bash
   curl -X POST "https://your-api-url/retrieve" \
     -H "Content-Type: application/json" \
     -d '{"query": "What is machine learning?", "k": 5}'
   ```

2. **Question Answering**
   ```bash
   curl -X POST "https://your-api-url/qa" \
     -H "Content-Type: application/json" \
     -d '{"query": "What is machine learning?"}'
   ```

### Local Development

1. **Start the API locally**
   ```bash
   cd api
   python main.py
   ```

2. **Start the web app locally**
   ```bash
   cd web
   npm run dev
   ```

## 📚 API Documentation

### Endpoints

| Endpoint | Method | Description | Request Body |
|----------|--------|-------------|--------------|
| `/retrieve` | POST | Retrieve similar documents | `{"query": "string", "k": int}` |
| `/qa` | POST | Generate answer with context | `{"query": "string"}` |
| `/docs` | GET | OpenAPI documentation | - |

### Response Format

**Retrieve Endpoint:**
```json
{
  "results": [
    {
      "id": "string",
      "score": 0.95,
      "document": {
        "title": "string",
        "context": "string",
        "question": "string",
        "answers": {...}
      }
    }
  ]
}
```

**QA Endpoint:**
```json
{
  "answer": "Generated answer based on retrieved context",
  "sources": [
    {
      "id": "string",
      "title": "string",
      "context": "string"
    }
  ]
}
```

## 🛠️ Development

### Project Structure

```
gcp-llm-retrieval-augmentation/
├── api/                    # FastAPI backend
│   ├── main.py            # API endpoints
│   ├── firestore_retriever.py
│   └── requirements.lock
├── embeddings/            # Embedding generation
│   ├── embeddings.ipynb
│   ├── agent.ipynb
│   └── similarity_search.ipynb
├── firestore/             # Firestore indexing
│   └── index_docs.ipynb
├── web/                   # Svelte frontend
│   ├── src/
│   ├── package.json
│   └── vite.config.ts
├── terraform/             # Infrastructure as Code
│   ├── main.tf
│   ├── matching-engine.tf
│   └── cloud-run.tf
└── docs/                  # Documentation
```

### Key Dependencies

**Backend (Python):**
- `fastapi==0.100.1` - Web framework
- `langchain==0.0.246` - LLM framework
- `tensorflow==2.13.0` - ML framework
- `google-cloud-aiplatform==1.28.1` - Vertex AI client
- `firebase-admin==6.2.0` - Firebase SDK

**Frontend (JavaScript):**
- `svelte==4.0.5` - UI framework
- `firebase==10.1.0` - Firebase SDK
- `tailwindcss==3.3.3` - CSS framework
- `vite==4.4.5` - Build tool

### Environment Variables

Create a `.env` file in the `api` directory:

```bash
GOOGLE_CLOUD_PROJECT=your-project-id
INDEX_ENDPOINT_ID=your-index-endpoint-id
DEPLOYED_INDEX_ID=your-deployed-index-id
REGION=us-central1
```

## 🔧 Troubleshooting

### Common Issues

1. **Terraform Apply Fails**
   ```bash
   # Check if APIs are enabled
   gcloud services list --enabled | grep aiplatform
   
   # Verify project permissions
   gcloud projects get-iam-policy YOUR_PROJECT_ID
   ```

2. **Index Update Fails**
   ```bash
   # Check operation status
   gcloud ai operations describe OPERATION_ID --region=us-central1
   
   # Verify embeddings file exists
   gsutil ls gs://YOUR_BUCKET/contents/embeddings.json
   ```

3. **API Deployment Issues**
   ```bash
   # Check Cloud Build logs
   gcloud builds log BUILD_ID
   
   # Verify service account permissions
   gcloud projects get-iam-policy YOUR_PROJECT_ID
   ```

4. **Firebase Connection Issues**
   ```bash
   # Verify Firebase config
   firebase projects:list
   
   # Check Firestore rules
   firebase firestore:rules
   ```

### Performance Optimization

1. **Index Performance**
   - Monitor index size and query latency
   - Consider batch updates for large datasets
   - Optimize embedding dimensions

2. **API Performance**
   - Use connection pooling
   - Implement caching for frequent queries
   - Monitor Cloud Run metrics

3. **Cost Optimization**
   - Use appropriate machine types
   - Monitor API usage and quotas
   - Implement request rate limiting

## 🤝 Contributing

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes**
4. **Add tests if applicable**
5. **Submit a pull request**

### Development Guidelines

- Follow PEP 8 for Python code
- Use TypeScript for frontend code
- Add comprehensive documentation
- Include error handling
- Write meaningful commit messages

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Stanford Question Answering Dataset (SQuAD)](https://huggingface.co/datasets/squad)
- [LangChain](https://python.langchain.com/) for the LLM framework
- [Google Cloud Platform](https://cloud.google.com/) for cloud services
- [Svelte](https://svelte.dev/) for the frontend framework

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/your-username/gcp-llm-retrieval-augmentation/issues)
- **Documentation**: [Project Wiki](https://github.com/your-username/gcp-llm-retrieval-augmentation/wiki)
- **Discussions**: [GitHub Discussions](https://github.com/your-username/gcp-llm-retrieval-augmentation/discussions)

---

**Note**: This project is for educational and demonstration purposes. For production use, ensure proper security measures, monitoring, and compliance with your organization's policies.
