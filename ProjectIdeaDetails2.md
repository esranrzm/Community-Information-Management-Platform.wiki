## Project Proposal #2 – Esra Nur Özüm
> SWE 599
> Project Title: Community Knowledge Connect: An Inclusive Platform for Collective Information 
> Management

### 1. Background & Motivation
In many communities, valuable experiences and knowledge are shared informally — through 
social conversations, social media, or local gatherings. However, this information is often 
fragmented, lost, or duplicated, making it hard to manage and reuse effectively.

Similarly, during local events or initiatives (such as community improvement projects, neighborhood 
issues, or emergency situations), citizens generate a lot of information that is rarely organized or 
summarized for future benefit.

This project aims to design a system that helps manage and organize community knowledge through 
participation and collaboration — turning scattered ideas into structured and accessible information.

### 2. Project Aim
To develop a web-based, inclusive community information platform where users can share 
knowledge, discuss local topics, and automatically generate AI-based summaries that consolidate 
shared discussions into structured knowledge pieces.

### 3. Key Features and Functionality
#### 3.1 User-Generated Knowledge Spaces:
- Users can create or join topic spaces (e.g., “How to make homemade tomato paste”, “Ideas 
for earthquake safety”, or “Improving neighborhood recycling”).
- Each space contains posts, discussions, and comments.
#### 3.2 Information Summarization:
- Users can click a “Summarize Content” button to generate a short summary of all topic
using a language model API.
- This helps new visitors quickly understand the most discussed points, common methods, 
and shared experiences.
#### 3.3 Dynamic Updates:
- The system can refresh summaries when enough new information is added to a discussion, 
ensuring accuracy over time.
#### 3.4 Community Validation:
- Other members can react to or endorse summarized content (e.g., “This worked for me”, 
“Helpful tip”, “Needs correction”), creating a community-driven trust mechanism.
#### 3.5 Inclusivity and Accessibility:
- Simple, user-friendly design suitable for all demographics, including users with limited 
digital literacy.

### 4. User Roles
#### 4.1 Regular Users (Community Members):
- reate topic spaces or join existing ones.
- Share experiences, post solutions, or comment on others’ posts.
- View and endorse summaries to help refine community knowledge.
#### 4.2 Admins:
- Ensure that discussions remain respectful and relevant.
- Can archive/hide or remove inappropriate content.

### 5. Example Use Case Scenario
#### 5.1 Scenario: “Homemade Tomato Paste Production”
- A user named Ayşe from Balıkesir creates a new discussion space called “How to 
make tomato paste for winter.”
- Other users join the space and start sharing their methods — boiling techniques, 
storage tips, and ways to prevent spoilage.
- After several posts, a user clicks “Summarize Discussion.”
- The backend collects all entries and sends them to a summarization API, which 
returns a paragraph like:
##### “Most participants recommend boiling tomatoes for 45–60 minutes and sealing them in sterilized jars. Common challenges include mold growth during storage, for which users suggest adding a layer of olive oil.”
- New users visiting the space can immediately see this summary and understand the 
main consensus before reading all messages.
- Other users endorse the summary or comment if they think something is missing —
ensuring the information evolves with participation.