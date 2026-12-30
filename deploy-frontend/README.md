# BenefitFinder India — Frontend Deployment Bundle

This folder (`deploy-frontend/`) is a standalone static deployment bundle wired to `https://adsfsd.vercel.app`.

## Deploy Options
- **Vercel**: Set Root Directory to `deploy-frontend` (or upload this folder as a standalone repo), Framework Preset `Other`, Output Directory `dist`.
- **Netlify Drop**: Drag and drop `deploy-frontend/dist/` into Netlify.
- **Docker**: `docker build -t benefitfinder-frontend . && docker run -p 8080:80 benefitfinder-frontend`
