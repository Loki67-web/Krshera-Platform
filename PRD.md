# KRSHERA Product Requirements Document (PRD)

## 1. Product
**KRSHERA — AI-Powered Farming Platform**

KRSHERA is intended to be a unified digital platform that helps Indian farmers make better decisions and connect with agricultural services. The supplied project document describes crop suggestions, land analysis, equipment rental/sales, marketplace and supply-chain connections, farm-waste-to-bioenergy, an AI assistant, community support, financial tools, and future IoT/livestock capabilities.

## 2. Source of truth
This PRD is derived from `KRSHERA DOCUMENTATION.pdf` and the supplied V0 source code. The PDF states that the existing MVP is currently a V0 project using mock data and that full-stack development plus advanced AI/IoT integration are future plans.

## 3. Target users
- Small and medium-scale farmers in India.
- Local agricultural businesses and equipment suppliers.
- Buyers such as restaurants, processors, and local retailers.
- Agricultural experts and community participants.

## 4. Core problem
Farmers may lack convenient access to data-driven crop decisions, equipment, market connections, financial tools, and modern agricultural technology. KRSHERA aims to put these capabilities into one simple, mobile-friendly platform.

## 5. MVP goals
1. Provide a clear farmer dashboard.
2. Provide crop recommendation and AI-insight interfaces.
3. Provide an agricultural marketplace experience.
4. Provide supply-chain and bioenergy workflows.
5. Provide financial calculators and support information.
6. Provide a community area for farmer-to-farmer learning.
7. Provide multilingual and voice-assistant foundations.
8. Provide a small Next.js API layer that can later connect to real services.

## 6. Non-goals for this repository
- Real Aadhaar authentication.
- Real payment processing.
- Real IoT hardware control.
- Production-grade AI diagnosis.
- Real financial lending/insurance approval.
- Production marketplace settlement and logistics.

These capabilities are described in the project documentation as planned/future capabilities and should not be represented as live functionality in the README.

## 7. Key user journeys
### Crop recommendation
Farmer enters land size, soil type, water availability, and location → platform returns crop suggestions → farmer reviews the explanation.

### Marketplace
Farmer browses agricultural products/equipment → compares options → future version can connect buyers/sellers and logistics.

### Community
Farmer searches discussions → reads practical experiences → creates a post → likes/saves useful information.

### AI assistant
Farmer asks a farming or navigation question → assistant provides a response → future version can call a secure AI service.

## 8. Success criteria
- All navigation links resolve to valid routes.
- TypeScript typecheck passes.
- Production build passes.
- The application is responsive on mobile and desktop.
- No secrets are committed.
- README gives a beginner enough information to run, test, and deploy the project.

## 9. Future roadmap
- Authentication and role-based access.
- PostgreSQL database and Prisma ORM.
- Secure AI provider integration.
- Weather/satellite APIs.
- IoT ingestion and smart irrigation.
- Verified marketplace transactions and payments.
- Livestock image analysis.
- Offline-first mobile/PWA support.
