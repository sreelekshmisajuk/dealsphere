 
#  DealSphere — AI-Powered Smart Shopping & Local Deal Discovery

<p align="center">
  **One Platform. Every Store. The Best Deal.**
</p>

<p align="center">
  Compare online prices, discover nearby retail offers, negotiate with local merchants, and optimize your shopping basket with AI.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Django-4.2.7-092E20?logo=django&logoColor=white" alt="Django"/>
  <img src="https://img.shields.io/badge/DRF-3.14-red?logo=django" alt="Django REST Framework"/>
  <img src="https://img.shields.io/badge/PyTorch-2.1-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white" alt="Chrome Extension"/>
  <img src="https://img.shields.io/badge/Database-PostgreSQL%20%7C%20SQLite-336791?logo=postgresql&logoColor=white" alt="Database"/>
</p>

---

##  Overview

**DealSphere** is an AI-powered smart shopping assistant, price comparison engine, and hyper-local deal discovery platform that connects major e-commerce marketplaces with neighborhood retail merchants through an **Online-to-Offline (O2O) commerce model**.

Traditional price comparison platforms primarily focus on comparing products across online marketplaces. DealSphere extends this experience by incorporating verified local retailers, allowing shoppers to compare online prices with nearby physical-store inventory and offers.

Customers can discover competitive prices, identify nearby stores with available stock, negotiate directly with merchants, optimize multi-store shopping baskets, and secure limited-time offers through the Deal Lock feature.

The platform combines machine learning, deep learning, computer vision, price forecasting, and optimization algorithms to make shopping more intelligent, transparent, and cost-effective.

###  Core Value Proposition

- **Online + Offline Price Comparison:** Compare prices from Amazon, Flipkart, Myntra, and participating neighborhood retailers.
- **Intelligent Product Discovery:** Rank products using price, distance, delivery speed, and merchant reliability.
- **Smart Basket Optimization:** Find cost-effective combinations of online and local stores.
- **AI-Powered Price Forecasting:** Analyze historical prices and predict potential price movements.
- **Direct Merchant Negotiation:** Submit price-match requests using competitor price references.
- **Deal Lock:** Temporarily reserve eligible merchant offers at a fixed price.
- **Local Retail Enablement:** Give neighborhood merchants digital visibility and inventory management capabilities.

---

##  Key Features

### 🛒 1. Customer / Shopper Experience

The customer application provides a unified shopping experience across online marketplaces and nearby physical retailers.

| Feature | Description |
|---|---|
| Multi-Platform Price Comparison | Compare product prices across Amazon, Flipkart, Myntra, and local retailers. |
| ML-Ranked Product Discovery | Rank products using configurable price, distance, delivery, and reliability weights. |
| Smart Basket Optimizer | Identify whether purchasing from one seller or splitting a cart across multiple sellers offers better overall value. |
| Price History | View historical product price movements. |
| AI Price Prediction | Forecast potential price trends and price-drop probabilities for the next seven days. |
| Barcode Search | Identify products through retail barcode scanning. |
| Visual Product Search | Upload product images to identify product categories using computer vision. |
| Deal Lock | Secure eligible merchant offers for up to 24 hours. |
| Price Match Requests | Send price-match requests to local retailers using online competitor quotes. |
| Live Order Tracking | Track order progress from placement to delivery, with location mapping where supported. |

###  2. Merchant Portal

The merchant portal helps neighborhood retailers establish an online presence, manage inventory, and compete with large e-commerce platforms.

| Feature | Description |
|---|---|
| Business Registration | Register stores with business information and GSTIN validation. |
| Store Management | Manage shop address, operating hours, and delivery radius. |
| Inventory Management | Add, update, and remove product listings and stock quantities. |
| Offer Management | Configure product pricing, discounts, and promotional validity. |
| Price Match Resolution | Review customer requests, inspect competitor references, accept offers, or submit counter-offers. |
| Fulfillment Settings | Configure delivery charges and estimated delivery commitments. |
| Merchant Analytics | Monitor store views, orders, revenue, ratings, and competitor price movements. |

###  3. Platform Administration

The administration module provides platform-wide monitoring, merchant verification, catalog management, and operational controls.

- **Admin Analytics:** Monitor GMV, customer growth, orders, and merchant distribution using available platform data.
- **Merchant Verification:** Review business registrations and manage merchant KYC verification workflows.
- **Dynamic ML Weight Configuration:** Adjust product-ranking weights at runtime without restarting application services.
- **Catalog Management:** Manage product catalogs, brands, categories, and barcode records.
- **Activity Auditing:** Maintain a `UserActivity` audit trail for relevant user actions and transactions.
- **Platform Monitoring:** Track application activity and operational metrics.

### 🧠 4. AI & Machine Learning Suite

