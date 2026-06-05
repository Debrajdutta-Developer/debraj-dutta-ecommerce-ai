# Project Structure

## Directory Layout

```
debraj-dutta-ecommerce-ai/
│
├── frontend/                      # Next.js React Frontend
│   ├── src/
│   │   ├── app/                   # App router pages
│   │   ├── components/            # Reusable components
│   │   ├── styles/                # Global styles
│   │   ├── utils/                 # Helper functions
│   │   └── hooks/                 # Custom React hooks
│   ├── public/                    # Static assets
│   └── package.json
│
├── backend/                       # Express.js API Server
│   ├── src/
│   │   ├── routes/                # API routes
│   │   ├── controllers/           # Business logic
│   │   ├── models/                # Database models
│   │   ├── middleware/            # Express middleware
│   │   ├── services/              # Business services
│   │   └── config/                # Configuration files
│   └── package.json
│
├── ai-services/                   # Python AI/ML Services
│   ├── services/
│   │   ├── recommendation/        # Recommendation engine
│   │   ├── nlp/                   # NLP services
│   │   ├── chatbot/               # AI chatbot
│   │   └── image_processing/      # Image services
│   ├── api/                       # FastAPI endpoints
│   ├── requirements.txt           # Python dependencies
│   └── app.py                     # Entry point
│
├── docker/                        # Docker Configuration
│   ├── docker-compose.yml         # Compose configuration
│   ├── Dockerfile.backend
│   ├── Dockerfile.frontend
│   └── Dockerfile.ai
│
├── docs/                          # Documentation
│   ├── API.md                     # API documentation
│   ├── AI_SERVICES.md             # AI services guide
│   └── PROJECT_STRUCTURE.md       # This file
│
├── README.md                      # Main documentation
├── CONTRIBUTING.md                # Contribution guidelines
├── LICENSE                        # MIT License
└── .gitignore                     # Git ignore rules
```

## Key Integration Points

1. **Frontend → Backend**: REST API via axios/fetch
2. **Backend → AI Services**: HTTP requests to Python FastAPI
3. **Backend → Database**: Mongoose ODM for MongoDB
4. **Payment Processing**: Stripe/PayPal integration
5. **Authentication**: JWT tokens
