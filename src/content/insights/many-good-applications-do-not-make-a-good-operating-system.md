---
title: "Many Good Applications Do Not Automatically Make a Good Operating System"
description: "An ERP job posting raises a bigger question: good software alone does not add up to a working system. Digitize step by step, but set a target architecture and governance first."
publishDate: 2026-12-29T04:00:00Z
image: '~/assets/images/insights/many-good-applications-do-not-make-a-good-operating-system/tr-19-og-cover-en.png'
coverImage: '~/assets/images/insights/many-good-applications-do-not-make-a-good-operating-system/tr-19-og-cover-en.png'
ogImage: '~/assets/images/insights/many-good-applications-do-not-make-a-good-operating-system/tr-19-og-cover-en.png'
coverImageAlt: "Two blocks side by side: many good applications, each solving one pain point; a good system needs architecture from the start."
translationId: digital-architecture-before-more-software
lang: en
category: trending
contentType: Analysis
funnelStage: [Consideration]
audience: [CEO, COO, CIO]
primaryKeyword: "digital architecture for manufacturers"
secondaryKeywords: [ERP and MES integration, step-by-step digital transformation, single source of truth, integration governance, fragmented enterprise data, AI readiness]
ctaPrimaryText: "Assess your AI readiness"
ctaSubtitle: "Identify your organization's AI readiness level before you scale"
assessmentHref: /en/readiness/ai
draft: false
---

A manufacturing company is hiring an ERP operations specialist. Among the duties, two lines are about fixing lost connections between the ERP and two other systems. That small detail points to a larger question about digital architecture for manufacturers: the more a company digitizes, why does it end up needing people to keep its software talking to each other?

This article does not judge that company or any software vendor. We use the posting as a starting point and then examine a mechanism many companies may recognize in themselves.

> **Executive summary**
> - A job posting does not prove an architecture problem. It is, however, a suggestive sign of a common situation: software is added one need at a time, and then connecting and maintaining it becomes a job of its own.
> - The issue is not using many applications. It is making deployment decisions without an overall strategy. Many good applications do not automatically add up to a good operating system.
> - A company does not have to buy one big platform or replace everything it has. It can pick suitable platforms and solve one pain point at a time, as long as a target architecture and governance principles exist from the start.
> - The four-stage scenario and six principles below are a hypothetical architecture and a discussion framework from OKELAS, not survey results or a description of a real company.

## One job posting, one question

First, what the posting actually says. It describes a building-materials manufacturer of roughly 100–499 employees that runs multiple mixing stations. It mentions one ERP system and three other systems, referred to by short names that we leave out to keep the company anonymous. The role is an ERP operations and development specialist. Notable duties include running the company's software, resolving lost connections between the ERP and two of the three other systems, checking and controlling ERP data, supporting and training users, rolling out new processes in the ERP, and managing permissions and user accounts.

It is just as important to say what the posting does **not** say. It does not explain why connections drop, does not describe what the other three systems do, and does not tell us whether the company has a digital architecture. Most of the duties concern running the ERP, its data and its users, not only linking systems. So we draw no conclusion about this company.

What we take from it is a question. Why would a manufacturer need a dedicated person for the work between systems? Is it a purely technical matter, or a sign of something bigger in how companies accumulate software? Our analytical view is that many companies are probably in a state of accumulating applications for individual needs without a unified digital architecture. That is analysis, not something the posting proves.

## When each application solves a pain point and the whole becomes a new problem

The formation mechanism usually follows a natural sequence. Finance needs an ERP for accounting, purchasing and inventory. Production needs a system to run the plant: stations, materials, recipes and each batch. Management needs a work-management platform. Other departments have specialist tools of their own. Each decision is reasonable when it is made. Then the systems have to exchange data, and problems appear that no single application faces: slow synchronization, duplicated records, the same concept defined differently, inconsistent permissions, and the work of maintaining the connections.

