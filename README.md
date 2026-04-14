# API Security Risk Analysis – JSONPlaceholder

## Project Overview
This project is a security analysis of a public REST API (JSONPlaceholder).  
The goal is to identify common API security vulnerabilities, understand their impact, and suggest proper mitigation techniques.

The analysis was performed using **Postman** by testing different HTTP methods such as GET, POST, and PUT.

---

## Objectives
- To analyze API behavior and response structure  
- To identify common security vulnerabilities in REST APIs  
- To understand risks like unauthorized access, lack of validation, and no rate limiting  
- To document findings in a structured report  

---

## API Used
- **Name:** JSONPlaceholder  
- **Type:** REST API  
- **Base URL:** https://jsonplaceholder.typicode.com  
- **Purpose:** Fake online REST API for testing and prototyping  

---

## Tools Used
- Postman (API testing)  
- Web Browser (response inspection)  
- JSONPlaceholder API  
- Screenshot tools for documentation  

---

## Test Cases Performed

### 1. GET /users
- Tested access to user data without authentication  
- Observed full user details exposed publicly  

### 2. GET /posts
- Retrieved all posts without authorization restrictions  

### 3. POST /posts
- Sent test data including malicious input (XSS-style script)  
- API accepted input without validation  

### 4. PUT /posts/1
- Modified existing data without authentication checks  

### 5. Rate Limiting Test
- Sent multiple rapid requests  
- No blocking or throttling observed  

---

## Key Security Findings
- No Authentication required  
- No Authorization controls  
- Excessive data exposure  
- No input validation  
- No rate limiting or request throttling  
- Missing security headers  

---

## Security Risks Summary
These issues can lead to:
- Unauthorized data access  
- Data leaks and privacy issues  
- API abuse and denial-of-service attacks  
- Injection vulnerabilities  

---

## Recommendations
- Implement authentication (API keys / JWT / OAuth)  
- Apply role-based access control (RBAC)  
- Validate and sanitize all inputs  
- Enable rate limiting and throttling  
- Use HTTPS and security headers  
- Limit exposed data fields  

---

## Report
A detailed PDF report is included in this repository with:
- API analysis  
- Postman screenshots  
- Security risk explanations  
- Mitigation strategies  

---

## Evidence
Screenshots of Postman API testing are included in the `/screenshots` folder.

---

##  Author
Raif

---
