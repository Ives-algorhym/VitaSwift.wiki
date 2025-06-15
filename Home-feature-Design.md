🏠 HomeFeature: 

⸻

🧭 Subdomain Type

VitaSwift’s **HomeFeature** is a **Core Domain** responsible for rendering and managing resume content. This module follows DDD principles to define business boundaries and implementation roles clearly.

---

## 🧭 Subdomain Overview

- **Subdomain**: Home
- **Type**: Core Domain
- **Purpose**: Present the resume as a structured, modular interface
- **SwiftPM Module**: `Home`

---

## 🧱 Aggregates

| Aggregate Root | Description |
|----------------|-------------|
| `Resume`       | Central aggregate representing the user's full resume. Owns a collection of `ResumeSection` entities and defines the root boundary of resume-related operations. |

---

## 🔹 Entities

| Entity          | Description |
|------------------|-------------|
| `ResumeSection`  | Represents a logical group of resume data (e.g., Experience, Education, Skills). |
| `ExperienceItem` | Captures individual work experience, including job title, company, and date range. |
| `EducationItem`  | Describes academic background with institution, degree, and date range. |
| `SkillItem`      | Describes a specific skill and its proficiency level. |

---

## 🔸 Value Objects

| Value Object   | Description |
|----------------|-------------|
| `JobTitle`     | Encapsulates the title held in a work experience entry. |
| `DateRange`    | Represents a start and (optional) end date, used across multiple entities. |
| `SkillLevel`   | Enum-based object indicating proficiency in a skill (e.g., beginner, expert). |

---

## 💼 Use Cases

| Use Case             | Description |
|----------------------|-------------|
| `LoadResume`         | Load the user's resume from a local or remote source via repository. |
| `DisplaySection`     | Format and transform section data into UI-ready view models. |
| `UpdateSection`      | Replace or modify a specific resume section (future editable functionality). |
| `SortSections`       | Sort resume sections by configured or default display order. |

---

## 🛠 Domain Services

| Service Name              | Responsibility |
|---------------------------|----------------|
| `ResumeFormatterService`  | Converts raw `Resume` and `ResumeSection` data into displayable view models for the UI layer. |
| `SectionSortingService`   | Provides ordering logic for resume sections (e.g., move Education above Skills). |
| `LocalizationService`     | Adjusts text, date ranges, and formatting for the user’s locale (optional/extendable). |

---

## 📂 Repository Interface

| Repository Protocol | Description |
|----------------------|-------------|
| `ResumeRepository`   | Abstracts data storage/retrieval of `Resume` entities, allowing for local, remote, or mock implementations. |

---

## ✅ Summary of HomeFeature DDD Components

| Concept           | Component Name                 |
|-------------------|--------------------------------|
| **Aggregate Root**| `Resume`                       |
| **Entities**      | `ResumeSection`, `ExperienceItem`, `EducationItem`, `SkillItem` |
| **Value Objects** | `JobTitle`, `DateRange`, `SkillLevel` |
| **Use Cases**     | `LoadResume`, `DisplaySection`, `UpdateSection`, `SortSections` |
| **Domain Services**| `ResumeFormatterService`, `SectionSortingService`, `LocalizationService` |
| **Repository**    | `ResumeRepository`             |

---

This DDD layer powers the ViewModel layer in the MVVM architecture and connects to the `Coordinator` for navigation flow. The design supports future extensibility (editable resumes, dynamic sections) and aligns with enterprise architecture patterns.


# BDD

## 🧪 BDD: HomeFeature User Behaviors

---

### Feature: Load Resume

**As a** user  
**I want to** load my resume from storage  
**So that** I can view and manage my career information

#### Scenario: Successful load from a remote source

- **Given** a valid user account exists  
- **When** the user opens the app  
- **Then** the app loads the resume from the remote repository  
- **And** displays the resume sections in the configured order

---

### Feature: Display Resume Section

**As a** user  
**I want to** see each section of my resume clearly  
**So that** I can quickly review my experience, education, and skills

#### Scenario: Rendering Experience section

- **Given** the resume contains an Experience section  
- **When** the resume is loaded  
- **Then** the UI displays the Experience section with job titles, companies, and date ranges

---

### Feature: Update Resume Section

**As a** user  
**I want to** edit a specific section of my resume  
**So that** I can keep my information current

#### Scenario: Editing the Skills section

- **Given** the user navigates to the Skills section  
- **When** the user adds or removes a skill  
- **Then** the change is validated and persisted in the repository  
- **And** the view model updates to reflect the changes

---

### Feature: Sort Resume Sections

**As a** user  
**I want to** reorder resume sections  
**So that** my resume highlights what matters most

#### Scenario: Moving Education above Experience

- **Given** the resume has multiple sections  
- **When** the user drags the Education section above Experience  
- **Then** the `SectionSortingService` updates the order  
- **And** the UI reflects the new order immediately