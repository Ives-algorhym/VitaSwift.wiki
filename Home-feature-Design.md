🔍 Step 1: Define the Domain (DDD - Ubiquitous Language)

Domain: Personal Resume Viewer & AI Assistant
Subdomains:

• Resume Presentation (main/responsible for showcasing your resume)

• Prompt Interaction (secondary/responsible for asking AI for resume feedback or enhancements)

• User Customization (optional for later — theme, section reorder, etc.)


🧠 Step 2: Identify the Core Aggregates (DDD)

• Resume

• name: String

• title: String

• summary: String

• experience: [WorkExperience]

• education: [Education]

• skills: [Skill]

• UserSettings (optional)