![A chain of six steps: finance needs an ERP, production needs a plant system, management needs a work platform, other teams add specialist tools, systems must exchange data, and the result is a new problem of sync, duplicates, definitions, permissions and upkeep.](~/assets/images/insights/many-good-applications-do-not-make-a-good-operating-system/tr19-01-from-pain-to-system-en.svg)

*Figure 1. From individual needs to a system-wide integration problem.*

A common assumption is that an API connection is enough. An API moves data from one place to another. It does not resolve differences in business meaning.

As an illustration, take the word "completed" on an order. It can mean the batch has been produced at the station, the goods have reached the site, or the invoice has been issued. Three departments use three meanings, and each is correct in its own system. When the data travels through an API, the word goes along but its meaning does not. No system is wrong; no one has decided which meaning is the official one.

![Two blocks: an API moves data between systems but does not create a shared business meaning; the word completed may mean produced, delivered or invoiced.](~/assets/images/insights/many-good-applications-do-not-make-a-good-operating-system/tr19-02-api-vs-meaning-en.svg)

*Figure 2. Connecting data versus agreeing on meaning (illustrative).*

This leads to a notable paradox. Companies invest in software to depend less on people, yet the more systems they have, the more people they need to keep them coordinated. We do not attribute this to a fault in SaaS or ERP, and we do not assume every application is SaaS. It is a problem of architecture governance and deployment sequence, not of any one type of technology.

## A different path: step by step, with a target architecture

Here is a hypothetical scenario for a manufacturer of similar size. It does not describe the company in the posting, and it is not the result of a delivered project.

![A chain of four stages in a hypothetical scenario: standardize the core, digitize production, digitize management, integrate and use data.](~/assets/images/insights/many-good-applications-do-not-make-a-good-operating-system/tr19-03-four-stages-en.svg)

*Figure 3. Four stages of the hypothetical scenario; each delivers value on its own.*

Stage one is standardizing the core business. The company chooses the ERP as its main business management system, standardizes finance, purchasing, inventory and master data, and identifies the official source for each kind of data. With that done, systems that arrive later have a clear place to attach.

Stage two is digitizing production. The company selects a manufacturing execution system that fits, to manage stations, materials, recipes, batches and quality. The most important step here is deciding which data belongs to the production system and which must flow to the ERP, before writing the first line of connection.

Stage three is digitizing management. The company introduces workflow or a work-management platform, but only for processes with a real need, and without creating another place to record what the ERP or the production system already holds.

Stage four is integration and data use. The company standardizes APIs, events and data-exchange rules, builds a data dictionary and shared business context, implements integrations in priority order, and creates the conditions for cross-system reporting and AI.

None of this has to happen at once, or in this exact order for every company. The principle is that each stage delivers value on its own without closing off the next. What differs from the path of natural accumulation is that the destination is on the map from day one, even if the road is cut into small pieces.

## Six principles before choosing software

These principles are not tied to any product, and they can be set before the company decides to buy anything.

![Table of six principles with self-check questions: Single Source of Truth, Data Ownership, API-first, Data Portability, Process Ownership, Integration Governance.](~/assets/images/insights/many-good-applications-do-not-make-a-good-operating-system/tr19-04-six-principles-en.svg)

*Figure 4. Six governance principles to set before choosing software.*

**Single Source of Truth.** For each important kind of data, decide which source is official. When two systems hold the same information, know which one may edit it and which only reads it.

**Data Ownership.** Each data domain needs a unit accountable for its quality, not simply "IT".

**API-first.** When choosing software, the ability to integrate and exchange data is a criterion on par with features.

**Data Portability.** The company keeps control of its data when it changes vendors, whether the system runs in the cloud or on premises.

**Process Ownership.** Each process is executed in one system that is primarily responsible for it, rather than partly in several places.

**Integration Governance.** Connections and system changes are managed centrally: who may change what, what the change affects, who is told.

This does not require buying an expensive integration platform right away. What matters is shared standards and architecture. An integration platform, if needed, comes later and serves that architecture rather than replacing it.

