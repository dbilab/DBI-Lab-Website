# DBI Lab Website — Student RA Onboarding Deck & Operating Manual

> **Digital Behavioral Insights Lab (DBI Lab)**  
> National University of Singapore (NUS)  
> Website: [dbi-lab.com](https://dbi-lab.com) | Source Repository: `main` branch

---

## Table of Contents
1. [Slide 1: Welcome & Overview](#slide-1-welcome--overview)
2. [Slide 2: System Architecture & Stack](#slide-2-system-architecture--stack)
3. [Slide 3: Environment Setup (Docker vs. Native)](#slide-3-environment-setup-docker-vs-native)
4. [Slide 4: Step-by-Step: Cloning & First Run](#slide-4-step-by-step-cloning--first-run)
5. [Slide 5: Repository & Folder Structure](#slide-5-repository--folder-structure)
6. [Slide 6: Updating Content — Team Members](#slide-6-updating-content--team-members)
7. [Slide 7: Updating Content — News & Posts](#slide-7-updating-content--news--posts)
8. [Slide 8: Updating Content — Projects & Studies](#slide-8-updating-content--projects--studies)
9. [Slide 9: Updating Content — Research & Citations](#slide-9-updating-content--research--citations)
10. [Slide 10: Git Workflow & Deployment Pipeline](#slide-10-git-workflow--deployment-pipeline)
11. [Slide 11: Troubleshooting & Common Pitfalls](#slide-11-troubleshooting--common-pitfalls)

---

## Slide 1: Welcome & Overview

Welcome to the **DBI Lab** web development & content management deck! As a Research Assistant (RA), you play a crucial role in maintaining our online presence, communicating research findings, recruiting study participants, and introducing team members.

### Key Responsibilities for Student RAs
* **Team Updates**: Adding new lab members, updating roles, links, and profile pictures.
* **News Articles**: Publishing news items about awards, presentations, media coverage, and events.
* **Project Pages**: Managing recruitment info, eligibility criteria, study benefits, and Qualtrics survey links for ongoing/upcoming studies.
* **Research Citations**: Updating source metadata so publication lists remain up-to-date.
* **Site Maintenance**: Testing site updates locally and pushing to GitHub Pages.

---

## Slide 2: System Architecture & Stack

The website uses a modern static site generator workflow optimized for reliability and zero hosting costs.

```mermaid
flowchart TD
    A[Markdown & YAML Files] -->|_members / _posts / _projects / _data| B[Jekyll 4.3 Static Generator]
    C[Images & Assets] -->|images/| B
    D[Sass Styles & JS] -->|_styles / _scripts| B
    B -->|Build Process| E[_site Static Output]
    E -->|Git Push main| F[GitHub Actions Pipeline]
    F -->|Deploy| G[GitHub Pages dbi-lab.com]
```

### Core Technologies
* **Framework**: Jekyll 4.3 (Ruby-based static site generator)
* **Template Base**: Greene Lab Website Template
* **Content Formats**: Markdown (`.md`) with YAML front-matter metadata & Liquid templates (`.html`)
* **Styling & Scripts**: Modular Sass (`_styles/`) and Vanilla JavaScript (`_scripts/`)
* **Hosting**: GitHub Pages with automatic deployment on push to `main` branch

---

## Slide 3: Environment Setup (Docker vs. Native)

You have two options for running the website on your computer. **Docker is strongly recommended**, especially on Windows or macOS, as it handles all Ruby dependencies automatically.

| Option | Pros | Best For | Prerequisites |
| :--- | :--- | :--- | :--- |
| **Option A: Docker** *(Recommended)* | Zero dependency headaches, isolated environment | Windows/macOS/Linux | [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed & running |
| **Option B: Native Ruby** | Fast execution if Ruby is already installed | Experienced developers | Ruby 3.1+, Bundler, C++ build tools |

---

## Slide 4: Step-by-Step: Cloning & First Run

### Step 1: Open Terminal / Git Bash
Open PowerShell, Command Prompt, Git Bash (Windows), or Terminal (macOS/Linux).

### Step 2: Clone the Repository
```bash
git clone https://github.com/dbi-lab/DBI-Lab-Website.git
cd DBI-Lab-Website
```

### Step 3: Launch Local Server

#### Method A: Using Docker (Recommended)
Make sure Docker Desktop is open and running, then execute:
```bash
# Windows / macOS / Linux
bash .docker/run.sh
```
*Docker will automatically build the image, install gems, run Jekyll, and start live reload.*

#### Method B: Using Native Ruby
```bash
# Install Ruby gems
bundle install

# Start local server with live reload
bundle exec jekyll serve --livereload
```

### Step 4: Preview in Browser
Open your browser and navigate to:  
👉 **`http://localhost:4000`** (or `http://127.0.0.1:4000`)

> 💡 **Tip**: Whenever you edit Markdown or YAML files while the server is running, Jekyll automatically rebuilds and refreshes your browser page!

---

## Slide 5: Repository & Folder Structure

Here is a map of the key directories you will work with:

```text
DBI-Lab-Website/
├── _members/        # Team member profile pages (.md)
├── _posts/          # News articles & announcements (.md)
├── _projects/       # Individual study & project pages (.md)
├── _data/           # Data files (sources.yaml, types.yaml, orcid.yaml)
├── images/          # Image directory
│   ├── team/        # Profile photos
│   ├── News/        # News article cover photos
│   └── Posters/     # Project/study posters
├── _layouts/        # HTML layouts (default, member, post, project)
├── _includes/       # Reusable components (header, footer, cards)
├── _styles/         # Modular Sass styling files
├── _scripts/        # Client-side JavaScript (dark mode, search, filtering)
├── _config.yaml     # Site configuration & defaults
└── PROJECT_DECK.md  # This onboarding deck
```

---

## Slide 6: Updating Content — Team Members

Team member profiles live in `_members/`.

### 1. Add Profile Picture
Place the member's photo in `images/team/` (e.g., `images/team/john-doe.jpg`). Use square or standard portrait proportions.

### 2. Create Profile Markdown File
Create a new file `_members/e7-john-doe.md` (the prefix orders members within roles):

```yaml
---
name: John Doe
image: images/team/john-doe.jpg
role: ra
description: |
  Research Assistant,
  Digital Health & AI
affiliation: National University of Singapore
aliases:
  - John
links:
  email: john.doe@u.nus.edu
  linkedin: johndoe
  google-scholar: https://scholar.google.com/
---

Brief biography describing research interests, education background, and role in the lab.
```

### Valid Role Keys (`_data/types.yaml`)
* `principal-investigator` — Principal Investigator
* `postdoc` — Postdoctoral Researcher
* `phd` — PhD Student
* `ra` — Research Assistant
* `undergrad` — Undergraduate Student
* `datascientist` — Data Scientist
* `nutritionscientist` — Nutrition Scientist
* `pm` — Lab Manager / Project Manager
* `alum` — Alumni

---

## Slide 7: Updating Content — News & Posts

News items live in `_posts/` and follow a strict naming rule.

### Filename Format
`YYYY-MM-DD-title-slug.md` (e.g., `2026-08-10-new-grant-award.md`)

### Example Post File
```yaml
---
title: DBI Lab Awarded Major Digital Health Research Grant
image: images/News/post-grant-2026.jpg
author: DBI Lab
tags:
  - Grant
  - Research
---

We are excited to announce that our lab has been awarded a research grant to study continuous health monitoring in cardiometabolic care!

### Study Highlights
* Integration of wearable continuous glucose monitors (CGM).
* Multi-institutional collaboration across NUS and clinical partners.

"Quote from Principal Investigator or student regarding the achievement."
```

---

## Slide 8: Updating Content — Projects & Studies

Projects live in `_projects/` (e.g., `_projects/01-prism.md`).

### Key Front-Matter Fields
```yaml
---
title: PRISM-I
full_title: "Personalised Responses and Integrated Systems for Metabolism"
group: Ongoing
image: images/Posters/PRISM_Poster.jpg
external_link: https://nus.syd1.qualtrics.com/jfe/form/SV_example
process:
  - "Attend **4 study visits** over a **10-week** period."
  - "Wear a **smart ring** and **Continuous Glucose Monitor (CGM)**."
eligibility:
  - "Aged **21–70** years old."
  - "Has **Metabolic Syndrome**."
benefits:
  - "**Free health screening** and body composition analysis."
benefits_note: "* subject to compliance with study requirements"
---

Detailed narrative explanation of the study objectives, target outcomes, and clinical significance.
```

### Recruitment Grouping
* `group: Ongoing` — Active recruitment (`#ongoing` filter)
* `group: Upcoming` — Planning phase (`#upcoming` filter)
* `group: Closed` — Completed / Archived (`#closed` filter)

---

## Slide 9: Updating Content — Research & Citations

> ⚠️ **CRITICAL RULE**: Do **NOT** edit `_data/citations.yaml` directly! It is automatically generated by python pipelines and GitHub Actions.

### How to Add/Update Publications
1. Edit source files in `_data/`:
   * `_data/orcid.yaml`: Add/check ORCID IDs for team members.
   * `_data/sources.yaml`: Add manually specified publication sources or Google Scholar IDs.
2. The GitHub Actions pipeline runs `_cite/cite.py` automatically whenever you push to `main` and rebuilds the citations list!

---

## Slide 10: Git Workflow & Deployment Pipeline

```mermaid
sequenceDiagram
    autonumber
    actor RA as Student RA
    participant Local as Local Repo
    participant GitHub as GitHub Main Branch
    participant GHA as GitHub Actions
    participant Live as dbi-lab.com

    RA->>Local: Make & verify changes locally (localhost:4000)
    RA->>Local: git add .
    RA->>Local: git commit -m "Update team member & news post"
    RA->>GitHub: git push origin main
    GitHub->>GHA: Trigger on-push workflow
    GHA->>GHA: Run citation update & Jekyll build
    GHA->>Live: Deploy static site to gh-pages
```

### Commands Summary
```bash
# 1. Check status of changed files
git status

# 2. Stage changes
git add .

# 3. Commit with descriptive message
git commit -m "Add new RA profile and update PRISM recruitment link"

# 4. Push to main branch
git push origin main
```

---

## Slide 11: Troubleshooting & Common Pitfalls

### Common Issues & Solutions

1. **Jekyll build error / server crash**
   * Check YAML front matter syntax (`---` at top and bottom).
   * Ensure strings with colons are wrapped in quotes (e.g. `title: "PRISM: A Pilot Study"`).

2. **Broken Images**
   * Use site-relative paths without leading slashes if required (e.g. `images/team/photo.jpg`).
   * Check image file extension matches case (`.jpg` vs `.JPG`).

3. **Role Icon / Title Not Displaying Correctly**
   * Verify the `role:` key matches an entry in `_data/types.yaml` exactly (e.g. `ra`, `phd`, `postdoc`).

4. **Changes Not Showing on Live Site**
   * Check GitHub Actions tab (`https://github.com/dbi-lab/DBI-Lab-Website/actions`) to confirm the deployment workflow succeeded.
   * Clear browser cache (`Ctrl + F5` or `Cmd + Shift + R`).

---

### Need Help?
* **Repository Docs**: Refer to `agent.md` in the root directory for technical Liquid/Sass specs.
* **Lab Contact**: `dbi-lab@nus.edu.sg`
