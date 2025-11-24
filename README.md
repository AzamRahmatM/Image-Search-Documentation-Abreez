# 📸 Abreez Image Search Documentation

This document provides a detailed technical overview of the image search functionality in the Abreez platform. It is designed for developers who need to understand, maintain, or extend the visual search capabilities.

## 1. Architecture Overview

The image search system is built on a **Retrieval-Augmented Generation (RAG)** pattern, although used here for similarity search rather than text generation.

### Core Components

1.  **Embedding Engine (`EmbedderFactory`)**:
    *   **Dynamic Selection:** Switches between **OpenCLIP** and **DINOv3** based on configuration.
    *   **OpenCLIP:** Uses `Xenova/clip-vit-large-patch14` (768 dimensions). Good general performance.
    *   **DINOv3:** Uses `onnx-community/dinov3-vitl16` (1024 dimensions). Superior visual matching for object details.
    *   **Normalization:** All vectors are normalized to unit length for Cosine similarity.

2.  **Vector Database (`Qdrant`)**:
    *   **Role:** Stores the image embeddings and performs nearest-neighbor search.
    *   **Collections:** Uses separate collections for each model (e.g., `abreez_product_images_clip` vs `abreez_product_images_dinov3`) because vector dimensions differ.
    *   **Distance Metric:** Cosine Similarity.

3.  **Orchestration (`Next.js API`)**:
    *   Handles image upload, validation, and coordinates the search process.
    *   Enriches raw vector results with product metadata from the primary database (PostgreSQL/Prisma).

## 2. Model Selection (CLIP vs DINOv3)

The platform supports two state-of-the-art models. You can switch between them using the `IMAGE_EMBEDDER` environment variable.

| Feature | OpenCLIP | DINOv3 (Recommended) |
| :--- | :--- | :--- |
| **Type** | Multimodal (Text + Image) | Pure Vision Transformer |
| **Strengths** | Semantic understanding | Fine-grained visual details, textures, shapes |
| **Vector Size** | 768 dimensions | 1024 dimensions |
| **Memory Usage** | Moderate (~2GB) | High (~6-7GB peak during indexing) |
| **Best For** | General concept matching | Finding exact visual matches |

### Switching Models
To switch models, update your `.env` file and restart the application:

```bash
# Use DINOv3 (Better accuracy)
IMAGE_EMBEDDER=dinov3

# Use CLIP (Lower resource usage)
IMAGE_EMBEDDER=clip
```

> **Note:** When switching models, you must re-index your products because the vector dimensions are incompatible.

## 3. Data Flow

### A. Indexing Process (`scripts/index-product-images.js`)

This script is responsible for populating the vector database.

1.  **Fetch:** Retrieves all products and their color variants from the Prisma database.
2.  **Process:**
    *   Downloads each image from its URL.
    *   Converts/Resizes the image for the model.
3.  **Embed:** Passes the image through `OpenCLIPService` to generate a vector.
4.  **Upsert:** Stores the vector in Qdrant with the following payload:
    *   `productId`: Link to the main product.
    *   `colorId`: Link to the specific color variant.
    *   `imageUrl`: Source URL.
    *   `isMain`: Boolean flag to prioritize main product images.
    *   `sortOrder`: Used for ranking ties.

### B. Search Process (`/api/image-search/upload`)

1.  **Upload:** User uploads an image via the frontend.
2.  **Validation:** Server checks file size (< 5MB) and type.
3.  **Vectorization:** The uploaded image is converted into a vector using the *same* model as indexing.
4.  **Query:** This vector is sent to Qdrant to find the nearest neighbors.
5.  **Grouping & Ranking:**
    *   Raw results are grouped by `productId`.
    *   If multiple images match the same product, the best score is kept.
    *   **Logic:** Prefers "Main Images" and higher similarity scores.
6.  **Enrichment:**
    *   Product details (Name, Price, Availability) are fetched from PostgreSQL.
    *   **Category Suggestions:** The system analyzes the top results to suggest likely categories (e.g., "80% of matches are Notebooks").

## 3. Component Details

### OpenCLIP Service (`lib/services/openclip-service.js`)

This service abstracts the complexity of running the ML model.

*   **Hybrid Mode:**
    *   **Local:** Runs `clip-vit-large-patch14` directly in Node.js using ONNX Runtime. Good for development or offline use.
    *   **API (Jina AI):** If `JINA_API_KEY` is present, it offloads embedding generation to Jina's API. This is recommended for production to avoid high memory usage on the web server.

### Qdrant Service (`lib/services/qdrant-service.js`)

Handles all interactions with the Qdrant instance.

