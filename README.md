# Raj Patel

Computer Engineering student at U.V. Patel College of Engineering, Ganpat University (2023–2027), CGPA 8.35. I build full-stack systems in Java/Spring Boot and React, mostly around event-driven backends and AI-assisted tooling.

Mehsana, Gujarat, India
rajpatel230106@gmail.com | [LinkedIn](https://linkedin.com/in/raj-patel-ba0172344) | [LeetCode](https://leetcode.com/rajpatel_23)

## Projects

### PullCode — AI-Powered Code Review Platform
*Java, Spring Boot, React.js, Apache Kafka, PostgreSQL, Redis, Docker — May 2026 to present*
[github.com/rajpatel-eng/pullcode-backend](https://github.com/rajpatel-eng/pullcode-backend)

- JWT + OAuth2 (GitHub/Google) auth with an IAM-based role structure
- Moved the review pipeline to Kafka so submission, AI processing, and notifications run as decoupled stages instead of one blocking flow
- Multi-provider webhook support (GitHub, GitLab, Bitbucket) with HMAC signature verification
- CLI tool with token-based auth for pushing code for review from the terminal
- SHA-256 file hashing to skip re-reviewing unchanged files between commits
- Multiple AI providers wired in with retry/backoff so one outage doesn't take down the pipeline
- Server-Sent Events for live review progress, with AI feedback auto-posted as inline GitHub PR comments
- Analytics dashboard to compare model performance and monitor system health

### Dynamic QR & Face Matching Attendance System
*Java, Spring Boot, Thymeleaf, Python, MySQL, Redis, Cloudinary, Docker — Dec 2025 to Mar 2026*
[github.com/rajpatel-eng/smart-attendance](https://github.com/rajpatel-eng/smart-attendance/) · [Live](https://smart-attendance-k7n4.onrender.com/)

- Role-based JWT auth for Admin, Teacher, and Student accounts
- Redis-enforced single-device sessions to stop shared logins
- Time-bound, AES-encrypted QR codes so a screenshot can't fake attendance
- Python microservice (called via Spring WebFlux WebClient) for face liveness and matching
- Cloudinary for photo storage, iText 8 for PDF reports, Brevo for OTP emails
- Dockerized, deployed on Render.com

## Skills

**Languages:** Java, Python, C, C++, JavaScript, Kotlin, SQL
**Frameworks:** Spring Boot, Spring Security, Spring WebFlux, Thymeleaf, React.js
**Databases:** MySQL, PostgreSQL, Redis
**Tools:** Git, Docker, Apache Kafka, AWS (EC2, ELB), Postman
**Concepts:** REST API design, microservices, event-driven architecture, system design, OOP, DSA

## LeetCode

![LeetCode stats](https://leetcard.jacoblin.cool/rajpatel_23?theme=dark&font=Karla&ext=heatmap)

250+ problems solved across data structures, algorithms, and common patterns.

## Certifications

- Skill India – Python Programming Certificate, Ministry of Electronics & IT, Government of India
- Certificate of Participation, AI Impact Summit 2026 (Mission Upskill India, Pre-Summit Event) – HCL GUVI, Jan 2026
