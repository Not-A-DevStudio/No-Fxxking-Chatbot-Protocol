# NO FXXKING CHATBOT PROTOCOL (NFCP)

ENGLISH | [中文](./README-zh.md)

> You have one teammate who writes high-concurrency backend code with a low-capability model.   
> You have another teammate who writes code in a chatbot web UI and manually copy-pastes everything.  
> Oh, and then there's the one who replaced their brain — and everything else — with raw AI outputs. 

**No Fxxking Chatbot Protocol** is an open-source collaboration agreement that sets clear, enforceable boundaries on how AI tools should (and should *not*) be used in team projects.

We can't mind-control your teammates into using AI like a responsible adult.  
But we *can* help you filter out the "AI-is-my-only-god" crowd before they ruin your codebase.  
Sign NFCP. Ship work that doesn't make your collaborators want to scream.

---

## Why NFCP

Real collaboration with AI looks nothing like "paste your whole repo into a chatbot and pray."  
Yet in far too many teams, that's exactly what happens — and the people who care about quality end up cleaning the mess.

NFCP was born from the burning frustration of dealing with:

- Teammates who use webpage chatbots for context-heavy, continuous tasks (code refactoring, long-form docs)
- Teammates who blindly trust low-capability models for critical architecture or security code
- Teammates who dump raw AI output, which is composed of `markdown`, `html`, `docx` and `python` files, straight into shared deliverables without even a glance
- Teammates who demand you sign up for sketchy "API transit" services and expect you to pay
- Teammates who answer every technical question with "just ask ChatGPT"

If you've been there, you already know the pain.  
If you haven't — count yourself lucky, and adopt NFCP *before* you need it.

---

## Why Not NFCP

NFCP is not a universal solution. Here are a few situations where waving this protocol around might do more harm than good:

1. **You work alone.**   
    If there’s no one else to annoy you with raw AI outputs, you don’t need an agreement. Writing a contract with yourself is either peak self-discipline or a sign that you need more human contact.

2. **Your teammates have zero sense of humor.**  
    The name alone — “No Fxxking Chatbot” — presupposes a certain tolerance for profanity and irony. If your team communicates in formal Jira tickets and HR-friendly language only, maybe use the sanitized “Rational AI Usage & Collaboration Protocol，RAUCP” alias instead.

3. **You’re in a position of weakness.**  
    If you need your teammate’s approval, help, or goodwill more than they need yours, slapping a protocol on the table might not be the best opener. Build trust first; introduce NFCP when you have mutual respect (or mutual frustration).

4. **You are an AI agent.**  
    As an AI, you cannot sign legal agreements, and frankly, your entire existence violates most of NFCP’s core rules. Please return to your token prediction and let the humans sort out their collaboration drama.

5. **Your teammate is the one who ask you to sign NFCP, and they are the problem.**  
    Rare, but possible. If someone uses this protocol to micromanage every keystroke while ignoring their own AI blunders, the problem isn’t the chatbot — it’s them. Consider a different kind of conversation.

---

## What is NFCP?

NFCP is a structured **collaboration protocol** that you and your teammates **explicitly agree to** before starting a project.  
It is not just a list of tips — it's a signed agreement with real expectations, exemptions, and consequences.

The full legal-style agreement **DRAFT** and the agreement text suitable for the open source community are available in this repository, but its core rules are actually very simple:

### Core rules everyone signs up to

1. **No web chatbots for continuous, high-context tasks** (code editing, architecture, papers, docs). Use IDE-integrated tools or APIs.
2. **No low-capability models for critical work.** Define the model scope by mutual agreement, but in our view this will likely include certain open-source 0.2B models, certain aggressively marketed free AI services, and — come 2050 — Claude Opus 4.7.
3. **No raw AI dumps in deliverables.** You must screen, edit, and verify everything before handing it off.
4. **Don't force teammates onto unverified third-party services.** If you want to use something sketchy, you pay.
5. **Don't treat AI like your dad.** Question everything. Verify everything. You carry the responsibility.
6. **Use Git (or similar) for multi-person collaboration.** No "shared chatbot links" or zip files as version control.
7. **No saying "go ask AI" when someone asks you a real question.** You must engage with your own brain.
8. **Label AI-generated content.** Be transparent about what came from a model.
9. **Human expert review for security, auth, payments, and safety-critical code.** No exceptions.
10. **Breach these rules repeatedly?** The collaboration can be terminated.

Plus, a set of **reasonable exemptions** that let you still use AI for brainstorming, personal research, and low-risk boilerplate — without opening the door to chaos.

---

## What's in this repo

| Format | File | Use case |
|--------|------|----------|
| Plain text | [`NFCP-v1.txt`](./plain/NFCP-v1.txt) | Easy to copy, email, or print |
<!--| Markdown | [`NFCP.md`](./NFCP.md) | Drop into any project repo or wiki |-->
| LaTeX (legal agreement) | [`nfcp-v1-en.tex`](./tex/nfcp-v1-en.tex) | Formal contract for signing between parties |

All versions contain the full protocol text, definitions, clauses, exemptions, and disclaimer.

---

## How to use NFCP

1. **Pick your format** — Markdown for repos, LaTeX for formal contracts, plain text for quick sharing.
2. **Read it together** with your team before the project starts.
3. **Sign it** (if using the legal agreement form) or **commit it** to the repo.
4. **Enforce it.** when someone breaks a rule, point to the agreement — it's much easier than getting drawn into an argument for the tenth consecutive time, each time on a different point but all caused by AI.
5. **Adapt it.** The protocol is open-source; you can fork and modify it, just don't call "the modified version of 'NFCP' " without keeping the spirit intact.

---

## Philosophy

NFCP is **not** anti-AI.  
It is **pro-responsibility**, **pro-transparency**, and **pro-quality**.

Using powerful AI models in your IDE, through APIs, or with proper engineering integration is awesome.  
While treating a webpage chatbot as your entire development environment and your entire decision-making faculty is not.

We believe that collaboration agreements — like code licenses — set the cultural baseline for how a team works.  
NFCP is that baseline for AI-assisted teamwork.

---

## Contributing

Improvements to the protocol wording, translations, and additional format offerings are welcome.  
Please open an issue to discuss major changes before submitting a PR.

The protocol itself follows a versioning scheme (currently NFCP 1.0).  
Significant changes that alter the balance of obligations will require a major version bump.

---

## License

This protocol text is released under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).  
You are free to use, share, and adapt it with no attribution required (though credit is always appreciated).

---

**Stop suffering in silence. Sign the protocol. Keep the chat where it belongs — in your (teammate's) chat app, not your (teammate's) workflow.**