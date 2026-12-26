---
title: "From Music Notation to AI: When Familiar Ways of Working Are Not the Limit of the Future"
description: "A viral debate over music notation raises a question for companies: how to change the way knowledge is represented for AI without breaking what already works?"
publishDate: 2026-12-26T03:00:00Z
image: '~/assets/images/insights/from-music-notation-to-ai-how-organizations-represent-knowledge/tr-17-og-cover-en.png'
coverImage: '~/assets/images/insights/from-music-notation-to-ai-how-organizations-represent-knowledge/tr-17-og-cover-en.png'
ogImage: '~/assets/images/insights/from-music-notation-to-ai-how-organizations-represent-knowledge/tr-17-og-cover-en.png'
coverImageAlt: "Two blocks side by side: a notation is not the music, a document is not knowledge."
translationId: notation-knowledge-representation-ai
lang: en
category: trending
contentType: Analysis
funnelStage: [Understanding]
audience: [CEO, COO, CIO]
primaryKeyword: "enterprise knowledge representation for AI"
secondaryKeywords: [enterprise ontology, adopting AI without replacing existing systems, context for AI agents, organizational knowledge, phased AI adoption, AI authority and control, legacy systems and AI]
ctaPrimaryText: 'Assess your AI readiness'
ctaSubtitle: 'Identify your AI readiness level'
assessmentHref: /en/readiness/ai
draft: false
---

In late December 2026, a clip from an online conversation with a technologist with a doctorate spread across Vietnamese social media. According to the newspaper Tien Phong, he argued that music notation is inefficient when viewed through information theory, and suggested a simpler way of writing music in place of the staff. Several people from the music world pushed back. He later said the remark had been cut from a conversation about education in the age of AI, and apologized as the debate continued.

This article does not decide who is right and does not assess any individual. We use the story as an analogy, because the questions in the debate are not only about music. Companies face them too: **how can an organization change the way it represents and uses knowledge when it brings in AI, without breaking what already works?**

One caution about the analogy. Music notation is a system for representing music; an ontology models concepts, entities and relationships in a domain of knowledge. They are different in nature. The analogy is useful for the shared questions it raises about representation, standardization, interpretation and collaboration between people and technology, not because the two are equivalent.

> **Executive summary**
> - Excel sheets, paper forms, an ERP, internal rules and the experience of long-serving staff are the organization's own "notations" for recording and passing on knowledge. They may not be optimal, but they are not accidental.
> - Digitizing documents is not digitizing knowledge. An AI that can read data does not necessarily understand how the business works.
> - AI should not automatically hold decision authority in high-risk activities. It needs context, evidence, authority and accountability.
> - One approach worth weighing: keep the systems you have, standardize and connect the context between them, then bring AI in step by step according to readiness.
> - The four-stage path below is a discussion framework proposed by OKELAS, not a certified methodology.

## What is being debated

According to Tien Phong's report of December 25, 2026, the clip was reshared on the evening of December 24 from a conversation held about a month earlier, in which the speaker was discussing how AI will change the way children are educated. A music producer noted that MIDI data holds pitch, duration, velocity and articulation parameters, so the example given did not capture how a piece of music really works. A director said the staff has lasted centuries because no reasonable replacement exists, and that writing only note names does not handle rhythm. On social media two camps formed: one felt that harsh wording about a long-established notation system was out of place, the other felt the clip distorted the original point about education.

We found only one news source for this episode and have not checked the original remarks. This article therefore does not discuss what was said, only the questions it raises.

## Questions about notation are also questions about organizations

Four questions from the debate have organizational versions:

- Is a representation system that has lasted hundreds of years really the best way to store and pass on information?
- Should a common standard be replaced by simpler, more accessible ways of representing things?
- Can a representation work very well for one person and badly for another?
- If new technology helps machines read, understand and process information better, do people need to change how they represent it?

A manufacturer may run on hundreds of Excel forms, paper procedures, an ERP, internal rules and the experience of staff who have been there for years. These are the ways the organization came to record, store and pass on knowledge. They reflect history, how work is divided and the technology limits of each period. So the question is not simply whether AI can replace them.

## Five analogies

Here are five analogies, each pairing a story from music with an issue in managing organizational knowledge.

