<img src="./header.svg" width="100%" alt="Terminal window reading HARDIK. Hardik Sachdeva, CSE at DTU. Builds RAG systems and full-stack apps.">

I'm a second-year Computer Science student at Delhi Technological University. I build retrieval systems that cite their sources, and the web apps around them. I also co-head Neural AI, DTU's AI/ML society.

**Open to paid remote internships in software and AI/ML.**

[Email](mailto:hardiksachdeva.cs@gmail.com) · [LinkedIn](https://www.linkedin.com/in/hxrdik-sachdeva)

## Projects

### [LexBridge](https://github.com/hxrdikk21/lexbridge)

India replaced its criminal laws, so the old section numbers people know no longer match. LexBridge maps IPC to BNS, CrPC to BNSS and the Evidence Act to BSA, shows what changed, and answers plain-English questions with citations to the sections.

I measured each retrieval step on a 30-question test set:

| Setup | Right section in top 5 | Median latency |
|:--|--:|--:|
| Vector search | 50.0% | 41 ms |
| + keyword search | 50.0% | 40 ms |
| + reranker | 53.3% | 721 ms |
| **+ query routing, rewriting and knowledge graph** | **96.7%** | **706 ms** |

The first three setups have no old-to-new section lookup, which 12 of the 30 questions need.

`FastAPI` `PostgreSQL + pgvector` `Neo4j` `React` `Docker`

### [LabelSafe](https://github.com/hxrdikk21/label-safe)

Checks a list of medicines against each other and against your foods, conditions and allergies, then quotes the FDA label passage behind every warning. Fixed rules decide what is dangerous. The language model only explains a finding, and can never create, soften or hide one. It's a research prototype, not medical advice.

`FastAPI` `PostgreSQL + pgvector` `React` `Gemini`

### [Movie Recommendation System](https://github.com/hxrdikk21/movies-recommendation-system)

Suggests similar films from a dataset of over 45,000, using TF-IDF and nearest neighbours, with live details from TMDb.

`Python` `scikit-learn` `Streamlit`

### [SignSync](https://github.com/jhanikhilnath/Brainwave2.0_SignSync)

A team project from the 36-hour Brainwave 2.0 hackathon: a game-style app for learning Indian Sign Language, with live feedback from your camera.

`React` `Flask` `MediaPipe`

## Hackathons

- **1st place, Build With Gemma** (Google × AIMS-DTU), July 2026
- **1st place, Campus Innovation Challenge** (DTU, 50+ teams), February 2026

## Tools I use

| | |
|:--|:--|
| **Languages** | Python, C++, JavaScript, TypeScript |
| **AI / ML** | RAG, embeddings, reranking, scikit-learn, Pandas, NumPy |
| **Backend** | FastAPI, Node.js, Express, PostgreSQL, MongoDB, Neo4j |
| **Frontend** | React, Next.js, Tailwind CSS |
| **Tooling** | Git, Docker, Postman, Vercel |
