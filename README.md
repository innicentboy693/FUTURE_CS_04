-

## 📖 task Overview

This project demonstrates a security assessment of a public REST API to identify common API security vulnerabilities. The objective was to analyze authentication mechanisms, authorization controls, data exposure risks, rate limiting implementation, and input validation practices.

The testing was performed using Postman as part of a Cyber Security Internship task.

---

## 🛠 Tools Used

* Postman
* Browser Developer Tools
* Public Demo APIs

---

## 🌐 API Tested

Primary API: JSONPlaceholder
[https://jsonplaceholder.typicode.com](https://jsonplaceholder.typicode.com)


---

## 🔍 Scope of Testing

The following endpoints were analyzed:

* GET /users
* GET /users/{id}
* POST /users

Security testing focused on:

* Authentication mechanisms
* Authorization checks
* Data exposure
* Rate limiting
* Input validation

---

## 🚨 Key Findings

### 1. Missing Authentication – High Severity

The API allows unrestricted access to user data without requiring authentication credentials.

### 2. Broken Access Control – High Severity

User records can be accessed by modifying the user ID in the endpoint without authorization validation.

### 3. Excessive Data Exposure – Medium Severity

Sensitive information such as email addresses and full address details are publicly exposed.

### 4. Missing Rate Limiting – Medium Severity

Repeated requests did not trigger any throttling or blocking mechanisms.

### 5. Lack of Input Validation – Medium Severity

The API accepts potentially malicious input without proper validation or sanitization.

---

## 📊 Risk Summary

* Missing Authentication – High
* Broken Access Control – High
* Excessive Data Exposure – Medium
* Missing Rate Limiting – Medium
* Lack of Input Validation – Medium

---

## 🛡 Recommendations

* Implement JWT or OAuth-based authentication
* Enforce Role-Based Access Control (RBAC)
* Apply data minimization principles
* Introduce request rate limiting (HTTP 429 protection)
* Validate and sanitize all input data

---

## 📌 Important Note

JSONPlaceholder is a public demo API designed for learning and testing purposes. However, the identified weaknesses reflect common real-world API security risks if deployed in production systems.

---

## 🎯 Conclusion

This project highlights the importance of implementing strong authentication, proper authorization, input validation, and rate limiting to protect APIs from security threats.# FUTURE_CS_04
