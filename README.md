# 🛡️ Syphio Rules | The Advanced Shopify Liquid Linter

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Rules Count: 1500+](https://img.shields.io/badge/Rules_Count-1500%2B-success.svg)
![Shopify Plus Ready](https://img.shields.io/badge/Shopify-Plus_Ready-black.svg?logo=shopify)

Syphio establishes the definitive standard for Shopify Plus theme auditing, extending significantly beyond the capabilities of conventional tools like Theme Check. Engineered for uncompromising quality, Syphio enforces rigorous security, pristine code architecture, and unparalleled performance.

## 💎 Core Value Proposition

Syphio is indispensable for modern, high-performance Shopify development, offering advanced capabilities designed for elite engineering teams:

1. **Liquid Runtime Analysis:** Deep, static and simulated runtime evaluation of Liquid constructs to identify complex bottlenecks and logical flaws that standard linters miss.
2. **Security Hardening:** Enterprise-grade detection of vulnerabilities, including hardcoded credentials, data exposure risks, and unsafe redirection vectors, ensuring absolute theme integrity.
3. **Core Web Vitals Optimization:** Proactive identification of render-blocking scripts, suboptimal asset delivery, and structural inefficiencies that degrade crucial Core Web Vitals metrics.

## 🏗️ Repository Architecture

Our rigorous rule definitions are systematically organized to facilitate navigation and integration:

- [**📁 Liquid**](./Liquid/) - Rules enforcing best practices in Liquid syntax, logic, and runtime efficiency.
- [**📁 Performance**](./Performance/) - Strict guidelines for DOM size, asset loading, and execution speed.
- [**📁 Security**](./Security/) - Vital checks for data protection, authentication, and safe API utilization.

*(Note: The links above map directly to the specialized directories containing our rule catalogs.)*

## 🔍 Rule Example: `SYP-LIQ-003`

Every Syphio rule is meticulously documented to provide immediate, actionable intelligence.

**Title:** Avoid redundant loop iterations with `limit` and `offset`.
**Category:** Liquid / Performance

**❌ Suboptimal**
```liquid
{% for product in collections.frontpage.products %}
  {% if forloop.index <= 4 %}
    {% render 'product-card', product: product %}
  {% endif %}
{% endfor %}
```

**✅ Optimized**
```liquid
{% for product in collections.frontpage.products limit: 4 %}
  {% render 'product-card', product: product %}
{% endfor %}
```

## 🚀 CLI Engine (Coming Soon)

The rules documented within this repository are not merely theoretical guidelines; they fuel the proprietary core of the **Syphio CLI**. Our upcoming command-line interface will execute comprehensive, automated audits across your entire Shopify development workflow, embedding our superior standards directly into your local environment and CI/CD pipelines.

## 🔗 Request Access

Elevate your Shopify Plus development to the highest echelon of performance and security.

👉 **[Request Access to the Beta](https://syphio.io)**
