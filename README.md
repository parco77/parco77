# Hi, I'm Param Kotadiya

**I build AI products for people who don't have an AI team: a cafe owner, a freelancer, someone planning a road trip.**

I'm a B.Tech Computer Science student at Darshan University, Rajkot (2024–2028), based in Jamnagar, India. I'm looking for **AI/ML internships and entry-level roles**, remote or anywhere in the world.

[LinkedIn](https://www.linkedin.com/in/param-kotadiya-315a75306) · [Road trip predictor, live](https://roadtrip-cost.vercel.app) · [TapLoop, live](https://taploop-three.vercel.app)

## My vision for AI

Most AI today is built for large companies. I want to make it useful to small ones. For me that means three things:

- **Useful first.** It should save someone time or money this week, or it isn't finished.
- **Honest about its limits.** I show the error next to the prediction, and I report the models that failed too.
- **A person stays in charge.** AI does the draft. A human approves it.

## AI and machine learning projects

### AI Agent Team
A team of four AI agents you brief from Slack. A Manager agent turns one message into a plan and hands the tasks to a Writer, a Designer and a Builder agent.

- Independent tasks run in parallel, and dependent tasks wait for the output they need
- If a model hits its rate limit, the next one takes over (Gemini, GPT-OSS on Groq and OpenRouter, Claude Code)
- Every result needs a human to approve it or ask for changes
- 57 automated tests passing

`Python` `asyncio` `LLM APIs` `Slack SDK` `SQLite`

### [Road Trip Cost Predictor](https://github.com/parco77/roadtrip-cost-predictor)
Predicts what a road trip in India will cost for a hatchback, a sedan and an SUV. Separate models for fuel, tolls and mileage feed the final cost model. [Try it live](https://roadtrip-cost.vercel.app).

- **R² 0.98, average error ₹292 per trip**, measured the way a real user would use it
- With fuel and tolls known, one engineered feature cut the error from ₹139 to ₹34, beating Random Forest and Gradient Boosting
- Trained on 25,000 generated trips, plus 840 real road distances collected from OSRM. The README explains what that means for the results
- 70 API tests

`Python` `scikit-learn` `Pandas` `FastAPI` `React`

### [TapLoop](https://taploop-three.vercel.app)
Digital loyalty cards for cafes. Customers scan a QR code and collect stamps on their phone, with no app to download. Works in English, Hindi and Gujarati.

- **AI writing assistant** built on the OpenAI API (in pilot). It asks for consent first, sends no customer data, checks the model's output and limits usage
- Each cafe's data is kept separate inside the database itself
- Private code, live website

`TypeScript` `Next.js` `NestJS` `PostgreSQL` `OpenAI API`

### AI Developer Crew (prototype)
Four Gemini agents (product manager, frontend, backend and QA) that turn a project idea into a spec, code and a review, with progress streamed live to a dashboard.

`Node.js` `Express` `Gemini API`

## Other things I've built

- **Online product catalogue for a bathroom-fittings brand:** 464 products in 20 collections, with search and an enquiry list that customers send by email. `Next.js` `Tailwind CSS`
- **Factory management system:** stock, production, orders and GST invoices for a sheet and scrap metal business. `TypeScript` `PostgreSQL`

## What I work with

| Area | Tools |
|---|---|
| Machine learning | Python, Pandas, NumPy, scikit-learn, TensorFlow/Keras |
| AI engineering | LLM APIs, prompt design, multi-agent systems |
| Building the product | FastAPI, SQL, JavaScript, React |

**How I build:** I use AI coding tools such as Claude Code every day. I decide what to build, set the rules, test the result and stand behind it.

## Let's talk

If you're hiring for AI/ML, or want to build something useful with AI, message me on [LinkedIn](https://www.linkedin.com/in/param-kotadiya-315a75306).