DealSphere integrates machine learning, deep learning, and optimization algorithms to support intelligent shopping decisions.

| Component | Algorithm / Framework | Purpose |
|---|---|---|
| ML Ranker | Random Forest Regressor — Scikit-learn | Assigns relevance scores to products using multiple ranking factors. |
| Price Predictor | LSTM — PyTorch | Analyzes historical price sequences to forecast future price trends. |
| Basket Optimizer | Dynamic Programming / Greedy Optimization | Determines cost-effective multi-store purchasing combinations. |
| Computer Vision | CNN — PyTorch / TorchVision | Identifies product categories from uploaded images. |
| Barcode Lookup | Catalog Indexing and Sequence Matching | Matches retail barcodes against indexed product records. |

#### ML Product Ranking

The product ranking engine uses a configurable weighted scoring approach:

| Ranking Factor | Default Weight |
|---|---:|
| Price | 40% |
| Distance | 25% |
| Delivery Time | 20% |
| Merchant Reliability | 15% |
| **Total** | **100%** |

The ranking weights can be adjusted through the administration module.

> **Note:** These are the configured default weights. Actual ranking quality depends on feature availability, normalization, model training, and evaluation.

#### AI Price Prediction

The LSTM-based forecasting component is designed to:

1. Analyze historical product prices.
2. Identify sequential price patterns.
3. Generate future price estimates.
4. Estimate the probability of a price decrease.
5. Support shopper decisions using historical trends and predicted movements.

#### Smart Basket Optimization

The basket optimizer evaluates combinations of sellers to reduce the total shopping cost.

The optimization considers:

- Product prices.
- Seller availability.
- Delivery charges.
- Delivery time commitments.
- Number of stores involved.

The objective is to identify a practical purchasing combination that minimizes total cost while considering fulfillment constraints.

###  5. Google Chrome Browser Extension

DealSphere includes a Chrome browser extension built using **Chrome Extension Manifest V3**.

It enhances supported e-commerce shopping experiences by displaying relevant price information and local alternatives.

**Supported shopping platforms:**

- Amazon
- Flipkart
- Myntra
- Ajio
- Nykaa
- Tata CLiQ
- Croma
- Meesho

**Extension capabilities:**

- Background service worker using `background.js`.
- Website integration through `content.js`.
- Floating on-page DealSphere widget.
- Historical price information.
- Historical lowest and highest price references.
- Discovery of potentially cheaper local retailer alternatives.

---

##  System Architecture

DealSphere follows a modular architecture separating customer applications, merchant operations, administration, backend APIs, AI services, and browser integration.

```mermaid
flowchart TB
    subgraph Clients["Client Applications"]
        U["Customer Application"]
        M["Merchant Portal"]
        A["Admin Panel"]
        E["Chrome Extension"]
    end

    subgraph Backend["Django Backend"]
        API["Django REST Framework APIs"]
        AUTH["Authentication & Authorization"]
        CORE["Business Logic"]
        DB["Data Models & ORM"]
    end

    subgraph AI["AI & ML Engine"]
        R["ML Product Ranker"]
        P["LSTM Price Predictor"]
        B["Basket Optimizer"]
        CV["CNN Product Classifier"]
        BC["Barcode Lookup"]
    end

    subgraph Infrastructure["Infrastructure"]
        PG[("PostgreSQL / SQLite")]
        REDIS[("Redis")]
        CELERY["Celery Workers"]
        CHANNELS["Django Channels"]
    end

    U --> API
    M --> API
    A --> API
    E --> API

    API --> AUTH
    API --> CORE
    CORE --> DB

    CORE --> R
    CORE --> P
    CORE --> B
    CORE --> CV
    CORE --> BC

    DB --> PG
    CORE --> REDIS
    REDIS --> CELERY
    API --> CHANNELS
```

### Architecture Layers

| Layer | Responsibility |
|---|---|
| Customer Application | Product discovery, price comparison, shopping basket, orders, and deal negotiation. |
| Merchant Portal | Store registration, inventory, offers, fulfillment, and analytics. |
| Admin Panel | Merchant verification, catalog moderation, platform analytics, and ML configuration. |
| Django REST Framework | API endpoints, authentication, request validation, and application workflows. |
| AI Engine | Product ranking, price prediction, basket optimization, and visual classification. |
| Database | Persistent storage for users, merchants, products, offers, orders, and price history. |
| Redis & Celery | Caching and asynchronous task processing. |
| Django Channels | Real-time communication where implemented. |
| Chrome Extension | Browser-based price insights and local deal discovery. |

---

