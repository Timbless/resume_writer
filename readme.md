# AI Resume Writer

## Goal

Build a Python application that helps a user tailor a resume for a specific job.

The user will:

1. Paste a company job title and job description.
2. Upload their experience, projects, and optional old resume.
3. Let the system analyze both sides.
4. Ask AI to generate a role-specific resume.
5. Export the final result into a clean PDF.

This project should not let AI invent experience. The system should store structured user data first, then ask the model to rewrite and prioritize only verified facts.

## Main Features

- Upload user experience and project information.
- Paste a job title and job description.
- Extract key requirements from the job posting.
- Match user experience and projects to the target role.
- Generate a tailored resume with AI.
- Review the generated content before export.
- Render the final resume as HTML and PDF.

## Recommended Tech Stack

- Backend: FastAPI
- Database: PostgreSQL
- ORM: SQLModel or SQLAlchemy
- Validation: Pydantic
- File parsing: pypdf, python-docx
- Templates: Jinja2
- PDF rendering: WeasyPrint
- AI provider: OpenAI or Azure OpenAI
- Background jobs: Celery or Dramatiq later if needed

## High-Level Architecture

The application can be built as one Python service first.

### Inputs

User data:

- personal info
- work experience
- projects
- skills
- education
- optional old resume file

Company data:

- job title
- company name
- job description
- optional extra requirements

### Core Modules

1. Ingestion module
	 - Accept uploads and plain text input.
	 - Extract text from PDF or DOCX.
	 - Normalize data into a structured candidate profile.

2. Candidate profile module
	 - Store the user's experience, projects, skills, and education.
	 - Keep this as the source of truth.

3. Job analysis module
	 - Parse the job description.
	 - Extract required skills, preferred skills, responsibilities, and keywords.

4. Matching module
	 - Compare the job requirements with user experience and projects.
	 - Rank the most relevant experiences.

5. Prompt builder module
	 - Build a structured prompt from verified candidate facts.
	 - Instruct the AI not to hallucinate.

6. Resume generation module
	 - Generate a tailored summary, skills ordering, experience bullets, and project highlights.
	 - Return JSON instead of free-form text.

7. Rendering module
	 - Convert the generated JSON into HTML.
	 - Export the HTML into a clean PDF.

## End-to-End Flow

1. User uploads their resume, projects, or enters profile data manually.
2. System parses and stores the data in structured tables.
3. User pastes the target job title and job description.
4. System extracts requirements and keywords from the job posting.
5. Matching logic selects the most relevant candidate experience and projects.
6. Prompt builder creates a safe, structured request for the AI model.
7. AI returns a tailored resume in JSON format.
8. System validates the JSON against a schema.
9. User reviews and edits if needed.
10. Renderer generates HTML and exports a PDF.

## Suggested Project Structure

```text
resume_writer/
	app/
		api/
			routes/
				candidates.py
				jobs.py
				resumes.py
				uploads.py
		core/
			config.py
			security.py
		db/
			models/
			repositories/
			session.py
		schemas/
			candidate.py
			job.py
			resume.py
		services/
			ingestion/
			parsing/
			matching/
			prompting/
			generation/
			rendering/
		templates/
			resume.html
		main.py
	tests/
	migrations/
	readme.md
```

## Database Design

Start with these main entities.

### candidates

- id
- full_name
- email
- phone
- linkedin_url
- github_url
- website_url
- location

### experiences

- id
- candidate_id
- company
- title
- start_date
- end_date
- location
- raw_description

### experience_bullets

- id
- experience_id
- bullet_text
- source_type

### projects

- id
- candidate_id
- name
- description
- tech_stack
- repo_url
- demo_url

### skills

- id
- candidate_id
- name
- category

### job_postings

- id
- title
- company_name
- raw_description
- parsed_requirements_json

### resume_generations

- id
- candidate_id
- job_posting_id
- prompt_version
- output_json
- pdf_path
- created_at

## API Design

Suggested first endpoints:

- `POST /candidates`
	- create candidate profile

- `POST /candidates/{id}/upload`
	- upload resume or supporting files

- `POST /jobs`
	- create a target job posting

- `POST /jobs/{id}/analyze`
	- extract requirements and keywords

- `POST /resumes/generate`
	- generate a tailored resume

- `GET /resumes/{id}`
	- fetch generated resume JSON

- `GET /resumes/{id}/pdf`
	- download final PDF

