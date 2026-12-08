# PRD: Job Application Tracker

**Author:** Muskaan Virdi · **Status:** v3, wireframes complete · **Date:** December 2026

---

## 1. Overview

A web app that lets job seekers track applications and recruiter conversations in one place, see their history with a company before applying again, get reminded to follow up when someone goes quiet, and see which job sources get responses.

## 2. Problem

Active job seekers often apply to 30–100 roles across LinkedIn, Naukri, referrals, and company sites, and many opportunities also start as a recruiter message on WhatsApp or LinkedIn. Most people track all this in spreadsheets or not at all. That leads to five problems:

- Not knowing whether you've applied to a role before, or how it went. When a role is reposted, you don't want to apply again while your first application is still pending. When a role reopens months after a rejection, you do want to try again.
- Recruiter conversations going silent. A recruiter reaches out on WhatsApp or LinkedIn, you reply with your résumé, and then nothing happens. Without a reminder, these opportunities are easy to forget.
- No record of which applications got a response
- Missed follow-ups
- No visibility into which channels actually produce interviews

I ran into this in my own search. I apply to roles every day across several job boards, and keeping track of them all became close to impossible. I couldn't reliably tell which jobs I had already applied for, or whether any of them had responded. That's the problem this tracker solves first.

## 3. Goals and non-goals

**Goals**

- Log a new application or recruiter conversation in under 30 seconds.
- Know instantly whether I've applied to the same role at a company before, and what happened, so I can decide whether to apply again.
- Get reminded to follow up when a recruiter or company hasn't replied after a set number of days.
- See the response status of every application and conversation at a glance.
- Show reply rate by job source.

**Non-goals for the MVP**

- Reading WhatsApp, LinkedIn, or email messages automatically (users log interactions themselves)
- Sending messages automatically
- Auto-importing jobs from job boards
- Browser extension
- Mobile app
- Team or shared tracking

## 4. Success metrics

| Metric | Target |
|---|---|
| Time to log an application or conversation | Under 30 seconds |
| Repeat-application check | 100% of past applications with the same company and role are shown before saving |
| Follow-up nudges | 100% of quiet conversations appear in Follow-ups on the due date |
| Follow-up action rate | Share of due follow-ups the user acts on (sends, snoozes, or closes) |
| Reminder delivery | 100% of scheduled reminders sent on time |

## 5. User persona

**Active job seeker:** 2–6 years of experience, applying to roles daily across several job boards and fielding recruiter messages on WhatsApp and LinkedIn, often job hunting alongside other commitments.

## 6. User stories (MVP)

