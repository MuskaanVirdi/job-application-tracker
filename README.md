# Job Application Tracker

A web app that helps job seekers track applications and recruiter conversations in one place, see their history with a company before applying again, get reminded to follow up when someone goes quiet, and see which job sources get replies.

**Status:** PRD and wireframes complete (Dec 2026). Rails build is next.

## Why I'm building this
I apply to roles every day across several job boards, and keeping track of them became close to impossible. I couldn't tell which jobs I'd already applied for, whether any had responded, or which recruiter conversations had gone quiet. I'm building this end to end, from PRD to deployed app, to show both the product and the engineering side of my work.

## Product
- [PRD](PRD.md): problem, goals, user stories, data model, API, and prioritization
- [Wireframes](wireframes/): 10 screens, designed from the PRD (first pass in Google Stitch, refined in Figma)

### Screens

**Applications list:** every application and recruiter conversation in one place, with stage filters
![Applications list](wireframes/01-applications-list.png)

**Repeat-application warning:** shows your past application for the same company and role before you apply again

| Still in progress | Previously rejected |
|---|---|
| ![In progress](wireframes/02-add-repeat-warning-in-progress.png) | ![Rejected](wireframes/03-add-repeat-warning-rejected.png) |

**Follow-ups:** reminds you when a recruiter or company goes quiet, with a pre-filled WhatsApp message
![Follow-ups due](wireframes/06-follow-ups-due.png)

**Dashboard:** pipeline by stage and reply rate by source
![Dashboard](wireframes/10-dashboard.png)

All screens use sample data.

## Planned stack
Ruby on Rails · PostgreSQL · Devise · Sidekiq + Redis · RSpec · OpenAPI · Render

## Roadmap
- [x] PRD
- [x] Wireframes (10 screens)
- [ ] Rails app with Devise and core models
- [ ] Application CRUD
- [ ] Repeat-application check
- [ ] Stage changes with event history
- [ ] Recruiter outreach and interaction log
- [ ] Follow-up reminders (Sidekiq) and the Follow-ups page
- [ ] Dashboard: counts per stage, reply rate by source
- [ ] Tests (RSpec), CI, and API docs
- [ ] Deploy

## Author
Muskaan Virdi · [LinkedIn](https://www.linkedin.com/in/muskaan-virdi/)
