# S Hari Balaji

I build full-stack web apps in TypeScript and JavaScript, and practise data structures and algorithms in C++. Currently working on retrieval-augmented code search and backend caching.

## Projects

### [CodeBase](https://github.com/HariBalaji24/CodeBase) · [live](https://code-base-xi.vercel.app)

Ask questions about a GitHub repository in plain English and get answers that cite the source lines.

- Splits code along its syntax tree (Tree-sitter) before embedding it.
- Combines BM25 keyword search with vector search (ChromaDB).
- An agent picks between tools such as code search, symbol lookup and a dependency graph.
- Indexing runs as background jobs (BullMQ, Redis).
- Benchmarked with 30 questions each on `gin`, `requests` and a NestJS starter: 86.4% retrieval hit rate@8 on all three.

`Next.js` `TypeScript` `Express` `PostgreSQL` `ChromaDB` `Redis`

### [FitNow](https://github.com/HariBalaji24/FITNOW) · [live](https://fitnow-zeta.vercel.app)

Builds a weekly workout and meal plan from a short questionnaire, then shows what to do today.

- AI coach proposes plan changes as before-and-after cards. Nothing is saved until you approve, and changes can be undone.
- Falls back across several free models when one fails.
- Groups with invite codes, weekly leaderboards and challenges.
- Progress charts, personal records, streaks and badges.

`React` `Express` `PostgreSQL` `TanStack Query` `Tailwind CSS` `OpenRouter`

### [AniStack](https://github.com/HariBalaji24/Anistack) · [live](https://anistack-wine.vercel.app)

Tracks anime and manga progress using data from the Jikan API, with JWT sign-in, watch and read lists, and remaining episode or chapter counts.

`MongoDB` `Express` `React` `Node.js`

## Toolbox

| Area | Tools |
|---|---|
| Languages | C++, Python, JavaScript, TypeScript |
| Frontend | React, Next.js, Tailwind CSS |
| Backend | Node.js, Express, REST APIs |
| Data | PostgreSQL, MongoDB, Redis, ChromaDB |

## Problem solving

[![LeetCode stats](https://leetcard.jacoblin.cool/sharibalaji2006?theme=dark&font=Inter&ext=heatmap)](https://leetcode.com/sharibalaji2006)

## Contact

[LinkedIn](https://www.linkedin.com/in/hari-balaji) · [sharibalaji2006@gmail.com](mailto:sharibalaji2006@gmail.com)