| # | User story | Acceptance criteria |
|---|---|---|
| 1 | As a job seeker, I want to sign up and log in so that my data stays private. | Email and password sign-up. Users see only their own data. |
| 2 | As a job seeker, I want to add an application with company, role, link, source, and date. | Company, role, and source are required. Saving takes one form. The new application appears at the top of the list. |
| 3 | As a job seeker, I want to move an application between stages. | Stages: Résumé shared → Applied → Screening → Interview → Offer / Rejected / Withdrawn / Closed. Every change is saved with a timestamp. |
| 4 | As a job seeker, I want to set a follow-up reminder. | I pick a date and time. I get an email at that time. I can mark it done or snooze it. |
| 5 | As a job seeker, I want to save a recruiter or contact on an application. | Name, role, email, phone, and LinkedIn URL are optional fields. |
| 6 | As a job seeker, I want to see my pipeline at a glance. | The dashboard shows counts per stage and reply rate by source. |
| 7 | As a job seeker, I want to filter my applications. | Filter by stage, source, and date range. |
| 8 | As a job seeker, when I add a role I've applied to before at the same company, I want to see my past application and its outcome so I can decide whether to apply again. | On save, the app checks for past applications with the same company and a matching role title, even if the job link is different. It shows each match with its date and stage. If a past application is still open (Résumé shared, Applied, Screening, or Interview), it warns: "You applied on [date] and this is still in progress." If it ended in Rejected, Withdrawn, or Closed, it shows the outcome and date and lets me save it as a new attempt linked to the old one. It never blocks saving. |
| 9 | As a job seeker, I want to log a recruiter who contacted me on WhatsApp, LinkedIn, or email, so the opportunity isn't lost. | An "Add" form has two options: "I applied" and "Recruiter reached out." For outreach: contact name, channel, and phone or profile URL are required; company is required; role is optional. The record starts in the Résumé shared stage, with the date I shared my résumé. |
| 10 | As a job seeker, I want to be reminded to follow up when a recruiter hasn't replied. | A follow-up reminder is on by default, due 5 days after my last message (editable). If I log a reply before then, the reminder is cancelled. Due items appear on the Follow-ups page and in a daily email. After 2 follow-ups with no reply, the app suggests closing the conversation. |
| 11 | As a job seeker, I want to send a follow-up quickly. | Each due follow-up shows an editable message template. For WhatsApp, a button opens WhatsApp with the message pre-filled. For LinkedIn and email, a button copies the message. Sending it logs a "Followed up" interaction. |
| 12 | As a job seeker, I want a simple log of my conversation with each contact. | I can log interactions (I sent / they replied) with a channel, date, and short note. The detail page shows them as a timeline. Logging a reply moves the record out of Follow-ups. |
| 13 | As a job seeker, I want to see my follow-ups grouped by status so I know what needs action now. | The Follow-ups page has three tabs. **Due:** follow-ups due today or overdue. **Waiting:** I've messaged or followed up and the next follow-up isn't due yet. **Done:** resolved because they replied, I marked it done, or I closed it. Each item appears in exactly one tab. The Done tab shows how each item was resolved and when, for example "Replied 16 Nov 2026" or "Closed: no response". |
| 14 | As a job seeker, I want to filter follow-ups by channel so I can handle all WhatsApp or all LinkedIn messages in one go. | Quick-filter pills above the list: All, WhatsApp, LinkedIn, Email, Applications. Filters work in every tab, and the tab counts update to match. |

## 7. Data model (PostgreSQL)

| Table | Columns |
|---|---|
| `users` | id, email, encrypted_password |
| `companies` | id, user_id, name, website |
| `applications` | id, user_id, company_id, role_title, normalized_role_title, job_url, origin (enum: applied / recruiter_outreach), source (enum), status (enum), applied_on, previous_application_id, follow_up_after_days, notes |
| `application_events` | id, application_id, from_status, to_status, occurred_at |
| `contacts` | id, application_id, name, title, email, phone, linkedin_url |
| `interactions` | id, application_id, contact_id, channel (enum: whatsapp / linkedin / email / call), direction (enum: sent / received), note, occurred_at |
| `reminders` | id, application_id, kind (enum: manual / auto_follow_up), remind_at, message, follow_up_number, status (pending / sent / done / snoozed / cancelled) |

**Indexes:** `applications(user_id, status)`, `applications(user_id, company_id, normalized_role_title)`, `interactions(application_id, occurred_at)`, and `reminders(remind_at, status)`.

**Repeat-application check:** Matches on `company_id` plus `normalized_role_title` (lowercased, with extra spaces and punctuation removed), not on `job_url`, because reposted roles usually get new links. `previous_application_id` links a reapplication to the earlier attempt, so the full history for a role is visible.

**Follow-up logic:** When a "sent" interaction is logged, an `auto_follow_up` reminder is scheduled for `follow_up_after_days` later, and the item shows in Waiting. When the reminder's date arrives, the item moves to Due. When a "received" interaction is logged, or the item is marked done or closed, any pending reminder is cancelled and the item moves to Done. A follow-up's tab is derived from its reminder and interaction data, not stored separately.

## 8. API (REST, versioned)

| Method | Endpoint | Purpose |
|---|---|---|
| POST / GET | `/api/v1/applications` | Create or list applications and outreach records |
| GET / PATCH / DELETE | `/api/v1/applications/:id` | View, update, or delete one record |
| GET | `/api/v1/applications/check?company=&role=` | Return past applications for the same company and role |
| PATCH | `/api/v1/applications/:id/status` | Change stage (creates an `application_event`) |
| POST / GET | `/api/v1/applications/:id/interactions` | Log or list interactions |
| POST | `/api/v1/applications/:id/reminders` | Add a manual reminder |
| PATCH | `/api/v1/reminders/:id` | Mark a reminder done, snooze it, or cancel it |
| GET | `/api/v1/follow_ups?status=due\|waiting\|done&channel=whatsapp\|linkedin\|email\|application` | List follow-ups by tab and channel |
| GET | `/api/v1/dashboard/summary` | Counts per stage and reply rate by source |

