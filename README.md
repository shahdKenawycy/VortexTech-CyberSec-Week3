# VortexTech CyberSec Week 3

## Basic Security Audit of OWASP Juice Shop

This project is part of the VortexTech Cyber Security Internship Program - Week 3.

## Project Overview

This project focuses on performing a basic security audit on OWASP Juice Shop, a deliberately vulnerable web application created for security training and practice.

The audit was performed in a controlled local environment to identify common web application security issues.

## Tools Used

- Docker Desktop
- OWASP Juice Shop
- OWASP ZAP
- Browser Developer Tools

## Audit Process

The security audit included:

- Running OWASP Juice Shop locally using Docker.
- Exploring the application manually.
- Inspecting network requests and responses using Browser Developer Tools.
- Performing an automated scan using OWASP ZAP.
- Documenting security findings, impacts, and remediation recommendations.

## Findings

The audit identified the following security findings:

- Content Security Policy (CSP) Header Not Set
- Cross-Domain Misconfiguration
- Timestamp Disclosure - Unix
- Modern Web Application

## How to Run

Install Docker Desktop, then run:

docker pull bkimminich/juice-shop

docker run -d -p 3000:3000 bkimminich/juice-shop

Open:

http://localhost:3000

## Author

Shahd Kenawy