##  Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python 3.10+ |
| Backend Framework | Django 4.2.7 |
| REST API | Django REST Framework 3.14.0 |
| API Documentation | drf-spectacular, OpenAPI 3.0 |
| Machine Learning | Scikit-learn |
| Deep Learning | PyTorch 2.1 |
| Data Processing | Pandas, NumPy |
| Computer Vision | OpenCV, Pillow, TorchVision |
| Database | SQLite, PostgreSQL |
| Caching | Redis |
| Asynchronous Processing | Celery 5.3 |
| Real-Time Communication | Django Channels 4.0 |
| Frontend | Django Templates, Bootstrap 5 |
| Data Visualization | Chart.js |
| Icons | Font Awesome 6 |
| Browser Extension | Chrome Extensions API, Manifest V3 |
| Browser Scripting | JavaScript ES6+ |

---

##  Project Structure

The following is the intended high-level project organization. Update individual filenames and directories to match the actual repository.

```text
DealSphere/
│
├── apps/
│   ├── users/
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── serializers.py
│   │   ├── urls.py
│   │   └── ...
│   │
│   ├── merchants/
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── serializers.py
│   │   ├── urls.py
│   │   └── ...
│   │
│   ├── admin_panel/
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   └── ...
│   │
│   └── ai_engine/
│       ├── ranker.py
│       ├── price_predictor.py
│       ├── basket_optimizer.py
│       ├── image_classifier.py
│       ├── barcode_lookup.py
│       ├── train_models.py
│       └── ...
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── browser_extension/
│   ├── manifest.json
│   ├── background.js
│   ├── content.js
│   ├── popup.html
│   ├── popup.js
│   ├── styles.css
│   └── assets/
│
├── templates/
│   ├── users/
│   ├── merchants/
│   ├── admin_panel/
│   └── ...
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── media/
│
├── datasets/
│
├── models/
│
├── requirements.txt
├── manage.py
├── .env.example
├── .gitignore
└── README.md
```

---

##  Core Database Entities

The following entities represent the main business concepts in DealSphere. Actual field names and relationships should be documented from the implemented Django models.

| Entity | Purpose |
|---|---|
| User | Stores customer, merchant, and administrator account information. |
| Merchant | Stores retailer business profiles and verification information. |
| Store | Represents physical retail locations and delivery settings. |
| Product | Maintains product catalog information, identifiers, and categories. |
| Offer | Stores merchant-specific product prices, discounts, and offer validity. |
| Inventory | Tracks product stock availability at individual stores. |
| CartItem | Represents products added to a customer's shopping basket. |
| Order | Stores order information and fulfillment status. |
| DealLock | Records temporary price-lock requests and their expiration. |
| PriceMatchRequest | Stores customer-to-merchant price negotiation requests. |
| PriceHistory | Maintains historical product price observations. |
| UserActivity | Records relevant user actions and platform audit events. |

---

##  API Documentation

DealSphere uses Django REST Framework to expose backend functionality to its client applications.

API documentation is intended to be generated using `drf-spectacular`, with OpenAPI 3.0 support.

### Main API Areas

| Module | Example Endpoint | Purpose |
|---|---|---|
| Authentication | `/api/users/register/` | Customer registration. |
| Authentication | `/api/users/login/` | User authentication. |
| Products | `/api/products/` | Product catalog and discovery. |
| Price Comparison | `/api/products/compare/` | Compare available product offers. |
| Price History | `/api/products/{id}/price-history/` | Retrieve historical prices. |
| Price Prediction | `/api/ai/price-prediction/` | Generate price forecasts. |
| Product Ranking | `/api/ai/rank/` | Rank product candidates. |
| Basket Optimization | `/api/ai/optimize-basket/` | Optimize multi-store shopping baskets. |
| Visual Search | `/api/ai/visual-search/` | Identify products from images. |
| Merchants | `/api/merchants/` | Merchant profile and store management. |
| Inventory | `/api/merchants/inventory/` | Manage product stock. |
| Offers | `/api/merchants/offers/` | Create and manage merchant offers. |
| Price Matching | `/api/price-match/` | Submit and resolve price-match requests. |
| Orders | `/api/orders/` | Create and manage customer orders. |
| Deal Lock | `/api/deals/lock/` | Request an eligible temporary price lock. |
| Administration | `/api/admin/analytics/` | Retrieve administrative analytics. |

> **Implementation note:** The endpoint paths above are illustrative API documentation entries. Replace them with the actual routes registered in your Django URL configuration before publishing.

### API Schema & Interactive Documentation

If the corresponding schema and documentation views are configured:

- **Swagger UI:** `/api/schema/swagger-ui/`
- **ReDoc:** `/api/schema/redoc/`
- **OpenAPI Schema:** `/api/schema/`

---

##  Installation & Setup

Follow these steps to run DealSphere locally.

### 1. Prerequisites

Install the following:

- Python 3.10 or later
- pip
- Git
- SQLite or PostgreSQL
- Redis (for background tasks and caching)
- Google Chrome (for browser extension testing)