All endpoints are documented in an OpenAPI (Swagger) spec.

## 9. Technical approach

- **Stack:** Ruby on Rails with PostgreSQL, Devise for authentication, and server-rendered views (Hotwire if time allows).
- **Repeat-application check:** A `before_validation` step normalizes the role title. The form calls the check endpoint before saving and shows any past matches with their outcomes.
- **Follow-ups:** Logging a "sent" interaction schedules an auto follow-up reminder; logging a "received" interaction cancels it. A daily Sidekiq job emails a digest of due follow-ups.
- **WhatsApp follow-up:** Uses a free `https://wa.me/<phone>?text=<message>` link that opens WhatsApp with the message pre-filled. The user sends it themselves, so no paid WhatsApp API is needed.
- **Reminders:** Scheduled as Sidekiq jobs with Redis as the queue, sent through ActionMailer.
- **Status history:** Every stage change is recorded as an event rather than overwriting the status. This is what makes reply-rate analytics possible.
- **Testing:** RSpec model and request specs for the core flows, run on every push with GitHub Actions.
- **Deployment:** Render or a similar free host.

## 10. Non-functional requirements

- Every query is scoped to the current user, and request specs confirm that no data leaks between users.
- Contact phone numbers and emails are visible only to the user who saved them.
- List pages load in under 1 second for 500 records.
- The repeat-application check returns results in under 300 ms.

## 11. Prioritization

| Priority | Scope |
|---|---|
| Must have | Stories 1–4, 6, 8, 9, and 10 |
| Nice to have | Stories 5, 7, 11, 12, 13, and 14 |
| Deferred | CSV import, résumé-version tracking, fuzzy role-title matching, WhatsApp Business API, reading messages automatically |

**Why the repeat-application check made the MVP:** It solves the problem that started this project: not knowing whether I'd already applied to a role, or how it went.

**Why recruiter follow-ups made the MVP:** Many opportunities start as a message, not an application, and they're the easiest to lose. Logging them and getting a nudge after a few quiet days covers that gap with little extra build effort, because it reuses the existing reminders system.

**Why automatic message reading didn't:** It would need WhatsApp and LinkedIn integrations that are restricted or paid. Manual logging plus a pre-filled WhatsApp link delivers most of the value at no cost.

## 12. Milestones

| Week | Deliverables |
|---|---|
| 1 | PRD finalized; 10 wireframe screens completed (see `wireframes/`); Rails app with PostgreSQL and Devise; companies and applications with CRUD; CI |
| 2 | Repeat-application check; stage changes with event history; outreach records and interactions |
| 3 | Auto follow-up reminders with Sidekiq; Follow-ups page with Due / Waiting / Done tabs, channel filters, WhatsApp links, and copy-message; dashboard; OpenAPI spec |
| 4 | RSpec coverage; deploy; README with screenshots; LinkedIn launch post |

## 13. Design

Ten wireframe screens are in [`wireframes/`](wireframes/): applications list, repeat-application warnings (in progress and previously rejected), add outreach, application detail, Follow-ups (Due, Due empty state, Waiting, Done), and the dashboard. A first pass was generated in Google Stitch and refined in Figma. All screens use sample data.

## 14. Open questions

- What should the default follow-up delay be? The MVP uses 5 days, editable per conversation.
- How many follow-ups before suggesting the user close a conversation? The MVP suggests closing after 2.
- Should the app suggest a waiting period before reapplying after a rejection, for example 3–6 months? Many companies have one, but it varies, so the MVP only shows the rejection date.
- How loosely should role titles match? "Product Manager" and "Product Manager II" may or may not be the same role. The MVP uses exact matches after normalization. Fuzzy matching is deferred.
- Should reply rate count Screening as a reply, or only Interview and beyond?
