# Raj Patel

Computer Engineering student at U.V. Patel College of Engineering, Ganpat University (2023–2027), CGPA 8.35. I build full-stack systems in Java/Spring Boot and React, with a focus on AI-assisted tooling and data pipelines.

Mehsana, Gujarat, India
rajpatel230106@gmail.com | [LinkedIn](https://linkedin.com/in/raj-patel-ba0172344) | [LeetCode](https://leetcode.com/rajpatel_23)

## Projects

### AssessMate — Online Assessment Platform with AI Question Generation
*Java, Spring Boot, React, PostgreSQL, Gemini API, TensorFlow.js, Judge0, Docker — Jul 2026 to Nov 2026*
[GitHub](<!-- add repo link -->) · [Live](<!-- add live link -->)

- Separate Host, Candidate, and Admin roles: hosts create timed exams, candidates join with a code, and results and analytics appear after submission
- Gemini API generates questions from a topic, image, or PDF and gives candidates feedback on weak topics, with checks against prompt injection through candidate answers
- Coding questions run through Judge0 (Python, Java, C, C++, JavaScript) and are graded against test cases; submissions are restricted to the candidate's own exam session
- Browser-based proctoring with TensorFlow.js (face and object detection), tab-switch and audio detection, with events logged for host review
- JWT with token revocation, role-based access, OTP email verification, and rate limiting on login and OTP requests
- Frontend deployed with GitHub Actions, backend with Docker

### Olist E-commerce ETL Pipeline
*Python, Pandas, SQLAlchemy, MySQL — Nov 2026*
[GitHub](<!-- add repo link -->)

- Batch ETL pipeline that loads 4 Olist CSV files (~245K rows) into MySQL; full run finishes in ~42 seconds
- Pandas cleaning (type conversion, duplicate removal, null handling) plus data quality checks that block a table from loading if keys are null/duplicated or prices are negative
- Incremental loading via a staging table and `INSERT IGNORE` inside a transaction, so re-runs insert 0 duplicate rows
- File and console logging; if one table fails, the others still load and the pipeline exits with an error code
- SQL analysis (joins, GROUP BY, window function `RANK`) showing Alagoas has the highest share of late deliveries (~24%)

### Dynamic QR & Face Matching Attendance System
*Java, Spring Boot, Thymeleaf, Python, Flask, MySQL, Redis, Cloudinary, Docker — Dec 2025 to Mar 2026*
[github.com/rajpatel-eng/smart-attendance](https://github.com/rajpatel-eng/smart-attendance/) · [Live](https://smart-attendance-k7n4.onrender.com/)

- Role-based JWT auth for Admin, Teacher, and Student accounts
- Redis-enforced single-device sessions: a new login kicks out the old session, stopping shared logins
- Time-bound, AES-encrypted QR codes so a screenshot or reused code can't fake attendance
- Role-specific dashboards: Admins manage college structure and bulk-upload students, Teachers create sessions and download PDF attendance reports
- Python microservice (called via Spring WebFlux WebClient) for face liveness and matching
- Cloudinary for photo storage, iText 7 for PDF reports, Brevo for OTP emails
- Dockerized, deployed on Render.com

### Face Match Service (Smart Attendance)
*Python, Flask, InsightFace, OpenCV, dlib, NumPy — Dec 2025 to Mar 2026*
[GitHub](<!-- add repo link -->) · [Live](<!-- add live link -->)

- Flask REST service that takes a stored photo and a selfie and returns a similarity score using InsightFace embeddings and cosine similarity
- Liveness checks with OpenCV and dlib (sharpness, texture, facial landmarks) to reject printed or screen photos
- Lazy-loaded models and capped thread counts so it runs on a CPU-only free-tier instance

## Skills

**Languages:** Java, Python, JavaScript, SQL
**Frameworks & Libraries:** Spring Boot, Spring Security, Spring WebFlux, Thymeleaf, React.js, Flask, Pandas, NumPy, , OpenCV
**Databases:** MySQL, PostgreSQL, Redis
**Tools:** Git, GitHub Actions, Docker, AWS (EC2, ELB), Postman
**Concepts:** REST API design, ETL, DBMS, OOP, DSA

## LeetCode

![LeetCode stats](https://leetcard.jacoblin.cool/rajpatel_23?theme=dark&font=Karla&ext=heatmap)

275+ problems solved across data structures, algorithms, and common patterns.

## Certifications

- Skill India – Python Programming Certificate, Ministry of Electronics & IT, Government of India
- Certificate of Participation, AI Impact Summit 2026 (Mission Upskill India, Pre-Summit Event) – HCL GUVI, Jan 2026
