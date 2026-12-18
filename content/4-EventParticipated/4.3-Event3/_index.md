---
title: "Event 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City

### The Challenge & Workflow (90 Minutes with Kiro + AgentWorks)

* **Goal:** Build a complete e-commerce web shop for refurbished laptops, phones, and tablets based on the requirements and seed data in `kenzy-tran/take-ownership-challenge`, following the required tech stack and test criteria within 90 minutes.
* **How I approached it:**
  * Used **AgentWorks** inside Kiro right at the start to analyze the requirements and generate `agentworks-docs/requirements.md` and `execution-plan.md` before writing code.
  * Worked through the plan step by step—backend first, then frontend and tests—while committing progress to GitHub along the way.

### What I Built

* **Backend (FastAPI + SQLAlchemy Core + SQLite):**
  * Managed dependencies with `uv` and ran `app/seed.py` to load the 10 sample devices into SQLite.
  * Built the `products` and `orders` API routes, and separated out the shipping fee and stock validation logic (`rules/shipping.py`, `rules/stock.py`).
  * Added pytest unit tests in `backend/tests/test_rules.py` to verify the business rules.
* **Frontend (React + TypeScript + Vite):**
  * Implemented the full customer flow: `Home`, `Product` detail, `Cart`, `Checkout`, and order `Confirmation`.
  * Also built the admin pages (`AdminProducts` and `AdminOrders`) along with unit tests in `frontend/tests/unit.test.tsx`.

### Key Takeaway
Building under a 90-minute timer showed me how fast Kiro and AgentWorks can scaffold both a FastAPI backend and a React frontend. At the same time, AI only speeds up the coding part—I still had to read the requirements carefully, double-check the generated routes and stock/shipping rules, and test each page myself to make sure everything worked before submitting.

---

## Event Participation Evidence

![Ảnh tham gia sự kiện](/images/4-EventParticipated/event3-1.jpg)
![Ảnh tham gia sự kiện](/images/4-EventParticipated/event3-2.jpg)