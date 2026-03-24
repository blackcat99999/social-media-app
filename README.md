# Real-Time Social Media Mobile Platform

A feature-rich, full-stack mobile application built with React Native, providing a seamless social experience with high-level security and scalable media management.

---

## Overview
This project is a high-performance social ecosystem for Android and iOS. It features complex user interactions—including real-time chat, dynamic feed updates, and nested commenting—all secured by a modern security layer that protects against automated attacks and abuse.

## Key Features
* **Full Social Suite:** Support for post creation, likes, and nested comments with real-time updates.
* **Instant Messaging:** Direct user-to-user chat functionality powered by a RESTful Express backend.
* **Next-Gen Security:** Integrated **Arcjet** to implement smart rate-limiting and shield the API from bots and scrapers.
* **Unified Auth:** Secure, frictionless user onboarding and session management using **Clerk**.
* **Media Handling:** Optimized image and video uploads with on-the-fly transformations via **Cloudinary**.

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Mobile** | React Native (Expo/CLI) |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB (Mongoose) |
| **Auth** | Clerk |
| **Security** | Arcjet (Bot Detection & Rate Limiting) |
| **Storage** | Cloudinary |

## Architecture Highlights
* **Security-First API:** Unlike standard local rate-limiters, I implemented **Arcjet** to analyze request fingerprints, successfully blocking automated scripts and preventing API exhaustion.
* **Data Persistence:** Architected a MongoDB schema designed for rapid social queries, utilizing indexing to maintain performance during high-volume "like" and "comment" interactions.
* **Media Optimization:** Leveraged Cloudinary's CDN to serve responsive images, reducing mobile data consumption and improving app load times.

---

## Installation & Setup

### Prerequisites
* Node.js & npm/yarn
* Expo Go (for mobile testing)
* MongoDB Connection String
* API Keys for: Clerk, Cloudinary, and Arcjet

### Quick Start
1. **Clone & Install**
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
   npm install