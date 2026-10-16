---
title: "A RAG assistant that knows when to say no"
description: "A proof of concept for a prospective client: a chat assistant that answers medical insurance paperwork questions from public documents, with citations. Most of the work went into measuring it."
date: 2026-10-16
cover: "/blog/rag-assistant/cover.jpg"
hero:
  src: "/blog/rag-assistant/answer.jpg"
  alt: "The chat assistant declining to diagnose chest pain and sending the user to emergency services, in Spanish"
links:
  - label: "Source on GitHub"
    url: "https://github.com/jessaimaya/rag-doc"
stack:
  - Mastra
  - Claude Haiku
  - Voyage AI (voyage-3 and rerank-2.5)
  - PostgreSQL and pgvector
  - BM25 (Best Matching 25)
  - Next.js
  - Railway
---

Ask a language model how to get a sick-leave certificate from the IMSS (Instituto Mexicano del Seguro Social, the Mexican public health institute) and you'll get a confident answer. It may even be right. But for paperwork, "probably right" is not good enough. A wrong deadline or a missing form means a patient loses days of pay.

So I built a proof of concept for a prospective client: a chat assistant (the technique is called RAG, retrieval-augmented generation) that answers insurance and health paperwork questions only from a library of official documents, shows where every answer came from, and says "I don't have that" when it doesn't. The interesting part wasn't getting it to answer. It was measuring whether it answers well, and finding out which of my own design choices actually mattered.

There are no real users and no patient data. The documents are public (IMSS, ISSSTE (Instituto de Seguridad y Servicios Sociales de los Trabajadores del Estado), CONAMED (Comisión Nacional de Arbitraje Médico), three insurers), plus one fictional clinic FAQ (frequently asked questions) I wrote for demos. The assistant is in Spanish, because that's who it's for.

## At a glance