### 2. Clone the Repository

### 3. Create a Virtual Environment

**Windows PowerShell:**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the project root.

Example:

```env
SECRET_KEY=replace-with-a-secure-secret-key
DEBUG=True

DATABASE_URL=sqlite:///db.sqlite3

REDIS_URL=redis://127.0.0.1:6379/0

ALLOWED_HOSTS=localhost,127.0.0.1
```

Use secure, deployment-specific values in production. Never commit real credentials, secret keys, or private API tokens.

### 6. Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Create an Administrator Account

```bash
python manage.py createsuperuser
```

### 8. Start the Development Server

```bash
python manage.py runserver
```

Open the application:

```text
http://127.0.0.1:8000/
```

Django's administrative interface, when enabled, is available at:

```text
http://127.0.0.1:8000/admin/
```

---

##  AI Model Setup

The AI engine contains the components responsible for product ranking, price forecasting, basket optimization, and visual product classification.

### Model Training

If the training script and required datasets are available:

```bash
python apps/ai_engine/train_models.py
```

### AI Components

| Model | Input | Output |
|---|---|---|
| ML Ranker | Product and merchant features | Product relevance scores |
| LSTM Price Predictor | Historical price sequences | Forecasted price trends |
| Basket Optimizer | Cart items, prices, fees, and delivery constraints | Optimized purchasing allocation |
| CNN Image Classifier | Product images | Predicted product category |
| Barcode Lookup | Barcode value | Matching catalog product |

### Dataset Preparation

The models require appropriate training and evaluation data.

Potential dataset requirements include:

- Product catalog records.
- Product prices and historical price observations.
- Product categories and image samples.
- Merchant inventory and availability.
- Delivery charges and estimated delivery times.
- Merchant reliability or fulfillment history.

Ensure that datasets are appropriately licensed and that training, validation, and test data are separated to prevent data leakage.

> **Important:** Model training commands, dataset locations, model checkpoints, and inference interfaces must match the actual implementation. Do not assume that a model is trained or available simply because its component is listed in the architecture.

---

##  Browser Extension Setup

DealSphere's Chrome extension is designed to provide shopping insights while users browse supported e-commerce websites.

### Installation

1. Open Google Chrome.
2. Navigate to `chrome://extensions/`.
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the `browser_extension/` directory.
6. Verify that the extension is enabled.
7. Open a supported shopping website to test the integration.

### Extension Architecture

| File | Responsibility |
|---|---|
| `manifest.json` | Declares extension metadata, permissions, and supported websites. |
| `background.js` | Handles background service-worker operations. |
| `content.js` | Integrates the DealSphere widget into supported web pages. |
| `popup.html` | Defines the extension popup interface. |
| `popup.js` | Handles popup interactions. |
| `styles.css` | Provides extension styling. |

### Supported Domains

```text
amazon.*
flipkart.com
myntra.com
ajio.com
nykaa.com
tatacliq.com
croma.com
meesho.com
```

Actual domain permissions and matching patterns should be defined in `manifest.json`.

---

## Security & Reliability

DealSphere handles customer accounts, merchant business information, product inventory, and shopping transactions. Security and data integrity are essential.

Recommended implementation considerations:

- Use Django authentication and role-based permissions.
- Validate merchant registration and GSTIN information using appropriate validation sources.
- Protect sensitive endpoints with authentication and authorization.
- Validate and sanitize incoming API data.
- Secure image uploads with file type and size restrictions.
- Use environment variables for secrets and credentials.
- Apply appropriate CSRF, CORS, and HTTPS configurations.
- Maintain audit logs for sensitive administrative and transaction operations.
- Use database transactions for order and inventory updates.
- Validate deal-lock expiration and prevent conflicting reservations.
- Apply rate limiting to sensitive endpoints.
- Protect price and inventory updates against unauthorized modifications.

---

##  Performance & Scalability

The architecture supports a modular approach to scaling the platform as customer activity and merchant participation grow.

Potential production considerations include:

- PostgreSQL for persistent transactional data.
- Redis for caching and temporary state.
- Celery for asynchronous model inference, data ingestion, and scheduled jobs.
- Django Channels for real-time updates where required.
- Database indexing for product, merchant, barcode, and price-history queries.
- Pagination and filtering for large product catalogs.
- Efficient model loading and inference.
- Monitoring and logging for API latency and application errors.

---

##  Future Enhancements

Potential areas for further development include:

- Personalized recommendation models based on shopper behavior.
- Advanced price-drop notifications.
- Geospatial search and store proximity ranking.
- Merchant demand forecasting.
- Automated competitor price monitoring.
- Improved multimodal product search.
- More advanced basket optimization algorithms.
- Real-time inventory synchronization.
- Personalized shopping alerts and deal recommendations.