*   **Collection Management:** Automatically creates the collection if it doesn't exist.
*   **Resilience:** Includes retry logic for connection failures.
*   **Optimization:** Configures HNSW parameters (`m=32`, `ef_construct=200`) for a balance of speed and accuracy.

## 4. API Reference

### `POST /api/image-search/upload`

Performs a visual search.

**Request:**
*   `Content-Type`: `multipart/form-data`
*   `image`: The image file (binary).
*   `maxResults`: (Optional) Number of products to return (default: 20).
*   `minSimilarity`: (Optional) Threshold 0.0-1.0 (default: 0.3).

**Response:**
```json
{
  "success": true,
  "results": [
    {
      "productId": "...",
      "productName": "Blue Pen",
      "similarity": 0.85,
      "matchedColorId": "...",
      "price": { "min": 5.0, "max": 10.0 }
    }
  ],
  "suggestions": [
    {
      "categoryName_en": "Pens",
      "confidence": 0.92
    }
  ]
}
```

## 5. Setup & Configuration

### Environment Variables

| Variable | Description | Default |
| :--- | :--- | :--- |
| `ENABLE_IMAGE_SEARCH` | Master switch | `true` |
| `QDRANT_URL` | URL of Qdrant instance | `http://localhost:6333` |
| `QDRANT_API_KEY` | Security key for Qdrant | - |
| `JINA_API_KEY` | (Optional) For cloud embeddings | - |
| `IMAGE_SEARCH_MIN_SIMILARITY` | Cutoff for matches | `0.3` |

### Running Qdrant

We use Docker to run Qdrant locally:

```bash
docker-compose up -d
```

This starts Qdrant on port `6333` with data persisted in `./qdrant_storage`.

### Indexing Data

To build the search index, run:

```bash
npm run index-images
```

**Options:**
*   `-- --reindex`: Wipes the collection and starts over.
*   `-- --product=ID`: Indexes a single product (useful for updates).

## 6. Troubleshooting

*   **"Vector database is unavailable":** Check if the Docker container is running (`docker ps`).
*   **High Latency:** If running locally without GPU, embedding generation can be slow. Switch to Jina AI API or deploy on a machine with AVX512 support.
*   **No Results:** Check `IMAGE_SEARCH_MIN_SIMILARITY`. If set too high (e.g., > 0.8), you might get zero matches for imperfect photos.
# 📸 Abreez Image Search Documentation

This document provides a detailed technical overview of the image search functionality in the Abreez platform. It is designed for developers who need to understand, maintain, or extend the visual search capabilities.

## 1. Architecture Overview

The image search system is built on a **Retrieval-Augmented Generation (RAG)** pattern, although used here for similarity search rather than text generation.

### Core Components

1.  **Embedding Engine (`EmbedderFactory`)**:
    *   **Dynamic Selection:** Switches between **OpenCLIP** and **DINOv3** based on configuration.
    *   **OpenCLIP:** Uses `Xenova/clip-vit-large-patch14` (768 dimensions). Good general performance.
    *   **DINOv3:** Uses `onnx-community/dinov3-vitl16` (1024 dimensions). Superior visual matching for object details.
    *   **Normalization:** All vectors are normalized to unit length for Cosine similarity.

2.  **Vector Database (`Qdrant`)**:
    *   **Role:** Stores the image embeddings and performs nearest-neighbor search.
    *   **Collections:** Uses separate collections for each model (e.g., `abreez_product_images_clip` vs `abreez_product_images_dinov3`) because vector dimensions differ.
    *   **Distance Metric:** Cosine Similarity.

3.  **Orchestration (`Next.js API`)**:
    *   Handles image upload, validation, and coordinates the search process.
    *   Enriches raw vector results with product metadata from the primary database (PostgreSQL/Prisma).

## 2. Model Selection (CLIP vs DINOv3)

The platform supports two state-of-the-art models. You can switch between them using the `IMAGE_EMBEDDER` environment variable.

| Feature | OpenCLIP | DINOv3 (Recommended) |
| :--- | :--- | :--- |
| **Type** | Multimodal (Text + Image) | Pure Vision Transformer |
| **Strengths** | Semantic understanding | Fine-grained visual details, textures, shapes |
| **Vector Size** | 768 dimensions | 1024 dimensions |
| **Memory Usage** | Moderate (~2GB) | High (~6-7GB peak during indexing) |
| **Best For** | General concept matching | Finding exact visual matches |

### Switching Models
To switch models, update your `.env` file and restart the application:

```bash
# Use DINOv3 (Better accuracy)
IMAGE_EMBEDDER=dinov3

# Use CLIP (Lower resource usage)
IMAGE_EMBEDDER=clip
```