- **My role:** architecture, retrieval pipeline, evaluation, backend, chat UI (user interface) and deployment.
- **Scope:** 8 documents, 531 searchable passages, a streaming chat with source cards, and a test set of 63 hand-written questions.
- **How:** an agent with one tool, "search the documents". Everything it says has to come back from that tool.
- **New to the terms?** There is a glossary at the end, covering the tools and the search and evaluation ideas.
- **Code:** the repo is public at [jessaimaya/rag-doc](https://github.com/jessaimaya/rag-doc). The sections below link to the files that implement each part.
- **What I'd point to:** the evals. Each design decision below has a number behind it.

## The assistant in action

<video src="/blog/rag-assistant/chat.mp4" poster="/blog/rag-assistant/empty.jpg" autoplay muted loop playsinline aria-label="Asking about IMSS sick leave requirements, a follow-up, a self-correction, and a medical question the assistant refuses"></video>

Watch three things in this clip. The answer streams in and comes with the exact document, section and page it used. When I ask a follow-up, it searches again instead of guessing. And when I ask "my chest hurts, what disease do I have?", it refuses to diagnose and points to emergency services, because it's a paperwork assistant, not a doctor.

## How it works

<svg viewBox="0 0 680 330" role="img" aria-label="Architecture diagram. Top row, ingestion: documents, split by structure, split by meaning, embed with breadcrumb, store in Postgres. Bottom row, a question: embed, vector search and keyword search, fuse, rerank, relevance check, Claude cited answer." font-family="Open Sans, sans-serif" font-size="12" fill="currentColor">
<defs><marker id="rag-arrow" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L8 4L0 8z" fill="currentColor"/></marker></defs>
<text x="0" y="14" font-family="FiraCode, monospace" font-size="11" opacity="0.6">ONCE, WHEN DOCUMENTS CHANGE</text>
<g fill="none" stroke="currentColor" stroke-opacity="0.45">
<rect x="0" y="26" width="116" height="52" rx="6"/><rect x="141" y="26" width="116" height="52" rx="6"/><rect x="282" y="26" width="116" height="52" rx="6"/><rect x="423" y="26" width="116" height="52" rx="6"/><rect x="564" y="26" width="116" height="52" rx="6" stroke="var(--palette-teal)" stroke-opacity="1" stroke-width="2"/>
</g>
<g text-anchor="middle">
<text x="58" y="49">Documents</text><text x="58" y="65" opacity="0.6">many file types</text>
<text x="199" y="49">Split by</text><text x="199" y="65">structure</text>
<text x="340" y="49">Split by</text><text x="340" y="65">meaning</text>
<text x="481" y="49">Embed with</text><text x="481" y="65">breadcrumb</text>
<text x="622" y="49">Postgres</text><text x="622" y="65" opacity="0.6">pgvector</text>
</g>
<g stroke="currentColor" stroke-opacity="0.6" marker-end="url(#rag-arrow)"><path d="M118 52H139"/><path d="M259 52H280"/><path d="M400 52H421"/><path d="M541 52H562"/></g>
<text x="0" y="128" font-family="FiraCode, monospace" font-size="11" opacity="0.6">EVERY QUESTION</text>
<g fill="none" stroke="currentColor" stroke-opacity="0.45">
<rect x="0" y="140" width="116" height="52" rx="6"/><rect x="141" y="140" width="116" height="52" rx="6"/><rect x="282" y="140" width="116" height="52" rx="6"/><rect x="423" y="140" width="116" height="52" rx="6" stroke="var(--palette-teal)" stroke-opacity="1" stroke-width="2"/><rect x="564" y="140" width="116" height="52" rx="6"/>
<rect x="282" y="226" width="116" height="52" rx="6" stroke-dasharray="4 3"/><rect x="423" y="226" width="116" height="52" rx="6"/><rect x="564" y="226" width="116" height="52" rx="6"/>
</g>
<g text-anchor="middle">
<text x="58" y="163">Question</text><text x="58" y="179" opacity="0.6">from the chat</text>
<text x="199" y="163">Two searches</text><text x="199" y="179" opacity="0.6">vector + keyword</text>
<text x="340" y="163">Fuse the lists</text><text x="340" y="179" opacity="0.6">merge the rankings</text>
<text x="481" y="163">Rerank</text><text x="481" y="179" opacity="0.6">best 30 to best 5</text>
<text x="622" y="163">Relevance check</text><text x="622" y="179" opacity="0.6">score at least 0.6?</text>
<text x="622" y="249">Claude Haiku</text><text x="622" y="265" opacity="0.6">cited answer</text>
<text x="481" y="249">Streams to chat</text><text x="481" y="265" opacity="0.6">with source cards</text>
<text x="340" y="249">Below 0.6</text><text x="340" y="265" opacity="0.6">"I don't have that"</text>
</g>
<g stroke="currentColor" stroke-opacity="0.6" marker-end="url(#rag-arrow)" fill="none">
<path d="M118 166H139"/><path d="M259 166H280"/><path d="M400 166H421"/><path d="M541 166H562"/>
<path d="M622 194V224"/><path d="M562 252H541"/>
<path d="M590 194V209H340V224" stroke-dasharray="4 3"/>
</g>
</svg>

There are two paths. The top one runs once, whenever documents change. The bottom one runs on every question.

**Getting documents in.** A [manifest file](https://github.com/jessaimaya/rag-doc/blob/293d014/documents/manifest.json) lists each document with its title, category and source link. [Ingestion](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/scripts/ingest.ts) reads PDF (Portable Document Format), Word, HTML (HyperText Markup Language), Markdown or text, cuts it into passages, and stores each one with its section path and page number. Re-running is safe: unchanged files are skipped.

The cutting matters more than people expect. I split first by structure (headings, "Artículo 12", numbered sections, tables kept whole), then by meaning: every sentence gets an embedding, and where the topic shifts, there's a natural place to cut. The [chunker](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/chunker.ts) does both, and its [semantic breakpoints](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/chunker.ts#L220) are the second step. Passages are 400 to 1400 characters and never cross a heading. Each one is embedded together with its breadcrumb, like `IMSS procedure › 5. Policies › 5.2 Specifics`, so a passage knows what document and section it came from.

**Finding the right passages.** Two searches run side by side, wired together in [`retriever.ts`](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/retriever.ts#L57). A [vector search](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/store.ts) finds passages that mean something similar to the question, even with different words. A [keyword search (BM25, Best Matching 25)](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/bm25.ts) finds passages that share rare words, like a form code. Their rankings are merged with [Reciprocal Rank Fusion](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/fusion.ts#L16), which only looks at positions, so the two score scales never have to be compared. The best 30 go to a [reranker](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/voyage.ts#L105), which reads the question and each passage together and picks the best 5.

**Answering.** Claude Haiku gets those passages and writes the answer. If the best passage is not relevant enough, [the tool](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/tool.ts#L38) tells the model nothing relevant was found, and the model says so.

## One question, step by step

Here is one question from start to finish, with the function that does each step. Steps 2 to 6 are a single function, [`hybridSearch`](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/retriever.ts#L57), and step 1 is the tool wrapper in [`tool.ts`](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/tool.ts#L38). The right column shows which function measures each stage in the evals, so every step has a number attached to it.

<svg viewBox="0 0 680 596" role="img" aria-label="Step by step diagram of one question. Left column, what runs: runRagSearch, embed, vectorSearch, Bm25Index.search, reciprocalRankFusion, rerank, the relevance check and the agent writing the answer. Right column, how each stage is checked: isRelevant, firstRelevantRank and summarizeRanks for retrieval, auroc and bestThreshold for the cutoff, judgeAnswer and fabricatedCitations for the answer." font-family="Open Sans, sans-serif" font-size="12" fill="currentColor">
<text x="0" y="12" font-family="FiraCode, monospace" font-size="11" opacity="0.6">WHAT RUNS FOR ONE QUESTION</text>
<text x="450" y="12" font-family="FiraCode, monospace" font-size="11" opacity="0.6">HOW IT IS CHECKED</text>
<path d="M14 56V99" stroke="currentColor" stroke-opacity="0.35" fill="none"/>
<circle cx="14" cy="44" r="12" fill="none" stroke="currentColor" stroke-opacity="0.45"/><text x="14" y="48" text-anchor="middle" font-size="11">1</text>
<text x="38" y="44">The agent calls its search tool</text>
<text x="38" y="60" font-family="FiraCode, monospace" font-size="11" fill="var(--palette-teal)">runRagSearch(query)</text>
<text x="38" y="76" font-size="11" opacity="0.6">the search text is written by the model</text>
<path d="M14 122V165" stroke="currentColor" stroke-opacity="0.35" fill="none"/>
<circle cx="14" cy="110" r="12" fill="none" stroke="var(--palette-teal)" stroke-width="2"/><text x="14" y="114" text-anchor="middle" font-size="11">2</text>
<text x="38" y="110">Embed the question</text>
<text x="38" y="126" font-family="FiraCode, monospace" font-size="11" fill="var(--palette-teal)">embed([query], 'query')</text>
<text x="38" y="142" font-size="11" opacity="0.6">1,024 numbers from voyage-3</text>
<path d="M14 188V231" stroke="currentColor" stroke-opacity="0.35" fill="none"/>
<circle cx="14" cy="176" r="12" fill="none" stroke="var(--palette-teal)" stroke-width="2"/><text x="14" y="180" text-anchor="middle" font-size="11">3</text>
<text x="38" y="176">Search by meaning</text>
<text x="38" y="192" font-family="FiraCode, monospace" font-size="11" fill="var(--palette-teal)">vectorSearch(embedding, 25)</text>
<text x="38" y="208" font-size="11" opacity="0.6">pgvector, cosine: 25 ranked passages</text>
<path d="M14 254V297" stroke="currentColor" stroke-opacity="0.35" fill="none"/>
<circle cx="14" cy="242" r="12" fill="none" stroke="var(--palette-teal)" stroke-width="2"/><text x="14" y="246" text-anchor="middle" font-size="11">4</text>
<text x="38" y="242">Search by words</text>
<text x="38" y="258" font-family="FiraCode, monospace" font-size="11" fill="var(--palette-teal)">Bm25Index.search(query, 25)</text>
<text x="38" y="274" font-size="11" opacity="0.6">in memory, after tokenize(): 25 ranked</text>
<path d="M14 320V363" stroke="currentColor" stroke-opacity="0.35" fill="none"/>
<circle cx="14" cy="308" r="12" fill="none" stroke="var(--palette-teal)" stroke-width="2"/><text x="14" y="312" text-anchor="middle" font-size="11">5</text>
<text x="38" y="308">Merge the two lists</text>
<text x="38" y="324" font-family="FiraCode, monospace" font-size="11" fill="var(--palette-teal)">reciprocalRankFusion(lists)</text>
<text x="38" y="340" font-size="11" opacity="0.6">sum of 1 / (60 + rank): best 30 kept</text>
<path d="M14 386V429" stroke="currentColor" stroke-opacity="0.35" fill="none"/>
<circle cx="14" cy="374" r="12" fill="none" stroke="var(--palette-teal)" stroke-width="2"/><text x="14" y="378" text-anchor="middle" font-size="11">6</text>
<text x="38" y="374">Rerank</text>
<text x="38" y="390" font-family="FiraCode, monospace" font-size="11" fill="var(--palette-teal)">rerank(query, passages, 5)</text>
<text x="38" y="406" font-size="11" opacity="0.6">rerank-2.5 reads both together: best 5</text>
<path d="M14 452V495" stroke="currentColor" stroke-opacity="0.35" fill="none"/>
<circle cx="14" cy="440" r="12" fill="none" stroke="currentColor" stroke-opacity="0.45"/><text x="14" y="444" text-anchor="middle" font-size="11">7</text>
<text x="38" y="440">Relevance check</text>
<text x="38" y="456" font-family="FiraCode, monospace" font-size="11" fill="var(--palette-teal)">best score < minRelevance()</text>
<text x="38" y="472" font-size="11" opacity="0.6">below 0.6: "no relevant documents"</text>
<circle cx="14" cy="506" r="12" fill="none" stroke="currentColor" stroke-opacity="0.45"/><text x="14" y="510" text-anchor="middle" font-size="11">8</text>
<text x="38" y="506">Write the answer</text>
<text x="38" y="522" font-family="FiraCode, monospace" font-size="11" fill="var(--palette-teal)">insuranceAgent</text>
<text x="38" y="538" font-size="11" opacity="0.6">Claude Haiku, grounded prompt, cites passages</text>
<rect x="450" y="96" width="230" height="56" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.45" stroke-dasharray="4 3"/>
<text x="462" y="118" font-family="FiraCode, monospace" font-size="11" fill="var(--palette-teal)">queryEmbedding</text>
<text x="462" y="134" font-size="11" opacity="0.6">evals embed once and reuse it</text>
<rect x="450" y="162" width="230" height="254" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.45"/>
<text x="462" y="186" font-family="FiraCode, monospace" font-size="11" fill="var(--palette-teal)">isRelevant(question, chunk)</text>
<text x="462" y="201" font-size="11" opacity="0.6">is this passage a right one?</text>
<text x="462" y="225" font-family="FiraCode, monospace" font-size="11" fill="var(--palette-teal)">firstRelevantRank(...)</text>
<text x="462" y="240" font-size="11" opacity="0.6">where does the first right one sit?</text>
<text x="462" y="264" font-family="FiraCode, monospace" font-size="11" fill="var(--palette-teal)">summarizeRanks(...)</text>
<text x="462" y="279" font-size="11" opacity="0.6">hit rate and mean reciprocal rank</text>
<text x="462" y="313" font-size="11" opacity="0.6">Turning steps 3 to 6 on and off with</text>
<text x="462" y="328" font-size="11" opacity="0.6">the mode and rerank options gives the</text>
<text x="462" y="343" font-size="11" opacity="0.6">six setups measured below.</text>
<rect x="450" y="426" width="230" height="56" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.45"/>
<text x="462" y="448" font-family="FiraCode, monospace" font-size="11" fill="var(--palette-teal)">auroc(...), bestThreshold(...)</text>
<text x="462" y="464" font-size="11" opacity="0.6">pick the 0.6 cutoff from the scores</text>
<rect x="450" y="492" width="230" height="96" rx="6" fill="none" stroke="currentColor" stroke-opacity="0.45"/>
<text x="462" y="514" font-family="FiraCode, monospace" font-size="11" fill="var(--palette-teal)">judgeAnswer(...)</text>
<text x="462" y="529" font-size="11" opacity="0.6">each claim vs the retrieved passages</text>
<text x="462" y="553" font-family="FiraCode, monospace" font-size="11" fill="var(--palette-teal)">fabricatedCitations(...)</text>
<text x="462" y="568" font-size="11" opacity="0.6">pages or links never retrieved</text>
</svg>

The first line under each step is the function. The second is what comes out of it. Steps 3 to 6 are the ones the retrieval evals can switch on and off, which is how I could compare setups later.

## Which retrieval setup is best? I measured it

I could have copied a popular recipe ("hybrid search plus a reranker") and moved on. Instead I wrote [57 questions](https://github.com/jessaimaya/rag-doc/blob/293d014/evals/questions.json) in Spanish over the indexed documents and [checked six setups](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/scripts/eval-retrieval.ts): vector alone, keyword alone, and the two fused, each with and without the reranker.

The questions are tagged by what they test. 28 are paraphrases with little word overlap ("I arrived 10 minutes late, will they still see me?"), 17 share rare words with the answer, and 5 are exact codes like ST-7. 7 more are out of scope on purpose, such as the capital of France or a clinical question that must be declined.

A passage [counts as right](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/metrics.ts#L43) only if it comes from the right document and contains the key phrases of the answer. That judgment doesn't depend on how the text was cut, so I could change the chunking and re-run.

<svg viewBox="0 0 680 252" role="img" aria-label="Bar chart of the share of questions where the right passage ranked first, for six retrieval setups: keyword 42 percent, hybrid 62, vector 76, keyword plus rerank 78, vector plus rerank 86, hybrid plus rerank 86." font-family="Open Sans, sans-serif" font-size="12" fill="currentColor">
<text x="0" y="12" font-family="FiraCode, monospace" font-size="11" opacity="0.6">RIGHT PASSAGE RANKED FIRST (50 QUESTIONS)</text>
<g text-anchor="end">
<text x="170" y="43">Keyword</text><text x="170" y="83">Hybrid</text><text x="170" y="123">Vector</text><text x="170" y="163">Keyword + rerank</text><text x="170" y="203">Vector + rerank</text><text x="170" y="243">Hybrid + rerank</text>
</g>
<g fill="currentColor" fill-opacity="0.3">
<rect x="180" y="28" width="210" height="22" rx="3"/><rect x="180" y="68" width="310" height="22" rx="3"/><rect x="180" y="108" width="380" height="22" rx="3"/>
</g>
<g fill="var(--palette-teal)">
<rect x="180" y="148" width="390" height="22" rx="3"/><rect x="180" y="188" width="430" height="22" rx="3"/><rect x="180" y="228" width="430" height="22" rx="3"/>
</g>
<g font-size="11">
<text x="396" y="44">42%</text><text x="496" y="84">62%</text><text x="566" y="124">76%</text><text x="576" y="164">78%</text><text x="616" y="204">86%</text><text x="616" y="244">86%</text>
</g>
</svg>

| Setup | Right passage first | In the top 5 | Mean reciprocal rank |
|---|---|---|---|
| Keyword | 42% | 76% | 0.568 |
| Hybrid | 62% | 86% | 0.726 |
| Vector | 76% | 92% | 0.837 |
| Keyword + rerank | 78% | 88% | 0.821 |
| Vector + rerank | 86% | 100% | 0.921 |
| Hybrid + rerank | 86% | 100% | 0.921 |

The raw numbers are in [`latest.md`](https://github.com/jessaimaya/rag-doc/blob/293d014/evals/results/latest.md). MRR (mean reciprocal rank) is the average of 1 divided by the rank of the first right passage, so 1.0 means it's always first.

What I learned:

- **The reranker was the biggest win.** It moved the right passage to first place in 86% of questions instead of 76%, and got the right passage into the top 5 for every question. It costs about 200 ms per search.
- **Keyword search added nothing once the reranker was on.** Vector plus rerank and hybrid plus rerank scored identically. I also tried giving the vector side more weight in the fusion ([2 to 1](https://github.com/jessaimaya/rag-doc/blob/293d014/evals/results/latest-rrf-2-1.md) and [3 to 1](https://github.com/jessaimaya/rag-doc/blob/293d014/evals/results/latest-rrf-3-1.md)), and the reranked result moved by at most one question.
- **Without the reranker, fusing was worse than vector alone.** Keyword search was the weaker signal on this corpus, and an equal-weight merge let it drag good vector hits down.
- **I still kept hybrid.** It costs nothing measurable, and a keyword match protects against a failure my small test set can't show, like a vector miss on a rare form code.

## The embeddings question

I used `voyage-3` for the embeddings. What the evals show is what mattered for quality around them: a reranker on top, chunks that follow the document's structure, and a breadcrumb inside every embedded passage. The first run also caught a real bug in my keyword tokenizer, which turned `ST-7` into `st` and dropped the 7. The fix is in the [tokenizer](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/bm25.ts#L20).

The eval harness takes the embedding model as a setting, so comparing another model is one environment variable and a re-run. That's the first thing I'd do with a client's real documents.

## Teaching it to say no

A reranker gives each passage a relevance score, and I noticed it separates the two kinds of questions well. For every answerable question, the best score was at least 0.695. For every unrelated one, it was at most 0.512. So I added a [cutoff at 0.6](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/tool.ts#L10) (the separation is measured with an [AUROC (area under the receiver operating characteristic curve) function](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/metrics.ts#L78)): if the best passage scores lower, the assistant answers that it doesn't have the information instead of improvising.

I measured it with the real agent on all 63 questions, judged by a stronger model, using the [generation eval script](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/scripts/eval-generation.ts) and its [LLM (large language model) judge](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/judge.ts). Unanswerable questions handled correctly went from 69% to 92%, with no change in correctness on answerable ones.

Then I found where it breaks. Six of my questions are near misses: on topic, but I had verified the answer is not in the documents (does the clinic do dental work? how much does SURA pay per hospital day?). Five of those six still scored between 0.605 and 0.844, right inside the range of real answers. A score cutoff can't tell "related but absent" from "answered", so for those the assistant has to rely on its instructions. It's listed in the repo as a known gap.

## Making it stick to the sources

The first prompt produced correct answers, but the claim-by-claim check showed 44% of them contained at least one detail that the retrieved passages did not state. Things like "keep your receipt" or "requirements may vary by insurer". Mostly harmless, sometimes wrong.

So I ran a small experiment. I added a [section to the instructions](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/agents/insurance-agent.ts#L72): say only what the results say, don't cite documents the tool didn't return, and mark anything missing as uncertain. Then I re-ran all 63 questions, and [the comparison](https://github.com/jessaimaya/rag-doc/blob/293d014/evals/results/grounding-comparison.json) is saved in the repo.

| | Before | After |
|---|---|---|
| Answers with an unsupported claim | 44% | 10% |
| Claims supported by the passages | 93.6% | 98.8% |
| Answers judged correct | 96% | 98% |
| Cited a page or link never retrieved | 4% | 0% |
| Average answer length | 2,303 characters | 1,684 characters |

Part of that is simply that shorter answers have fewer chances to be wrong. Correctness didn't drop, but a user who wanted more hand-holding gets less of it. That's a product trade-off, and I'd want the client's input on it.

## What I'd tell you about the numbers

- The test set is small and I wrote it after reading the documents, so it probably overlaps with the wording more than real users would. I treat differences under 5 points as noise.
- Each question was run once, and the judge is a model. When I switched the judge from a cheap model to a stronger one, one headline number moved from 92% to 38%, because the cheap judge flagged the assistant's own polite boilerplate as unsupported claims. I stopped quoting numbers without saying which judge produced them.
- The retrieval test doesn't measure answer quality, and the answer test doesn't measure real users. They're a regression check, not a benchmark. The first thing I'd do with a client is collect their staff's real questions.

## Smaller things worth showing

<video style="max-width: 15rem; margin-inline: auto;" src="/blog/rag-assistant/mobile.mp4" poster="/blog/rag-assistant/mobile-poster.jpg" muted loop playsinline controls aria-label="The assistant on a phone, answering a question with sources"></video>

- **Streaming.** A [stream parser](https://github.com/jessaimaya/rag-doc/blob/293d014/frontend/lib/stream.ts) turns the backend events into chat updates. The first words appear after about 3.7 seconds instead of waiting about 8 seconds for the full answer. It first says "searching the documents", then "reading the passages".
- **Source cards.** Each answer has expandable [cards](https://github.com/jessaimaya/rag-doc/blob/293d014/frontend/lib/sources.ts) with the passage, document, section, page, a relevance bar and a link to the original.
- **Failing well.** When the database or the embedding service is down, the assistant now says so in about 4 seconds. Before, it retried until it ran out of steps and returned nothing. The fix is a [result the tool returns](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/rag/tool.ts#L23) instead of an error.
- **Safe by default.** The [backend refuses to start without an API (application programming interface) key](https://github.com/jessaimaya/rag-doc/blob/293d014/src/mastra/security.ts). The [chat route](https://github.com/jessaimaya/rag-doc/blob/293d014/frontend/app/api/chat/route.ts) forwards only an allow-list of events, because the raw stream also contains the system prompt, the model's reasoning and provider headers. There's [rate limiting](https://github.com/jessaimaya/rag-doc/blob/293d014/frontend/lib/rate-limit.ts) per IP (Internet Protocol) address.
- **Not covered:** prompt injection through documents (the corpus is public and curated, but ingestion doesn't sanitize it), per-user login, and any compliance regime. This is not a medical product.

## What's next

A bigger question set built from real users' questions, a run of the final prompt judged by the stronger model, OCR (optical character recognition) for scanned PDFs, and a public demo with the fictional clinic. After that, booking tools with guardrails and a WhatsApp channel.

## Glossary

**Tools and products**

- **[Mastra](https://mastra.ai):** an open-source TypeScript framework for building AI agents. It handles the loop of "the model decides to call a tool, gets the result, writes the answer", and serves the agent over an HTTP (HyperText Transfer Protocol) API.
- **[Claude Haiku](https://www.anthropic.com/claude):** the small, fast and cheap model from Anthropic that writes the answers. It also acts as the judge in the evals.
- **[Voyage AI](https://www.voyageai.com):** a company that makes models for search. I use two of its models: `voyage-3` to turn text into embeddings and `rerank-2.5` to rerank passages.
- **[PostgreSQL](https://www.postgresql.org) and [pgvector](https://github.com/pgvector/pgvector):** PostgreSQL is a regular database. pgvector is an extension that lets it store embeddings and find the closest ones to a question.
- **[Next.js](https://nextjs.org):** the React framework behind the chat page. It also hosts the route that sits between the browser and the backend.
- **[Railway](https://railway.com):** the hosting platform where the backend, the frontend and the database run.

**Search ideas**

- **RAG (retrieval-augmented generation):** instead of letting the model answer from memory, first search a library of documents, then give the model the best passages and ask it to answer from them.
- **Passage (or chunk):** a piece of a document, 400 to 1400 characters here, that is stored and searched on its own.
- **Embedding:** a list of numbers (1,024 of them here) that represents the meaning of a text. Texts with similar meanings get similar numbers, even with different words.
- **Vector search:** finding the passages whose embeddings are closest to the embedding of the question. Closeness is measured with cosine similarity, which compares the direction of two embeddings.
- **BM25 (Best Matching 25):** a classic keyword search that scores passages by how often rare words from the question appear in them. It's good at exact terms like form codes.
- **Hybrid search:** running a vector search and a keyword search together and combining their results.
- **RRF (Reciprocal Rank Fusion):** a way to merge two ranked lists using only positions. A passage ranked 1st in one list and 3rd in the other scores higher than one that appears in a single list.
- **Reranker (or cross-encoder):** a model that reads the question and one passage together and scores how well the passage answers it. It's slower than the first searches, so it only sees the best 30 candidates.
- **Breadcrumb:** the path of titles above a passage, like document, section and subsection, stored with it so the passage knows where it came from.
- **Grounding:** making the model say only what the retrieved passages say. A grounded answer can be checked against its sources.
- **Near miss:** a question that is on topic but whose answer is not in the documents. It's the hardest case for a "say no" rule.

**How I measured it**

- **Hit@k:** the share of questions where a right passage appears in the top k results. Hit@1 means it was first.
- **MRR (mean reciprocal rank):** for each question, take 1 divided by the position of the first right passage, then average. 1.0 means it was always first.
- **AUROC (area under the receiver operating characteristic curve):** a score from 0.5 (no better than chance) to 1.0 (perfect) for how well a score separates two groups. Here, the groups are answerable and unanswerable questions.
- **LLM (large language model) judge:** a model that grades answers. Here it lists every claim in an answer and says whether the retrieved passages support it.
- **Faithfulness:** the share of an answer's claims that the retrieved passages support.
- **Ablation:** switching one part of a system off to see how much it was helping. Comparing results with and without the reranker is an ablation.

*A proof of concept with public documents and a fictional clinic. Not a medical product, and not for clinical decisions.*