## When the company wants to move toward AI

This is where the story meets a widespread expectation. AI cannot repair scattered data and unstandardized processes on its own. A chatbot connected to many applications does not mean AI understands the business.

To work reliably, AI needs context, business definitions, trustworthy data sources, access rights and evidence. Back to the example: if "completed" has three meanings, an AI reading all three systems will answer confidently, but not necessarily with the meaning the asker needs. So before expecting AI to carry out work across systems, a company needs a knowledge foundation and control mechanisms.

Two things are worth keeping apart. Integrating applications lets software exchange data. Creating a unified knowledge layer gives that data a shared meaning: what each concept is, which source it comes from, who may use it, where the evidence sits. The first connects systems. The second lets them work together in a way that makes sense.

## Where OKELAS may fit

OKELAS is not a replacement ERP, and it does not ask a company to drop its specialist applications. Its approach is a knowledge and operations-coordination layer that sits above or alongside existing systems: linking data to business concepts, keeping the source and reliability of information, supporting process coordination across systems, and setting limits on what AI may do. That describes an approach, not a feature list.

The most value usually lies in the early stages: assessment, knowledge standardization and shaping the target architecture. A company does not have to finish its digital transformation first. Nor is there any assumption that it must use OKELAS or any specific vendor; the principles above hold whichever tools you choose.

## A closing thought

Digital transformation is not a race to own more software or to adopt AI sooner. It is the work of building an operating system in which each component has a clear role, data carries meaning and processes can coordinate with one another.

Slow and steady does not mean slow transformation. It means each investment made today keeps its value as the company grows over the next five or ten years.

### Questions for executives

1. For each important kind of data (customers, orders, production batches, inventory), where is the official source and who is accountable for it?
2. Do key business words such as "completed", "approved" or "shipped" mean the same thing in every system?
3. How much daily work exists only to keep systems consistent with each other, and who is doing it?
4. Before choosing the next application, do we have a target architecture and integration standards to check it against?
5. If we let AI read data from several systems today, would it understand terms the way we do?

<!-- EDITABLE:cta START -->

---

**Does your organization have the data, context and controls for AI to work reliably across systems?**

→ [Assess your AI readiness](/en/readiness/ai) to identify your organization's AI readiness level before you scale.

<!-- EDITABLE:cta END -->

<!-- EDITABLE:links START -->

**Read more:**

- (pillar) [Digital Transformation for Manufacturing SMEs: What It Really Means](/en/insights/business-operations/digital-transformation-manufacturing-sme)
- (related) [ERP Governance: Defining Responsibility After Go-Live](/en/insights/erp/erp-governance)
- (related) [Knowledge Graphs for Business: Structure Your Knowledge So It Can Actually Be Used](/en/insights/knowledge-management/knowledge-graph-for-business)
- (related) [Organizational AI Readiness — Why AI Alone Won't Make Your Organization More Intelligent](/en/insights/ai/organizational-ai-readiness)

<!-- EDITABLE:links END -->

## Source notes

- The facts about the situation come from a job posting on a job board, which we noted on 29 December 2026. We deliberately do not name the company, the systems, the location or the site, because the purpose of this article is to analyze a common mechanism, not to evaluate a specific employer or vendor, and anonymity avoids affecting their reputation or image. The posting may be adjusted afterwards.
- The posting tells us only the industry, the headcount range, that the company runs multiple production stations, that it uses one ERP plus three other systems, and the duties of the role. Everything else in this article is analysis or a hypothetical architecture from OKELAS.
- The four-stage scenario, the six governance principles and the "completed" example are hypothetical architecture and illustration for discussion. They are not survey results, not a description of a real company and not a guarantee of results. They are a discussion framework proposed by OKELAS, not a certified methodology.
- The description of OKELAS's approach is an orientation, not a complete list of delivered features.
- This is a governance perspective, not product-selection or legal advice.
