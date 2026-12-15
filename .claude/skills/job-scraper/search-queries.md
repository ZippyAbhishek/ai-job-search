# Search Queries for Job Scraper

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. None ship with AI Job Search: copy the ones for your market from [community-portals](https://github.com/ai-job-search-dev/community-portals) or build one with `/add-portal`.

The query templates below are WebSearch fallbacks for portals without a CLI, company career pages, or when a CLI fails.

**Language scope:** Search terms are listed in English and Hindi to match the declared working languages. English is likely to return the broadest set of Bengaluru technology roles; use Hindi terms as an additional query where useful. Language requirements for a job itself are evaluated using the Language Gate in `04-job-evaluation.md`.

## Search Sites

- **LinkedIn Jobs** - Bengaluru, Karnataka, India.
- **Company career pages** - search directly via Google for Bengaluru openings.
- No additional portal preference has been provided. Portal CLIs can be added from `.agents/skills/` when desired.

## Query Categories

### Priority 1: Java Architecture and Technical Direction

These align with the stated goal of moving into Java Architect or Associate Architect roles.

#### Plain terms (portal CLIs)

```
Java Architect
Associate Java Architect
Java Solution Architect
Java Technical Architect
Java Platform Architect
जावा आर्किटेक्ट
जावा सॉल्यूशन आर्किटेक्ट
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Java Architect" Bengaluru
site:linkedin.com/jobs "Associate Architect" Java Bengaluru
site:linkedin.com/jobs "Java Solution Architect" Bengaluru
site:linkedin.com/jobs "Java Technical Architect" Bengaluru
```

### Priority 2: Enterprise Java and Distributed Systems Architecture

These focus on the candidate's Java, Spring Boot, microservices, and enterprise system experience.

#### Plain terms (portal CLIs)

```
Enterprise Java Architect
Microservices Architect Java
Spring Boot Architect
Distributed Systems Architect Java
जावा माइक्रोसर्विसेज आर्किटेक्ट
स्प्रिंग बूट आर्किटेक्ट
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Enterprise Java Architect" Bengaluru
site:linkedin.com/jobs "Microservices Architect" Java Bengaluru
site:linkedin.com/jobs "Spring Boot Architect" Bengaluru
site:linkedin.com/jobs "Distributed Systems Architect" Java Bengaluru
```

### Priority 3: Senior Java Engineering and Technical Leadership

Adjacent roles that build on the candidate's senior software development and technical lead experience.

#### Plain terms (portal CLIs)

```
Senior Java Engineer
Senior Java Developer
Java Technical Lead
Lead Backend Engineer Java
सीनियर जावा इंजीनियर
जावा टेक्निकल लीड
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Senior Java Engineer" Bengaluru
site:linkedin.com/jobs "Senior Java Developer" Bengaluru
site:linkedin.com/jobs "Java Technical Lead" Bengaluru
site:linkedin.com/jobs "Lead Backend Engineer" Java Bengaluru
```

### Priority 4: Performance, Reliability, and Platform Engineering

A broader set of roles matching production performance and observability experience.

#### Plain terms (portal CLIs)

```
Java Performance Engineer
Java Platform Engineer
Application Performance Engineer Java
Site Reliability Engineer Java
जावा परफॉर्मेंस इंजीनियर
जावा प्लेटफ़ॉर्म इंजीनियर
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Java Performance Engineer" Bengaluru
site:linkedin.com/jobs "Java Platform Engineer" Bengaluru
site:linkedin.com/jobs "Application Performance Engineer" Java Bengaluru
site:linkedin.com/jobs "Site Reliability Engineer" Java Bengaluru
```

## Location Filter

- **Ideal:** Bengaluru, Karnataka, India.
- **Acceptable:** Bengaluru only, per candidate instruction.
- **Borderline:** Not specified; confirm before widening beyond Bengaluru.
- **Too far:** Roles based outside Bengaluru, unless the candidate later expands the location scope.
- Remote and hybrid preferences have not been specified; check whether any role requires Bengaluru office attendance.

## Language Filter

Working languages and levels are listed in `CLAUDE.md`: English (proficient) and Hindi (proficient). Apply the Language Gate in `04-job-evaluation.md` to requirements for the role itself, not the language an advertisement is written in.

## Date Filter

Only include jobs posted within the last 14 days, matching `/scrape` Step 1b.3. If a posting date cannot be determined, include it but flag it as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and add 2-3 custom queries for that focus. For example, `/scrape [focus_area]` means using the relevant category queries plus custom focus-specific queries.
