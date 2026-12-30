---
title: "Your AI Agent Is Logged In as Your Accountant. Now What?"
description: "An accountant let an AI agent post entries using their own login. A practical access model for CFOs: what AI may read, draft and never do in your ledger."
publishDate: 2026-12-30T04:00:00Z
image: '~/assets/images/insights/ai-agent-logged-in-as-your-accountant/tr-20-og-cover-en.png'
coverImage: '~/assets/images/insights/ai-agent-logged-in-as-your-accountant/tr-20-og-cover-en.png'
ogImage: '~/assets/images/insights/ai-agent-logged-in-as-your-accountant/tr-20-og-cover-en.png'
coverImageAlt: "Two blocks side by side: telling the agent not to delete, and never granting delete permission."
translationId: ai-agent-accounting-access
lang: en
category: trending
contentType: Analysis
funnelStage: [Understanding]
audience: [CEO, CFO, Chief Accountant]
primaryKeyword: "AI agent access controls in accounting"
secondaryKeywords: [agentic AI internal controls, AI bookkeeping risk, least privilege AI agents, MCP accounting, human in the loop finance, MISA API]
ctaPrimaryText: "Assess AI Readiness"
ctaSubtitle: "Evaluate your organization's readiness before scaling AI deployment."
assessmentHref: /en/readiness/ai
draft: false
---

> **Executive summary**
>
> - The main risk is not that AI can propose journal entries. It is which identity the agent uses and what that identity may do.
> - A browser agent running on a staff login can inherit every permission that person holds.
> - An API can create a safer route, but "API" does not mean "read-only". Check each function.
> - Before disciplining anyone, check what your rules actually said about AI.
> - Decide the access level, the reviewer and the audit trail before choosing a tool.

