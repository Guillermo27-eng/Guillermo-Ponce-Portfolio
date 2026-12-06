# Lee Andrews Group

*Strategic Communications and Management Intern · Los Angeles, California*

Lee Andrews Group (LAG) is a public affairs and strategic communications firm that supports infrastructure, transportation, housing, and community engagement work across Los Angeles County. Clients include transit agencies, engineering firms, affordable housing developers, healthcare providers, and local governments.

## The problem
The firm was managing 50+ client proposals and projects with no central system. Work lived in emails, scattered documents, Teams chats, notepads, and individual memory. It was hard to know what had happened in a client meeting, who owned a task, or whether a team member had room for more work.

## Start with the team
Before building anything, I ran a workflow survey across the whole firm and got a 100% response rate. I analyzed the answers, named the biggest problems, and used the team's own words to decide what to build first. The build followed that order: survey, analyze, build.

## What I built

### 1. The LAG Project Hub (Airtable)
A firm-wide operating system that replaced the scattered process.

| Piece | What it does |
|---|---|
| Projects, Tasks, Directory, Meetings and Notes | Four linked tables that give every project, task, person, and meeting one home |
| Intake forms | Standard ways to add projects, tasks, and meeting notes instead of sending emails |
| Automations | Email notifications when someone is assigned work and when they finish it, so there is no back-and-forth |
| Interfaces | A Project Manager view and a My Tasks view, so each person sees what they need |

At launch it tracked 7 active projects across a transit agency, an engineering firm, a business improvement district, a city government, and a labor coalition, with 25 team members in the directory.

I presented the Hub to the whole firm and ran a live demo. I also wrote the next-phase plan:
- project managers take over task status updates to drive firm-wide use
- event staffing moves out of a standalone spreadsheet into Airtable, with live notifications
- two in-person lunch and learn sessions support adoption

### 2. An automated RFP finder
Three scheduled automations a day (morning, midday, and evening) run a script that searches Southern California procurement sources, filters results against the firm's service lines and priority agencies, and records each opportunity in Airtable with agency, region, service category, industry, due date, and link. The business development team gets a running list instead of searching by hand. I built the search with SerpAPI after a first attempt with Google's search tools returned no results.

### 3. Performance analytics
A reporting system that compares billable hours from timesheet reports against each person's billable goal. It helps decide who should take on more project work and how to use each client's monthly budget fully without going over.

### 4. A stakeholder outreach CRM for a nonprofit client
A mental health nonprofit that LAG supports needed a way to run outreach to hundreds of stakeholders and keep track of who had been contacted. I wrote the build proposal the client works from, then built a working prototype in Airtable, in a copy of their base so the original stayed untouched.

| Piece | What it does |
|---|---|
| Data model | Organizations, contacts, and interactions restructured around the nonprofit's stakeholder types, with grouped views for each type and 586+ stakeholders loaded |
| Automations | Five automations, including AI-personalized outreach drafts, owner assignment to whoever reaches out to a contact first, 60-day alerts for lapsed contacts, and branded HTML email sends through Outlook |
| AI layer | AI only personalizes outreach emails from plain-language notes of past interactions. Prompt guardrails block invented facts, invented past conversations, and event details, dates, or links, so the approved template language stays fixed and every email stays client-approved |
| Safety checks | A demo mode and a send check field so nothing goes out until the team is ready |

The prototype was tested with demo data before the client's outreach team picked it up.

## Client work in Airtable and beyond
- **Affordable housing outreach project:** maintain the project's Airtable base for stakeholder outreach, committee coordination, and survey tracking. Built survey dashboard pages, a flyer drop-off location table, a merged outreach calendar, and a projection model for survey response rates that used real field data.
- **Community health screening outreach:** built an outreach database of 167 locations across 16 site categories for events in three Los Angeles neighborhoods, and planned routes and email outreach to community organizations and churches.
- **Pediatric health nonprofit narrative refresh:** built a stakeholder survey form in Airtable for three groups (leadership, board members, and clinicians) to inform mission messaging and donor communications.
- **Transit agency programs:** weekly Google Analytics reports that turned program performance into insight for real estate development and community violence intervention programs, plus community engagement tracking and event outreach.
- **Housing policy outreach:** bilingual (Spanish) outreach materials and email campaigns for working group and community meetings.

## Result
About a 90% improvement in operational efficiency by cutting back-and-forth communication and giving leadership a live view of client work for the first time.

## Tools
Airtable (tables, forms, interfaces, automations, scripting) · AI prompt design · HTML email · SerpAPI · Google Analytics · Google Gemini · Excel · Microsoft Teams · Constant Contact · Google My Maps

## Focus areas
Strategic communications · public sector consulting · operational systems · workflow automation · community engagement · data reporting

## Files in this folder
- Airtable presentation (PDF), the firm-wide showcase deck
- Airtable quick start guide for LAG (PDF)

[Back to the portfolio](../../README.md)
