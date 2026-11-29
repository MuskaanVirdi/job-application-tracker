# PRD: Job Application Tracker

**Author:** Muskaan Virdi · **Status:** Draft v1 · **Date:** December 2026

---

## 1. Overview

A web app that lets job seekers track applications through each hiring stage, see their history with a company before applying again, set follow-up reminders, and see which job sources get responses.

## 2. Problem

Active job seekers often apply to 30–100 roles across LinkedIn, Naukri, referrals, and company sites. Most track them in spreadsheets or not at all. That leads to four problems:

- Not knowing whether you've applied to a role before, or how it went. When a role is reposted, you don't want to apply again while your first application is still pending. When a role reopens months after a rejection, you do want to try again.
- No record of which applications got a response
- Missed follow-ups
- No visibility into which channels actually produce interviews

I ran into this in my own search. I apply to roles every day across several job boards, and keeping track of them all became close to impossible. I couldn't reliably tell which jobs I had already applied for, or whether any of them had responded. That's the problem this tracker solves first.

## 3. Goals and non-goals

**Goals**

- Log a new application in under 30 seconds.
- Know instantly whether I've applied to the same role at a company before, and what happened, so I can decide whether to apply again.
- See the response status of every application at a glance.
- Never miss a follow-up the user scheduled.
- Show response rate by job source.

**Non-goals for the MVP**

- Auto-importing jobs from job boards
- Browser extension
- Mobile app
- Team or shared tracking

## 4. Success metrics

| Metric | Target |
|---|---|
| Time to log an application | Under 30 seconds |
| Repeat-application check | 100% of past applications with the same company and role are shown before saving |
| Reminder delivery | 100% of scheduled reminders sent on time |
| Adoption | Share of applications with at least one reminder set |

## 5. User persona

**Active job seeker:** 2–6 years of experience, applying to roles daily across several job boards, often job hunting alongside other commitments.

## 6. User stories (MVP)

| # | User story | Acceptance criteria |
|---|---|---|
| 1 | As a job seeker, I want to sign up and log in so that my data stays private. | Email and password sign-up. Users see only their own data. |
| 2 | As a job seeker, I want to add an application with company, role, link, source, and date. | Company, role, and source are required. Saving takes one form. The new application appears at the top of the list. |
| 3 | As a job seeker, I want to move an application between stages. | Stages: Wishlist → Applied → Screening → Interview → Offer / Rejected / Withdrawn. Every change is saved with a timestamp. |
| 4 | As a job seeker, I want to set a follow-up reminder. | I pick a date and time. I get an email at that time. I can mark it done or snooze it. |
| 5 | As a job seeker, I want to save a recruiter or contact on an application. | Name, role, email, and LinkedIn URL are optional fields. |
| 6 | As a job seeker, I want to see my pipeline at a glance. | The dashboard shows counts per stage and response rate by source. |
| 7 | As a job seeker, I want to filter my applications. | Filter by stage, source, and date range. |
| 8 | As a job seeker, when I add a role I've applied to before at the same company, I want to see my past application and its outcome so I can decide whether to apply again. | On save, the app checks for past applications with the same company and a matching role title, even if the job link is different. It shows each match with its date and stage. If a past application is still open (Applied, Screening, or Interview), it warns: "You applied on [date] and this is still in progress." If it ended in Rejected or Withdrawn, it shows: "You were rejected on [date]," and lets me save it as a new attempt linked to the old one. It never blocks saving. |

## 7. Data model (PostgreSQL)

| Table | Columns |
|---|---|
| `users` | id, email, encrypted_password |
| `companies` | id, user_id, name, website |
| `applications` | id, user_id, company_id, role_title, normalized_role_title, job_url, source (enum), status (enum), applied_on, previous_application_id, notes |
| `application_events` | id, application_id, from_status, to_status, occurred_at |
| `contacts` | id, application_id, name, title, email, linkedin_url |
| `reminders` | id, application_id, remind_at, message, status (pending / sent / done) |

**Indexes:** `applications(user_id, status)`, `applications(user_id, company_id, normalized_role_title)`, and `reminders(remind_at, status)`.

**Repeat-application check:** Matches on `company_id` plus `normalized_role_title` (lowercased, with extra spaces and punctuation removed), not on `job_url`, because reposted roles usually get new links. `previous_application_id` links a reapplication to the earlier attempt, so the full history for a role is visible.

## 8. API (REST, versioned)

| Method | Endpoint | Purpose |
|---|---|---|
| POST / GET | `/api/v1/applications` | Create or list applications |
| GET / PATCH / DELETE | `/api/v1/applications/:id` | View, update, or delete one application |
| GET | `/api/v1/applications/check?company=&role=` | Return past applications for the same company and role |
| PATCH | `/api/v1/applications/:id/status` | Change stage (creates an `application_event`) |
| POST | `/api/v1/applications/:id/reminders` | Add a reminder |
| PATCH | `/api/v1/reminders/:id` | Mark a reminder done or snooze it |
| GET | `/api/v1/dashboard/summary` | Counts per stage and response rate by source |

All endpoints are documented in an OpenAPI
