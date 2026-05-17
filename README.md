# AgriLink Salone

AgriLink Salone is a mobile-responsive, lightweight **Digital Public Good (DPG)** web application designed specifically for smallholder farmers in Sierra Leone. It delivers real-time, actionable value by bridging the gap between local farmers and vital agricultural data—including localized market prices, tailored weather forecasts, and expert agro-advisories.

This platform directly aligns with and supports the United Nations Sustainable Development Goals: **SDG 1 (No Poverty)**, **SDG 2 (Zero Hunger)**, **SDG 9 (Innovation)**, and **SDG 13 (Climate Action)**.

---

## Live Features

The platform is designed to be highly functional, with every interactive element providing immediate, descriptive feedback to the user:

* **Live Market Prices:** Tracks hourly and daily price updates for core commodities across major Sierra Leonean hubs (e.g., Rice in Freetown, Cassava in Bo, Vegetables in Makeni). Farmers can instantly trigger localized SMS alert simulations.
 5-Day Weather Forecast:** Offers localized regional forecasts (Port Loko, Kenema, Kailahun, Bombali) coupled with specific, actionable farming risk assessments (e.g., flood/drought risks and ideal spraying windows).
   Expert Farming Advisory:** Interactive cards providing field-tested instructions on organic composting, natural pest control (such as neem leaf solutions for fall armyworm), and low-cost drip irrigation techniques.
  Farmer Support Hotline:** Integrated direct callback requests linking smallholders directly with regional agricultural agents for bulk market matching and technical assistance.

Architecture & Tech Stack

To ensure maximum accessibility across rural areas with low-bandwidth environments, the application is intentionally built to be zero-dependency, ultra-lightweight, and fast-loading.

* **Frontend:** Semantic HTML5
* **Styling:** Modern, responsive CSS3 using Flexbox, CSS Grid, Media Queries, and a unified agricultural color palette (`#1b4332` Deep Earth, `#f4a261` Warm Sand).
* **Interactivity:** Pure Vanilla JavaScript (ES6+) encapsulated within an Immediately Invoked Function Expression (IIFE) to prevent global scope pollution.
* **Performance Optimization:** * No external frameworks or bulky heavy-weight libraries (React, Bootstrap, Tailwind, etc.).
    * Responsive scaling utilizing native `viewport-fit=cover` and fluid font metrics for seamless rendering on entry-level smartphones up to desktop screens.

---
File Structure

```text
├── index.html       # Single-file monolith containing HTML markup, embedded CSS layout, and JS logic
└── README.md        # Documentation guide for developers and maintainers