![Table of five pairs: the staff is a shared standard and many systems need a shared semantic layer; a notation is not the music and documents are not knowledge; reading symbols is not understanding and AI reading data is not understanding the business; machines do not take every decision and AI needs context, evidence, authority and accountability; new technology adds and existing systems get connected.](~/assets/images/insights/from-music-notation-to-ai-how-organizations-represent-knowledge/tr17-01-five-analogies-en.svg)

*Figure 1. Five analogies between the notation story and organizational knowledge.*

### 1. A common standard is valuable, but it does not force everyone to work the same way

The staff lets composers, players and learners exchange ideas in a shared language, but that does not mean music can only be reached through it. In a company each department represents information its own way: accounting uses a chart of accounts, production uses BOMs and work orders, maintenance uses equipment records, quality uses ISO procedures and forms.

That is why OKELAS's approach does not ask a company to discard its current systems for one piece of software. It is to build a knowledge layer that helps systems and departments understand how each other's information relates. An ontology plays a role closer to a shared language at the semantic level: it does not necessarily replace how each application represents data, but aligns the understanding of objects, concepts, relationships and rules. A machine in a maintenance system, an asset in the ERP and an item in an ISO record can be understood as different views of one entity.

### 2. A representation is not the knowledge itself

A piece of music can be written on a staff, as chords, as MIDI or in simpler symbols, yet the piece is not identical to any of them. Likewise a production process is not the same as the PDF describing it, and hands-on experience in fixing a fault is not the same as one line in a maintenance log.

If a company turns thousands of paper documents into PDFs but still cannot establish the following, it has digitized the storage medium, not the knowledge:

- Which document is currently in force?
- Which rule applies to which step?
- Which equipment relates to which procedure?
- Who is qualified to do this work?
- How was an incident handled before, and with what evidence?

### 3. Being able to encode information is not understanding it

MIDI can describe notes, pitch, timing and duration precisely, but it does not by itself carry the full artistic meaning or intent of the person who wrote the piece. The same applies to AI: reading thousands of ERP rows and hundreds of PDFs does not mean it fully understands how the business operates.

Suppose an AI sees a machine that has stopped, an open maintenance order and a spare part in stock. To make a reliable recommendation it must also know:

- Is the part compatible with this equipment?
- What operating state is the equipment in?
- Does the job need someone with special qualifications?
- Does the maintenance procedure require approval first?
- Is there a warning or evidence linked to this incident?

Readable data is not the same as context. That is why ontology and a knowledge graph belong at the center of the architecture rather than as an add-on to a chatbot: AI needs more than data, it needs to understand the context the data describes.

![Two columns: AI sees a stopped machine, an open maintenance order and a part in stock; AI must understand five context questions on compatibility, state, qualification, approval and evidence.](~/assets/images/insights/from-music-notation-to-ai-how-organizations-represent-knowledge/tr17-02-reading-vs-understanding-en.svg)

*Figure 2. Readable data is not context (illustrative).*

### 4. AI can read, but should not automatically hold the right to decide

In music, software can read a score, analyze its structure, create arrangements or take over part of a player's work. That does not mean every interpretive decision should be handed to a machine. The same holds for a company. AI can read and cross-check records, analyze production data, detect anomalies, propose options, prepare work files and carry out routine tasks it has been authorized to do.

But in high-risk work such as manufacturing, quality and safety, a plausible-sounding answer is not a verified one. A wrong recommendation on handling an incident can cost far more than the few minutes it saved. AI therefore needs to be bounded by authority, evidence and accountability, not only supplied with knowledge. In OKELAS's description, the ontology and knowledge graph supply context; KVM retrieves and verifies against the structure of knowledge; workflow defines who is accountable at each step; a copilot helps carry out the work; and an AI control layer defines what AI may do, under what conditions, and when it must hand off to a person. Deploying AI does not mean handing it autonomy on day one.

### 5. New technology adds to old methods rather than necessarily erasing them

In music, the staff still holds its value while MIDI, notation software and electronic tools open new possibilities. A company does not have to choose between two extremes: keep everything or replace it all with AI. An organization already using an ERP, CRM, MES, CMMS and specialist systems can keep them. What needs to change is how those systems share context, how people reach knowledge and how AI takes part in processes.

From a management view these are three different choices: keep things as they are, replace everything, or connect and standardize step by step. OKELAS's approach is the third: standardize and connect what exists, then bring AI into the right places step by step, rather than asking for the whole operating environment to be rebuilt.