## AI Design Rules

The AI should only use verified user facts.

System prompt rules:

- use only the provided candidate information
- do not invent skills, tools, dates, job titles, companies, or metrics
- prefer concise and achievement-oriented bullets
- optimize for the target job description
- omit weak claims instead of fabricating details
- return valid JSON only

Example output shape:

```json
{
	"headline": "Senior Python Backend Engineer",
	"summary": "Backend engineer with experience building APIs and data-driven systems.",
	"skills": ["Python", "FastAPI", "PostgreSQL", "AWS"],
	"experience": [
		{
			"company": "Example Corp",
			"title": "Backend Engineer",
			"bullets": [
				"Built FastAPI services for internal platforms.",
				"Improved database query performance by optimizing SQL access patterns."
			]
		}
	],
	"projects": [
		{
			"name": "Resume Writer",
			"bullets": [
				"Built a workflow to match candidate experience against job requirements.",
				"Generated PDF resumes from structured AI output."
			]
		}
	]
}
```

## Step-by-Step Build Plan

### Step 1: Create the backend project

- Create a FastAPI app.
- Add environment-based configuration.
- Add database connection setup.
- Add health check route.

Deliverable:

- a running FastAPI server connected to PostgreSQL

### Step 2: Build candidate profile management

- Create tables for candidates, experiences, projects, and skills.
- Add APIs to create and update candidate profiles.
- Allow manual entry first before file upload automation.

Deliverable:

- user can save profile data in structured form

### Step 3: Add file upload and parsing

- Support PDF and DOCX upload.
- Extract raw text from uploaded files.
- Parse resume sections into structured data.
- Let the user review and correct parsed values.

Deliverable:

- uploaded files become editable structured profile data

### Step 4: Build job posting intake

- Add a form for title, company, and job description.
- Store the raw job posting.
- Build a parser to extract required skills and responsibilities.

Deliverable:

- job posting is stored and converted into structured requirements

### Step 5: Implement experience-to-job matching

- Compare job requirements with candidate skills and project keywords.
- Rank relevant experiences.
- Select the strongest evidence to send to the LLM.

Deliverable:

- system can explain why each experience or project was selected

### Step 6: Build the prompt builder

- Create a structured prompt from candidate facts and target job requirements.
- Ask for JSON output only.
- Include explicit anti-hallucination rules.

Deliverable:

- a reusable prompt function with versioning

### Step 7: Generate the tailored resume

- Send the prompt to the AI model.
- Receive structured JSON.
- Validate the response using Pydantic.
- Reject invalid or hallucinated output.

Deliverable:

- a validated tailored resume payload

### Step 8: Build resume review UI

- Show the generated summary, skills, and bullets.
- Let the user edit text before export.
- Track the final approved version.

Deliverable:

- user can review and correct the generated resume

### Step 9: Render HTML and export PDF

- Map the final JSON into a resume HTML template.
- Apply print-friendly CSS.
- Export PDF using WeasyPrint.

Deliverable:

- downloadable PDF resume

### Step 10: Save generation history

- Store each resume generation with timestamp and job posting link.
- Allow the user to regenerate with updated prompts.
- Keep previous versions for comparison.

Deliverable:

- resume version history for each target role

## Recommended MVP Scope

Build the smallest useful version first.

Include:

- candidate profile form
- job description form
- basic keyword matching
- one AI generation endpoint
- one PDF template

Do not include yet:

- multiple resume themes
- complex user accounts
- vector database
- multi-model routing
- OCR for scanned image resumes

## Validation Checklist

Before exporting a resume, verify:

- every bullet maps back to user-provided facts
- no missing required contact fields
- no invented tools or metrics
- job-specific keywords are covered where appropriate
- final JSON matches the resume schema
- PDF layout fits on expected page length

## Future Improvements

After the MVP works, consider adding:

- semantic search with embeddings
- cover letter generation
- LinkedIn profile import
- ATS keyword scoring
- multiple PDF themes
- user authentication
- admin dashboard for prompt/version management

## First Milestone

If building this now, the best first milestone is:

1. Create FastAPI project.
2. Add PostgreSQL models for candidate profile and job posting.
3. Add `POST /resumes/generate` using mock data first.
4. Return a sample structured resume JSON.
5. Render that JSON into a PDF template.

Once that works end to end, replace the mock logic with real parsing, matching, and AI generation.




