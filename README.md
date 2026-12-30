🏠 Open-Access, Explainable Property & Climate Risk Scoring Engine

Real-time property risk assessment and dynamic underwriting API powered by XGBoost, SHAP feature explainability, FastAPI, and React.

🚀 Live Links & Interactive API

• Primary Live Web App: https://houseinsurancerisk.site
• Vercel Mirror: vercel.app
• Backend API (Render): onrender.com
• Interactive Swagger API Docs: onrender.com
Reviewer Quick-Test Note: (Optional: Add a pre-created test login here, e.g., Email: demo@test.com / Password: Demo@1234, so reviewers can test /predict in 10 seconds without signing up).

🎯 Why This Project Matters

Legacy actuarial software (e.g., Verisk/ISO) relies on slow batch rules and opaque "black-box" pricing, while enterprise aerial-imagery platforms (e.g., Cape Analytics) are priced exclusively for Tier-1 US carriers.
Mid-market insurers, lenders, and emerging markets—especially across India and South Asia—lack fast, affordable, and regulator-compliant pre-policy risk infrastructure. This engine solves that gap by delivering:
• Sub-second risk scoring via a lightweight REST API (POST /predict).
• Per-property SHAP feature explainability, showing exact risk drivers behind every score and premium rate to satisfy underwriting transparency standards.
• End-to-end full-stack architecture ready for MGA, broker, or embedded-insurance integration.

🧠 Technical Stack & Architecture

• ML & Explainability: Python, XGBoost, SHAP (feature importance & local attribution), Scikit-Learn
• Backend API: FastAPI, Uvicorn, JWT Authentication, MongoDB
• Frontend: React, Vite
• Deployment & Infra: Docker, Render (API), Vercel (Frontend), GitHub Actions CI/CD
Show Code
Download diagram SVG

🧪 Demo Flow

1. Open the live web app at houseinsurancerisk.site.
2. Sign in (or register a quick demo account).
3. Enter property attributes (valuation, construction, location/hazard inputs) and click Calculate Risk.
4. Inspect the real-time Risk Score, Risk Tier (Low / Medium / High), Illustrative Annual Premium, and Per-Property Feature Importance.

🗺️ 12-Month R&D Roadmap

• Granular Emerging-Market Geospatial Layers: Integrate open flood, heat-stress, and regional building-code datasets tailored for Indian urban and semi-urban districts.
• Batch Portfolio Scoring & Webhooks: Add asynchronous bulk underwriting endpoints for regional insurers and micro-finance lenders.
• Open Actuarial Benchmark: Publish anonymized validation benchmarks comparing lightweight gradient-boosted models against traditional static tariff tables.
