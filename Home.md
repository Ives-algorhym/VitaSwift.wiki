# VitaSwift Design

VitaSwift is a modular SwiftUI app that presents your resume and enables AI-powered interactions. 

This document outlines the design strategy using:

	•	✅ Behavior-Driven Development (BDD) to describe features from the user’s perspective
	•	🧠 Domain-Driven Design (DDD) to define architectural boundaries and team language




## BDD: Behavior-Driven Development

🔍 User Goals & Scenarios
| **Feature**            | **Behavior**                                                                 |
|------------------------|------------------------------------------------------------------------------|
| Resume Viewer          | Users can explore a clean, sectioned view of their resume                   |
| AI Prompt Playground   | Users enter questions and see AI-powered responses                          |
| Prompt History         | Users reuse past prompts and tap to copy or re-send                         |
| Onboarding             | New users walk through setup and resume customization *(planned)*           |



## 🧠 DDD: Domain-Driven Design
VitaSwift’s architecture is centered around the domain of Resume Presentation & AI Interaction. It separates functionality into bounded contexts for clear responsibility, scalability, and testability.