# 📦 ShopLite Case Study: “The Staging Secret That Broke Production”

## 📖 Scenario Overview
ShopLite is an e-commerce platform preparing for a major sale weekend. During deployment, a developer accidentally configured the **production environment to use staging database credentials**. As a result, live product data was overwritten with test data.

Although the team successfully rolled back the changes, the incident caused:
- Temporary downtime
- Loss of customer trust
- Operational and reputational risk

This case study explains **what went wrong**, and how **environment-aware builds and secure secrets management** could have prevented the issue.

---

## ❌ What Went Wrong

### 1. Improper Environment Separation
- Production and staging environments were not strictly isolated
- The application had no safeguards to prevent staging credentials from being used in production
- Environment variables were reused or misconfigured during deployment

### 2. Unsafe Secrets Handling
- Database credentials were manually managed
- No centralized secrets manager was used
- High chance of human error during a high-pressure deployment

### 3. Missing Validation & Safeguards
- No runtime checks to verify correct environment configuration
- Production allowed connections to non-production databases

---

## ✅ How Environment-Aware Builds Could Have Prevented This

### Separate Environment Configuration Files
The project maintains **distinct environment files**:

```bash
.env.development
.env.staging
.env.production