![Three cards: keeping everything leaves context fragmented, replacing everything may break what works, connecting and standardizing step by step is the highlighted choice.](~/assets/images/insights/from-music-notation-to-ai-how-organizations-represent-knowledge/tr17-04-three-choices-en.svg)

*Figure 4. Three choices when bringing AI into existing systems.*

## A four-stage path for evolving alongside AI

From the five analogies, we propose a discussion framework for bringing AI into a company:

1. **Standardize and preserve knowledge (people lead):** digitize documents, procedures, data and experience; build an ontology and knowledge relationships; do not rush to automate.
2. **AI as assistant (AI proposes, people decide):** AI searches, summarizes, cross-checks, explains, flags gaps and proposes options; people review and approve.
3. **AI takes part in the process (AI executes, people supervise):** AI prepares files, updates information, handles routine steps and passes exceptions to the person in charge.
4. **AI authorized to execute (bounded and controlled):** AI takes a goal, breaks down the work and acts in business applications within defined authority, with a traceable record.

An accompanying principle: not every company, department or process needs to reach the same level of automation. This is also not just a technology upgrade path but a change in how the organization works. A production operator does not need to become an AI operator right away; first they need tools that help them find the right procedure, instruction and fault-handling experience. AI can then help them analyze and prepare work, and only once processes are standardized enough and controls exist should it be given authority to execute. This reduces the shock of change while still producing real productivity at each stage.

![A chain of four stages: standardize and preserve knowledge, AI as assistant, AI takes part in the process, AI authorized to execute with limits and control.](~/assets/images/insights/from-music-notation-to-ai-how-organizations-represent-knowledge/tr17-03-four-stages-en.svg)

*Figure 3. Four stages; not every company needs to reach the last.*

## Limits of the analogy

- Notation and ontology differ in nature, and the comparison proves nothing about either. It only helps frame questions.
- By the debate's own participants, a long-lived system often endures because no reasonable replacement exists, and replacing it means handling what it already handles, such as rhythm. The same is true of systems inside a company.
- The four-stage path is a discussion framework, not a commitment on timing or results, and each company may stop at the stage that suits it.
- This article contains no market data or real implementation results.

### Questions for the CEO and head of operations

1. What "notations" does the company use to record and pass on knowledge, and can they understand each other?
2. Can our digitized documents answer "is it in force, which step does it apply to, which equipment does it relate to"?
3. If AI read our ERP data and documents today, what context would it still lack to make a reliable recommendation?
4. For each process, what is AI allowed to do, when must it hand off to a person, and who is accountable?
5. Instead of replacing systems, could we first connect and standardize context between the ones we have?

One way to put it: the question is not whether the old system is good, but whether it can still meet new ways of working. When technology changes, what matters is not erasing everything that exists but building a way for people, knowledge and technology to collaborate.

<!-- EDITABLE:cta START -->

---

**Does your company have the context, evidence and clear authority for AI to do reliable work, or only documents and data?**

→ [Assess your AI readiness](/en/readiness/ai) to identify your AI readiness level.

<!-- EDITABLE:cta END -->

<!-- EDITABLE:links START -->

**Further reading:**

- (pillar) [Organizational AI Readiness — Why AI Alone Won't Make Your Organization More Intelligent](/en/insights/ai/organizational-ai-readiness)
- (related) [Knowledge Graphs for Business: Structure Your Knowledge So It Can Actually Be Used](/en/insights/knowledge-management/knowledge-graph-for-business)
- (related) [How Far Should AI Be Allowed to Go? The Enterprise Case for an AI Control Layer](/en/insights/ai/enterprise-ai-control-layer)
- (related) [KVM: The Layer Between AI Agents and Organizational Knowledge](/en/insights/ai/what-is-kvm)

<!-- EDITABLE:links END -->

## Sources

- Account of the debate: the Hoa Hoc Tro article published by Tien Phong on December 25, 2026. It is the only source found; we read it through a summary of the page content, not paragraph by paragraph, and have not seen the original remarks or the clarification posted on Threads. Further searching found no other news coverage of the episode. Reviewers should re-check the details before publishing.
- The article does not name the people in the debate. If names are needed, check them against the original, which contains a misspelled name.
- KVM and the AI control layer are described as in OKELAS's published articles. The five analogies, the four-stage path and the components mentioned are discussion tools and direction proposed by OKELAS, not a certified methodology and not a full description of deployed features.
- Information on the debate may change after December 26, 2026.