> **Note:** When switching models, you must re-index your products because the vector dimensions are incompatible.

## 3. Data Flow

### A. Indexing Process (`scripts/index-product-images.js`)

This script is responsible for populating the vector database.

1.  **Fetch:** Retrieves all products and their color variants from the Prisma database.
2.  **Process:**
    *   Downloads each image from its URL.
    *   Converts/Resizes the image for the model.
3.  **Embed:** Passes the image through `OpenCLIPService` to generate a vector.
4.  **Upsert:** Stores the vector in Qdrant with the following payload:
    *   `productId`: Link to the main product.
    *   `colorId`: Link to the specific color variant.
    *   `imageUrl`: Source URL.
    *   `isMain`: Boolean flag to prioritize main product images.
    *   `sortOrder`: Used for ranking ties.

### B. Search Process (`/api/image-search/upload`)

1.  **Upload:** User uploads an image via the frontend.
2.  **Validation:** Server checks file size (< 5MB) and type.
3.  **Vectorization:** The uploaded image is converted into a vector using the *same* model as indexing.
4.  **Query:** This vector is sent to Qdrant to find the nearest neighbors.
5.  **Grouping & Ranking:**
    *   Raw results are grouped by `productId`.
    *   If multiple images match the same product, the best score is kept.
    *   **Logic:** Prefers "Main Images" and higher similarity scores.
6.  **Enrichment:**
    *   Product details (Name, Price, Availability) are fetched from PostgreSQL.
    *   **Category Suggestions:** The system analyzes the top results to suggest likely categories (e.g., "80% of matches are Notebooks").

## 3. Component Details

### OpenCLIP Service (`lib/services/openclip-service.js`)

This service abstracts the complexity of running the ML model.

*   **Hybrid Mode:**
    *   **Local:** Runs `clip-vit-large-patch14` directly in Node.js using ONNX Runtime. Good for development or offline use.
    *   **API (Jina AI):** If `JINA_API_KEY` is present, it offloads embedding generation to Jina's API. This is recommended for production to avoid high memory usage on the web server.

### Qdrant Service (`lib/services/qdrant-service.js`)

Handles all interactions with the Qdrant instance.

*   **Collection Management:** Automatically creates the collection if it doesn't exist.
*   **Resilience:** Includes retry logic for connection failures.
*   **Optimization:** Configures HNSW parameters (`m=32`, `ef_construct=200`) for a balance of speed and accuracy.

## 4. API Reference

### `POST /api/image-search/upload`

Performs a visual search.

**Request:**
*   `Content-Type`: `multipart/form-data`
*   `image`: The image file (binary).
*   `maxResults`: (Optional) Number of products to return (default: 20).
*   `minSimilarity`: (Optional) Threshold 0.0-1.0 (default: 0.3).

**Response:**
```json
{
  "success": true,
  "results": [
    {
      "productId": "...",
      "productName": "Blue Pen",
      "similarity": 0.85,
      "matchedColorId": "...",
      "price": { "min": 5.0, "max": 10.0 }
    }
  ],
  "suggestions": [
    {
      "categoryName_en": "Pens",
      "confidence": 0.92
    }
  ]
}
```

## 5. Setup & Configuration

### Environment Variables

| Variable | Description | Default |
| :--- | :--- | :--- |
| `ENABLE_IMAGE_SEARCH` | Master switch | `true` |
| `QDRANT_URL` | URL of Qdrant instance | `http://localhost:6333` |
| `QDRANT_API_KEY` | Security key for Qdrant | - |
| `JINA_API_KEY` | (Optional) For cloud embeddings | - |
| `IMAGE_SEARCH_MIN_SIMILARITY` | Cutoff for matches | `0.3` |

### Running Qdrant

We use Docker to run Qdrant locally:

```bash
docker-compose up -d
```

This starts Qdrant on port `6333` with data persisted in `./qdrant_storage`.

### Indexing Data

To build the search index, run:

```bash
npm run index-images
```

**Options:**
*   `-- --reindex`: Wipes the collection and starts over.
*   `-- --product=ID`: Indexes a single product (useful for updates).

## 6. Troubleshooting

*   **"Vector database is unavailable":** Check if the Docker container is running (`docker ps`).
*   **High Latency:** If running locally without GPU, embedding generation can be slow. Switch to Jina AI API or deploy on a machine with AVX512 support.
*   **No Results:** Check `IMAGE_SEARCH_MIN_SIMILARITY`. If set too high (e.g., > 0.8), you might get zero matches for imperfect photos.