An accounting professional in Vietnam [said in a TikTok video](https://vt.tiktok.com/YSJdSVdX81/) that they had dismissed a general accountant. According to the account, the employee let a browser-operating AI agent sign in to the company's accounting software with their own credentials and post entries. The login could edit, delete and post. The company was reviewing the entries and logs.

This is one side of a story and we could not verify it. The video does not say whether an AI policy existed, so we do not judge the dismissal. The useful question for a leadership team is simpler: **what would stop this from happening in your company tomorrow?**

## The problem is access, not accuracy

Reading invoices and bank statements and proposing entries is slow work, and AI can help with it. The person telling the story said they were not against using AI. Four things make this setup dangerous.

**A person's permissions become the machine's permissions.** Telling an agent not to delete anything is a request. Withholding the permission is a control.

**Attribution gets blurred.** Logs are tied to accounts. When a person and an agent share one, separating their actions is hard.

**One error is enough.** A wrong period, a wrong account or a deleted voucher can reach a report before anyone notices.

**Accountability stays with people.** In Vietnam, Article 28 of Circular 99/2025/TT-BTC requires accounting software to [keep a chronological trail of corrections](https://luatvietnam.vn/tin-van-ban-moi/quy-dinh-ve-su-dung-phan-mem-ke-toan-tu-01-01-2026-186-105041-article.html), and holds managers, the chief accountant and related staff responsible for the figures. Your jurisdiction will have its own rules, but we would not expect any of them to accept "the agent did it".

OWASP calls this risk [Excessive Agency](https://genai.owasp.org/llmrisk/llm06/): an AI system with more functionality, permission or autonomy than the task needs. Its advice includes least privilege, human approval for high-impact actions, and authorization enforced by the target system rather than left to the model.

<figure class="not-prose my-10" role="group" aria-label="An accountant and an AI agent share one login, mixing permissions and audit trail">
<div class="mx-auto max-w-xl text-center"><div class="grid grid-cols-2 gap-4"><div class="rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900 "><p class="font-bold leading-snug text-heading">Accountant</p></div><div class="rounded-2xl border-2 p-4 border-violet-600/50 bg-violet-50 dark:border-violet-400/50 dark:bg-violet-950/40 "><p class="font-bold leading-snug text-heading">AI agent</p></div></div><svg aria-hidden="true" viewBox="0 0 100 32" preserveAspectRatio="none" class="h-8 w-full text-violet-600 dark:text-violet-300" fill="none" stroke="currentColor" stroke-width="2"><path vector-effect="non-scaling-stroke" d="M25 0V16H75V0M50 16V32"/></svg><div class="rounded-2xl border-2 p-4 border-violet-600/50 bg-violet-50 dark:border-violet-400/50 dark:bg-violet-950/40 "><p class="font-bold leading-snug text-heading">One accounting login</p><p class="mt-1 text-sm text-muted">Edit · delete · post</p></div><div aria-hidden="true" class="py-1 text-center text-xl leading-none text-primary dark:text-blue-300">↓</div><div class="grid gap-3 sm:grid-cols-2"><div class="rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900 "><p class="font-bold leading-snug text-heading">Ledger</p><p class="mt-1 text-sm text-muted">Treats every action as the user’s</p></div><div class="rounded-2xl border-2 p-4 border-violet-600/50 bg-violet-50 dark:border-violet-400/50 dark:bg-violet-950/40 "><p class="font-bold leading-snug text-heading">Logs</p><p class="mt-1 text-sm text-muted">Hard to tell person from agent</p></div></div></div>
<figcaption class="mt-2 text-center text-sm italic text-muted">Figure 1. A shared login gives the agent every permission the person has.</figcaption>
</figure>

## What a narrower route looks like: the MISA example

MISA, a widely used Vietnamese software vendor, publishes an [Open API for its online accounting product](https://developer.misa.vn/products-openapi/AMISKT). External systems send **voucher requests**, and an accountant turns each request into a voucher inside the application. In the [documentation](https://actdocs.misa.vn/g2/graph/ACTOpenAPIHelp/index.html) we reviewed, we saw no function that posts to the ledger.

That is a useful checkpoint, but not a complete one. The same connection can also update or delete requests, create master data, and read items such as receivables and inventory. We found no description of an approval step for master data or of a read-only connection key.

<figure class="not-prose my-10" role="group" aria-label="Open API flow: external software sends voucher requests, an accountant creates vouchers; the connection allows other operations too">
<div class="grid gap-2 text-center md:grid-cols-[1fr_auto_1fr_auto_1fr]"><div class="rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900 "><p class="font-bold leading-snug text-heading">External software or AI tool</p><p class="mt-1 text-sm text-muted">Sends via the Open API</p></div><div aria-hidden="true" class="self-center text-center text-xl leading-none text-primary dark:text-blue-300"><span class="md:hidden">↓</span><span class="hidden md:inline">→</span></div><div class="rounded-2xl border-2 p-4 border-primary/40 bg-blue-50 dark:border-blue-400/40 dark:bg-slate-800 "><p class="font-bold leading-snug text-heading">Voucher request</p><p class="mt-1 text-sm text-muted">Not yet a posted voucher</p></div><div aria-hidden="true" class="self-center text-center text-xl leading-none text-primary dark:text-blue-300"><span class="md:hidden">↓</span><span class="hidden md:inline">→</span></div><div class="rounded-2xl border-2 p-4 border-primary/40 bg-blue-50 dark:border-blue-400/40 dark:bg-slate-800 "><p class="font-bold leading-snug text-heading">Accountant creates the voucher</p><p class="mt-1 text-sm text-muted">The human checkpoint, inside AMIS</p></div></div><div class="mt-4 rounded-2xl border-2 border-dashed p-4 border-violet-600/50 bg-violet-50 dark:border-violet-400/50 dark:bg-violet-950/40"><p class="font-bold text-heading">The same connection can also</p><ul class="mt-2 grid gap-2 text-sm text-muted sm:grid-cols-3"><li>Update or delete requests</li><li>Create master data</li><li>Read receivables and inventory</li></ul></div>
<figcaption class="mt-2 text-center text-sm italic text-muted">Figure 2. Requests are a useful checkpoint, but the API is not read-only.</figcaption>
</figure>

For AI agents, the Model Context Protocol (MCP) is a standard way to expose tools. As of 30 December 2026 we had not found an MCP server published by MISA itself for this product. We did find independent projects such as [misa-mcp](https://github.com/andyluu98/misa-mcp), which states that it is unofficial and is read-only by default. We have not installed or tested it. Its README indicates that one setting enables all kinds of writes, and that where the AI client cannot prompt the user, the confirmation code goes back to the caller. Do not treat that as proof that a human approved.

The lesson applies to any vendor: review the tool list your agent actually receives, not the label on the connector.

## Four access levels

<figure class="not-prose my-10" role="group" aria-label="Four AI access levels in accounting, from preparing files to full access, which is not granted">
<ol class="space-y-3"><li class="grid gap-3 rounded-2xl border-2 p-4 md:grid-cols-[9rem_1fr_1fr] border-primary/40 bg-blue-50 dark:border-blue-400/40 dark:bg-slate-800"><p class="font-bold text-heading">1. Prepare</p><div><p class="font-semibold text-heading">Read source documents, build an import file</p><p class="mt-1 text-sm text-muted">Connection: no access to the ledger system</p></div><div><p class="text-xs font-bold uppercase tracking-wide text-muted">Control point</p><p class="mt-1 text-sm text-heading">Accountant reconciles and imports</p></div></li><li class="grid gap-3 rounded-2xl border-2 p-4 md:grid-cols-[9rem_1fr_1fr] border-primary/40 bg-blue-50 dark:border-blue-400/40 dark:bg-slate-800"><p class="font-bold text-heading">2. Read</p><div><p class="font-semibold text-heading">Look up, match, flag anomalies</p><p class="mt-1 text-sm text-muted">Connection: read-only tool or view-only user</p></div><div><p class="text-xs font-bold uppercase tracking-wide text-muted">Control point</p><p class="mt-1 text-sm text-heading">No write actions exist</p></div></li><li class="grid gap-3 rounded-2xl border-2 p-4 md:grid-cols-[9rem_1fr_1fr] border-primary/40 bg-blue-50 dark:border-blue-400/40 dark:bg-slate-800"><p class="font-bold text-heading">3. Propose</p><div><p class="font-semibold text-heading">Submit drafts or voucher requests</p><p class="mt-1 text-sm text-muted">Connection: API exposing only the functions needed</p></div><div><p class="text-xs font-bold uppercase tracking-wide text-muted">Control point</p><p class="mt-1 text-sm text-heading">Accountant creates and posts</p></div></li><li class="grid gap-3 rounded-2xl border-2 p-4 md:grid-cols-[9rem_1fr_1fr] border-violet-600/50 bg-violet-50 dark:border-violet-400/50 dark:bg-violet-950/40 border-dashed"><p class="font-bold text-heading">4. Full access</p><div><p class="font-semibold text-heading">Post, edit, delete</p><p class="mt-1 text-sm text-muted">Connection: a person’s login</p></div><div><p class="text-xs font-bold uppercase tracking-wide text-muted">Control point</p><p class="mt-1 text-sm text-heading">Do not grant</p></div></li></ol>
<p class="mt-3 text-center text-xs text-muted">An OKELAS discussion tool, not a certified methodology.</p><figcaption class="mt-2 text-center text-sm italic text-muted">Figure 3. Choose the access level before the tool.</figcaption>
</figure>

**Level 1** is the easiest start. Its weakness is rubber-stamping, so define what the reviewer must check: line count, totals, tax IDs, accounts, period and duplicate invoices.

**Level 3** is worth considering at higher volumes. Delete functions and unrelated writes should not be in the agent's tool list at all.

**If an agent must use a browser**, give it a separate user with a restricted role, never an administrator. Then sign in as that user and try the forbidden actions yourself.

## Six questions before you allow it

<figure class="not-prose my-10" role="group" aria-label="Six questions before granting AI access: identity, permission, reviewer, trail, data, incident">
<ol class="grid gap-3 sm:grid-cols-2"><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">1</span><div><p class="font-bold leading-snug text-heading">Identity</p><p class="mt-1 text-sm text-muted">Which identity does the agent use, and is it separate from any employee’s?</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">2</span><div><p class="font-bold leading-snug text-heading">Permission</p><p class="mt-1 text-sm text-muted">What can it do, and have you tested what it cannot?</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">3</span><div><p class="font-bold leading-snug text-heading">Reviewer</p><p class="mt-1 text-sm text-muted">Who approves, what do they check, and where?</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">4</span><div><p class="font-bold leading-snug text-heading">Trail</p><p class="mt-1 text-sm text-muted">Can the logs show which actions came from AI?</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">5</span><div><p class="font-bold leading-snug text-heading">Data</p><p class="mt-1 text-sm text-muted">Where does financial data go, and who may send it?</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">6</span><div><p class="font-bold leading-snug text-heading">Incident</p><p class="mt-1 text-sm text-muted">If something is wrong, who revokes access and who reviews the books?</p></div></li></ol>
<figcaption class="mt-2 text-center text-sm italic text-muted">Figure 4. Six questions to answer before you allow it.</figcaption>
</figure>

## Was there a rule? And was dismissal justified?

The second question depends heavily on the first. A company that has said nothing about AI, then removes someone for using it, is partly dealing with a gap it left open.

No AI policy does not mean anything goes. Existing rules on account sharing, confidentiality or unapproved tools may already cover the conduct.

We do not know what "dismissed" meant here: disciplinary dismissal, a mutual exit or the end of probation. For disciplinary dismissal in Vietnam, the [Labour Code](https://luatvietnam.vn/lao-dong/van-ban-hop-nhat-18-vbhn-vpqh-2026-hop-nhat-bo-luat-lao-dong-426612-d5.html) sets a high bar:

<figure class="not-prose my-10" role="group" aria-label="Four questions before discipline: ground, prior rule, fault and process, proportion">
<ol class="grid gap-3 sm:grid-cols-2"><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">1</span><div><p class="font-bold leading-snug text-heading">Ground</p><p class="mt-1 text-sm text-muted">Does the conduct fall within the dismissal cases listed in Article 125?</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">2</span><div><p class="font-bold leading-snug text-heading">Prior rule</p><p class="mt-1 text-sm text-muted">Article 127 bars discipline for conduct not covered by internal labour regulations, the contract or labour law.</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">3</span><div><p class="font-bold leading-snug text-heading">Fault and process</p><p class="mt-1 text-sm text-muted">Article 122: the employer must prove fault and follow procedure, including the right to a defence.</p></div></li><li class="flex gap-3 rounded-2xl border-2 p-4 border-gray-200 bg-white dark:border-slate-700 dark:bg-slate-900"><span class="flex h-8 w-8 shrink-0 items-center justify-center rounded-full bg-primary font-bold text-white">4</span><div><p class="font-bold leading-snug text-heading">Proportion</p><p class="mt-1 text-sm text-muted">Was there damage, how serious is the risk, was the person told, was anything concealed?</p></div></li></ol>
<p class="mt-3 text-center text-xs text-muted">A management perspective, not legal advice.</p><figcaption class="mt-2 text-center text-sm italic text-muted">Figure 5. Four questions before a disciplinary dismissal.</figcaption>
</figure>

The risk in this story is real, but a serious risk is not automatically a legal ground. While entries are still under review, the damage is unclear. Access can be cut at once, and Article 128 allows temporary suspension in complex cases that need verification. Whatever your country, ask the same things: was the rule written, was it communicated, and is the response proportionate?

A finance AI policy can be short: approved tools, permitted data, maximum access level, no shared or personal logins, named reviewers, how to report errors and what happens on a breach.

*Law 52/2026/QH16 amends parts of the Labour Code from 1 March 2027. Check the text in force and take legal advice on any actual case.*

## If it has already happened

End the sessions, change passwords and revoke related keys. Preserve logs before correcting anything. List what was added, changed or deleted and match it to source documents. Establish the facts before deciding on individual responsibility.

The question is not whether accountants should use AI. It is whether the business has decided **how far AI may go** before someone decides for it.

---

**Do you know which systems AI can reach in your company, and with what permissions?**

→ [Assess AI Readiness](/en/readiness/ai) to evaluate your organization before scaling AI deployment.

**Further reading:**

- (pillar) [Organizational AI readiness](/en/insights/ai/organizational-ai-readiness)
- (related) [Every AI Agent Needs an Authority Profile](/en/insights/ai/ai-agent-authority-profile)
- (related) [AI Agents and Cybersecurity](/en/insights/ai/ai-agent-cybersecurity-enterprise)

## Source notes

- TikTok video by an accounting professional, via a speech-to-text transcript. One-sided and unverified.
- MISA Open API documentation, accessed 30 December 2026; partly reviewed, not tested.
- andyluu98/misa-mcp README on GitHub; not installed, source code not reviewed.
- Circular 99/2025/TT-BTC, Article 28, via a LuatVietnam summary; full text not checked.
- OWASP, LLM06:2025 Excessive Agency.
- Vietnam Labour Code, consolidated text 18/VBHN-VPQH (2026), Articles 122, 125, 127, 128, and Law 52/2026/QH16, via legal-database extracts; full text not checked.
- A management perspective, not compliance or legal advice.
