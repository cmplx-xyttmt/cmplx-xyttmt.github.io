+++
title = 'Projects'
author = "Isaac Owomugisha"
description = "Things Isaac Owomugisha has built: learning tools, an agent on a Fly.io Sprite, a course for heuristic contests, and work at Sunbird AI."
+++

Things I've built, newest work first. Some of it is for learning, some came out of hackathons, and
the last section is from my time at Sunbird AI. On the recent projects I work with coding agents
(mostly Claude Code), and each entry says so where the agent wrote a lot of the code.

## Current work

### [acu-primer](https://github.com/cmplx-xyttmt/acu-primer)
A lesson player and the tool that writes its lessons. An author turns a textbook section into
short interactive lessons. Each wrong answer the lesson plans for has its own help: a hint aimed
at that mistake, a simpler question, or both. Claude drafts a lesson from a few book pages, code
checks the draft before anything is saved, and a person signs the lesson off before students see it.

You can [try the live demo](https://acu-primer.cmplxxyttmt.workers.dev). It's a work in progress,
and much of the code was written with Claude Code.

**Technologies used**
- TypeScript and Svelte 5
- Cloudflare Workers with D1

### [job-agent](https://github.com/cmplx-xyttmt/job-agent)
My entry for Hacksgiving, Fly.io's one-week hackathon in November 2026. An agent lives on a
Fly.io Sprite, a small computer that sleeps between runs and keeps its disk. Twice a week it reads
18 job boards and the Hacker News "Who is hiring?" thread, and scores each posting against a
profile, skill by skill. Every score has to quote the posting it came from. The results go to a
phone app.

The part I'd point you to is in the README: the agent runs with every permission, so the API key
it needs is held by a gateway and never sits on the machine. Built in a week with Claude Code.

**Technologies used**
- Python (standard library only on the Sprite)
- Claude Code running headless, with three skills
- Cloudflare Workers, Firebase push, an Android app

### [Heuristic guide](https://github.com/cmplx-xyttmt/heuristic-guide)
A ten-level course for heuristic optimisation contests such as AtCoder Heuristic Contest,
CodinGame and the ICPC Challenge. Each level ends in a grader. It re-runs a baseline on the same
seeds and time limit, and passes your solver only if the improvement is bigger than the noise
between runs. It's unfinished: the graders are calibrated for the early levels so far.

There's no hosted version yet. Clone the repo and open `guide/index.html`.

**Technologies used**
- Python, standard library only
- Plain HTML for the guide

### [Cryptopals](https://github.com/cmplx-xyttmt/cryptopals)
I'm working through the [Cryptopals](https://cryptopals.com/) cryptography challenges. I write
the code, and Claude critiques it instead of writing it. For the harder ideas we build small
interactive widgets, and those end up in the posts:
[Learning Cryptography with an AI Guide]({{< relref "posts/6_cryptopals_ai_tutor" >}}) and
[the one on threat models]({{< relref "posts/8_cryptopals_threat_models" >}}).

**Technologies used**
- Python and pytest
- Plain HTML and JavaScript for the widgets

## Earlier projects

### [Uganda Coffee Traceability](https://github.com/cmplx-xyttmt/uganda-coffee-traceability)
A prototype that answers one question about a GPS point: was coffee growing here in 2020? The end
of that year is the cutoff in the EU Deforestation Regulation (EUDR). The data is about 97,000 polygons
that I vectorised in Google Earth Engine from the Forest Data Partnership's 2020 coffee
probability map. They sit in PostGIS, and a GraphQL query runs a point-in-polygon check. The map
shows districts first and loads a district's plots when you click it.

It's a first step, and it can't prove a plot is compliant. Write-up:
[Exploring EUDR Coffee Traceability for Uganda]({{< relref "posts/4_coffee_traceability" >}}).

**Technologies used**
- Django (GeoDjango) and GraphQL
- PostGIS
- React and Leaflet

### [AcuGemma](https://github.com/cmplx-xyttmt/acu-gemma)
An offline AI tutoring app for primary-school learners in rural Uganda, built for the Google
Gemma 3n hackathon in 2025. The model runs on the phone, so it works without a connection. I
wrote about the motivation and design in
[AcuGemma Version 0.1]({{< relref "posts/3_acugemma" >}}).

**Technologies used**
- Android (Kotlin)
- Gemma 3n, running on the device through MediaPipe

### [Acu2Brain](https://github.com/cmplx-xyttmt/acu-2brain) *(not deployed)*
A personal knowledge tool built around one loop: capture something, have it come back later,
and practise it. It has semantic search over what you capture. It was never deployed, and the repo was
last updated in August 2026.

**Technologies used**
- Django and Django REST Framework
- Next.js and Tailwind
- PostgreSQL with pgvector, Redis

## At Sunbird AI

I worked at [Sunbird AI](https://sunbird.ai/) from May 2020 to October 2023. Two of these
repositories are no longer public, so they have no link.

### Sunbird AI Translate
A translation platform between English and Ugandan languages.
- I deployed the models to the cloud, first on AWS and later on GCP.
- I led development of the translation API, working on the backend and deployment.
- I built the frontend for the translation portal.

**Technologies used**
- FastAPI
- GCP Vertex AI for the models and Cloud Run for the app
- React

### [Twitter data analysis of Uganda's Covid-19 discourse](https://github.com/SunbirdAI/covid19-uganda-twitter-data-analysis)
We collected tweets from Uganda about Covid-19 in 2020 and 2021. The aim was to measure sentiment
about the government's operating procedures, track misinformation, and help the Ministry of
Health target its messaging.
- I set up the pipeline that collected the tweets.
- I labelled data and did simple statistical analyses and charts.

**Technologies used**
- Python and the Twitter API
- Seaborn for charts, Streamlit for a basic interface

### Noise monitoring
Sensors in Ugandan cities measure decibel levels, and the system reports on them against
environmental regulations.
- I set up the infrastructure the sensors send data to: AWS IoT to process the messages and a
  Django application to store and analyse the data.
- I built a frontend that shows live noise levels on a map and produces a report.

**Technologies used**
- Django and React
- AWS IoT
