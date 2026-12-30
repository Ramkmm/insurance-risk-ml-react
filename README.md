🏠 Open-Access, Explainable Property & Climate Risk Scoring Engine

Real-time property risk assessment and dynamic underwriting API powered by XGBoost, SHAP feature explainability, FastAPI, and React.

🚀 Live Links & Demo Video

• 🎥 2-Minute Video Walkthrough: Watch Demo on YouTube
• 🌐 Primary Live Web App: https://houseinsurancerisk.site
• 🔑 Reviewer Quick Login: Email demo@test.com (or click Register to create an instant test account)
• ⚡ Vercel Mirror: vercel.app
• ⚙️ Backend API (Render): onrender.com
• 📘 Interactive Swagger Docs: onrender.com

🎯 Why This Project Matters

Legacy actuarial software (e.g., Verisk/ISO) relies on slow batch rules and opaque "black-box" pricing, while enterprise aerial-imagery platforms (e.g., Cape Analytics) are priced exclusively for Tier-1 US carriers.
Mid-market insurers, lenders, and emerging markets—especially across India and South Asia—lack fast, affordable, and regulator-compliant pre-policy risk infrastructure. This engine solves that gap by delivering:
• Sub-second risk scoring via a lightweight REST API (POST /predict).
• Per-property feature explainability, showing exact risk drivers behind every score (e.g., Location Risk, Past Claims, House Age) to satisfy underwriting transparency standards.
• End-to-end full-stack architecture ready for MGA, broker, or embedded-insurance integration.

🧠 Technical Stack & Architecture

• ML & Explainability: Python, XGBoost, Feature Importance Attribution, Scikit-Learn
• Backend API: FastAPI, Uvicorn, JWT Authentication, MongoDB
• Frontend: React, Vite
• Deployment & Infra: Docker, Render (API), Vercel (Frontend), GitHub Actions CI/CD
Show Code
Download diagram SVG

🧪 Demo Flow

1. Open the live web app at houseinsurancerisk.site.
2. Sign in with demo@test.com (or register a quick demo account).
3. Enter five property attributes (House Age, Location Risk, Roof Type, Past Claims, Property Value) and click Calculate risk.
4. Inspect the real-time Predicted Risk Score, Risk Tier (Low / Medium / High), Illustrative Annual Premium (₹), and Feature Importance Breakdown.

🗺️ 12-Month R&D Roadmap

• RAG & Multi-Agent Underwriting (LangGraph): Add Retrieval-Augmented Generation for policy and property inspection documents orchestrated via LangGraph (1:27).
• Granular Emerging-Market Geospatial Layers: Integrate open flood, heat-stress, and regional building-code datasets tailored for Indian urban and semi-urban districts.
• Open Actuarial Benchmark: Publish anonymized validation benchmarks comparing lightweight gradient-boosted models against traditional static tariff tables.
