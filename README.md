# GroupMate – Student Group Finder and Opportunity Platform

## About the Project

GroupMate is a web-based platform designed to help university students find suitable teammates, form collaborative teams, and discover opportunities such as hackathons, coding competitions, workshops, internships, and company-sponsored project challenges.

The platform connects students based on their skills, interests, and availability while providing companies and event organizers with an opportunity to promote their events and challenges.

## Problem Statement

University students often struggle to find suitable teammates for academic projects and competitions. They commonly depend on friends and informal communication channels, making it difficult to identify students with the required skills and availability.

Additionally, students may miss valuable opportunities because there is no centralized platform to discover relevant competitions, internships, and industry-sponsored challenges.

GroupMate aims to address these problems through a centralized student collaboration and opportunity-discovery platform.

## Project Objectives

- Enable students to find suitable teammates based on skills and interests.
- Provide a platform for creating and managing student teams.
- Support skill-evidence submission and verification.
- Connect students with hackathons, competitions, workshops, and internships.
- Allow companies to promote sponsored project challenges.
- Provide a sustainable revenue model through paid opportunity publishing.

## Main Features

### 1. Student Profile Management
- Student registration and login.
- Profile creation and management.
- Skills, interests, and availability management.
- Certificate and portfolio submission for skill verification.

### 2. Student and Teammate Search
- Search for students based on skills and interests.
- Filter potential teammates.
- Discover suitable teams.

### 3. Team Management
- Create and manage teams.
- Define required skills and team capacity.
- Invite students to join teams.
- Accept or reject joining requests.
- Manage team membership.

### 4. Events & Opportunities Board
Students can discover:
- Hackathons.
- Coding competitions.
- Workshops.
- Internship opportunities.
- Company-sponsored project challenges.

Students can apply individually or as teams, depending on the opportunity requirements.

### 5. Paid Opportunity Publishing
- Companies and event organizers can submit opportunities.
- Upload payment slips for publishing fees.
- Administrators verify payments.
- Approved opportunities are published on the platform.

### 6. Administration
- Manage student and company accounts.
- Verify student skill evidence.
- Verify payment slips.
- Approve or reject opportunity submissions.
- Manage published opportunities and reported content.

## System Actors

| Actor | Responsibilities |
|---|---|
| Student | Manage profile, find teammates, join teams, discover opportunities |
| Team Leader | Create teams, invite members, manage joining requests |
| Company / Opportunity Provider | Submit and promote events and challenges |
| Administrator | Manage users, verify skills and payments, approve listings |

**Note:** Team Leader is a specialized Student role. Both use the same account.

## Proposed Technology Stack

| Component | Technology |
|---|---|
| Frontend | React / Next.js |
| Styling | Tailwind CSS |
| Database | PostgreSQL |
| Authentication | Supabase Auth |
| File Storage | Supabase Storage |
| UI/UX Design | Figma |
| Version Control | Git and GitHub |

## Repository Structure

GROUPMATE/
│
├── README.md
│
├── docs/
│   │
│   ├── submission_1/
│   │   └── proposal.pdf
│   │
│   ├── submission_2/
│   │   ├── UI_UX.pdf
│   │   ├── prototype/
│   │   └── walkthrough/
│   │
│   └── submission_3/
│       └── market_validation.pdf
│
├── src/
│
├── .env.example
│
└── .gitignore

## Business Model

GroupMate will follow a freemium business model. Core student features will remain free.

Potential revenue sources include:

- Paid event listings.
- Featured opportunity promotions.
- Internship and recruitment promotions.
- Company-sponsored project challenges.
- Future university partnerships.

## Project Team

**Team Name:** IgniteX

## Project Status

Currently in the project proposal and planning stage.

## Future Enhancements

- AI-based teammate recommendations.
- Integrated communication tools.
- Automated online payments.
- Advanced skill assessments.
- Mobile application.

---

**GroupMate – Find Your Team. Build Together. Explore Opportunities.**
