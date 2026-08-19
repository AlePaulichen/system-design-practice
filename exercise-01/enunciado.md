# Exercise 01 — Design a URL Shortener (e.g., bit.ly / TinyURL)

## Role & Difficulty
- **Target Role:** Senior Software Engineer
- **Difficulty:** Medium
- **Estimated Duration:** 45–60 minutes

---

## Problem Statement

You are asked to design a **URL Shortening Service** similar to bit.ly or TinyURL.

The service must allow users to submit a long URL and receive a short, unique alias (e.g., `https://short.ly/aB3kXp`). When someone visits the short URL, they should be **instantly redirected** to the original long URL.

---

## High-Level Expectations

- The system must support **high read throughput** — redirects happen far more frequently than URL creation.
- **Latency is critical:** redirects must be near-instantaneous (< 100ms p99).
- The service must be **globally available** with high uptime (99.99% SLA).
- Short codes must be **unique** and **collision-free**.
- The system should scale to handle **internet-scale traffic**.

---

## Out of Scope (for this exercise)

- User authentication and accounts (unless you choose to include it in functional requirements)
- Analytics dashboard (mention it, but do not design it in depth)
- Billing / monetization

---

## Your Task

Follow the **5-Step Framework** in your `resolucao.md` file:

1. **STEP 1 — Requirements Definition** (Functional & Non-Functional)
2. **STEP 2 — Capacity Estimation** (DAU/MAU, RPS, Storage, Bandwidth)
3. **STEP 3 — API Design** (endpoints, request/response specs)
4. **STEP 4 — High-Level Design** (architecture, data flow, components)
5. **STEP 5 — Deep Dive** (DB selection, data modeling, caching, bottlenecks)

> **Start with STEP 1.** The interviewer will review each step before you proceed to the next.

---

*Good luck, candidate. The interviewer is watching.*
