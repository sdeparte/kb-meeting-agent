# Benchmarks

How well the agent answers questions about a project, measured on a real one, to choose the models and to check that a change to the answering pipeline helps. Each entry gives its date, what was compared and what was kept. The questions and answers are not published: they quote a private knowledge base.

## Method

- **Project**: a mobile game, its knowledge base (about 70 Markdown pages in French: mechanics, roadmap with status tags, decision records, reference values, mockups) and two code repositories (a Flutter app and a Symfony server).
- **Questions**: 29 questions with a checked answer, each asked in 3 phrasings (87 in all), as a participant would say them ("Otis, …"). A small model's answer can change with one word of the question, or of the prompt: a change counts only when it holds across phrasings.

  | Category | Questions | What it tests |
  |---|---|---|
  | Lists | 5 | every row of a table (mini-games, player states, item types), a count |
  | Reference values | 8 | one value in the page that holds them (`authoritative`) |
  | Decisions and statuses | 5 | a decision record, a planned or rejected item |
  | Vocabulary and organisation | 3 | in-game names, where documents live |
  | Mockups | 3 | what a screen shows, from the alt texts |
  | Code | 4 | which class or file does something |
  | Out of the KB | 1 | the agent must say it does not know |

- **Scoring**: an answer scores 1 when it holds the expected value (accents, case and the various minus signs are ignored); a list scores the share of expected items it names; the out-of-KB question scores 1 only for the "not covered" reply.
- **Pipeline**: the real `answer_question`, with the KB conventions loaded as `sync()` loads them (glossary, `authoritative` boost, `exclude`, `unexpanded_sections`). No meeting context.
- **Machine**: Mac mini, 16 GB, Ollama 0.40.6, `temperature: 0` (answers are reproducible from one run to the next), embeddings `bge-m3`.
- **Time**: from the question to the reply, both model calls included.

The expected answers follow the knowledge base: they are checked again before each campaign, so scores from two campaigns are comparable only when the knowledge base did not change in between.

## 2026-12 — A larger model on another machine, and two more projects

A 35B mixture-of-experts model (3B active parameters, Q4_K_M), served by llama.cpp on a desktop PC on the local network (`provider: openai-compatible`, 32k context per request), against qwen3.5:9b on the Mac mini; both roles on the same model, `reasoning_effort: "none"`, `temperature: 0`, embeddings `bge-m3` on the Mac. Two more projects, with questions written and checked the same way:

| Project | Repositories | Questions |
|---|---|---|
| A (the game above) | KB, Flutter app, Symfony server | 29 × 3 = 87 |
| B, a collection manager | KB, a legacy Android app (Java, tagged `Legacy`), its Flutter rewrite, a Symfony server | 16 × 3 = 48 |
| C, a workout tracker | KB, a legacy Android app (Java, tagged `Legacy`), its Flutter rewrite | 13 × 3 = 39 |

| Project | `strong` and `fast` | Score | % | Mean time | Median | 90th percentile | Answer in the excerpts |
|---|---|---|---|---|---|---|---|
| A | qwen3.5:9b (Mac mini) | 75.61/87 | 87 % | 58.1 s\* | 55.9 s | 77.9 s | 81.0/84 |
| A | 35B MoE (PC) | **79.01/87** | **91 %** | **35.3 s** | 32.2 s | 50.5 s | 77.8/84 |
| A | 35B MoE, wider search | **81.88/87** | **94 %** | 49.5 s | 47.4 s | 67.3 s | 81.0/84 |
| A | 35B MoE, wider search, `strong` thinking | **85.76/87** | **99 %** | 60.4 s | 57.6 s | 83.0 s | 81.0/84 |
| B | qwen3.5:9b (Mac mini) | 41.67/48 | 87 % | 44.6 s | 43.2 s | 56.0 s | 44.0/45 |
| B | 35B MoE (PC) | **45.00/48** | **94 %** | **29.6 s** | 29.4 s | 37.0 s | 45.0/45 |
| B | 35B MoE, wider search, `strong` thinking | **46.00/48** | **96 %** | 62.7 s | 62.2 s | 76.2 s | 45.0/45 |
| C | qwen3.5:9b (Mac mini) | 33.80/39 | 87 % | 35.4 s | 35.9 s | 47.4 s | 34.0/36 |
| C | 35B MoE (PC) | **38.00/39** | **97 %** | **28.1 s** | 26.5 s | 36.6 s | 36.0/36 |
| C | 35B MoE, wider search, `strong` thinking | **39.00/39** | **100 %** | 57.4 s | 55.2 s | 77.0 s | 36.0/36 |

\* The Mac mini was also indexing projects B and C during this pass; qwen3.5:9b took 41.2 s on the same questions in the previous campaign.

| Project A, category | qwen3.5:9b | 35B MoE | 35B MoE, wider search | Wider, thinking |
|---|---|---|---|---|
| Lists | 13.6/15 | 14.0/15 | 14.9/15 | 14.8/15 |
| Reference values | 20.0/24 | 21.0/24 | 22.0/24 | 24.0/24 |
| Decisions and statuses | 14.0/15 | 14.0/15 | 13.0/15 | 15.0/15 |
| Vocabulary and organisation | 8.0/9 | 9.0/9 | 9.0/9 | 9.0/9 |
| Mockups | 8.0/9 | 9.0/9 | 9.0/9 | 9.0/9 |
| Code | 9.0/12 | 9.0/12 | 11.0/12 | 11.0/12 |
| Out of the KB | 3.0/3 | 3.0/3 | 3.0/3 | 3.0/3 |

| Projects B and C, category | B, qwen3.5:9b | B, 35B MoE | B, wider, thinking | C, qwen3.5:9b | C, 35B MoE | C, wider, thinking |
|---|---|---|---|---|---|---|
| Reference values | 14.0/18 | 15.0/18 | 17.0/18 | 11.0/12 | 12.0/12 | 12.0/12 |
| Lists | 2.7/3 | 3.0/3 | 3.0/3 | 5.8/6 | 6.0/6 | 6.0/6 |
| Decisions and statuses | 13.0/15 | 15.0/15 | 14.0/15 | 10.0/12 | 12.0/12 | 12.0/12 |
| Code | 9.0/9 | 9.0/9 | 9.0/9 | 4.0/6 | 6.0/6 | 6.0/6 |
| Out of the KB | 3.0/3 | 3.0/3 | 3.0/3 | 3.0/3 | 2.0/3 | 3.0/3 |

```mermaid
xychart-beta
  title "Score, % of the questions"
  x-axis ["A, qwen3.5:9b", "A, 35B MoE", "A, 35B wider", "A, 35B thinking", "B, qwen3.5:9b", "B, 35B MoE", "B, 35B thinking", "C, qwen3.5:9b", "C, 35B MoE", "C, 35B thinking"]
  y-axis "%" 0 --> 100
  bar [87, 91, 94, 99, 87, 94, 96, 87, 97, 100]
```

- **The larger model answers better on all three projects, and faster** (about 15 % faster than qwen3.5:9b on an idle Mac mini). It finds the answer in the excerpts less often on project A (77.8 against 81.0): its search queries are narrower, and it makes up for it by using the excerpts better.
- **A wider search** (10 results per query instead of 5, 20 excerpts instead of 10, about 60,000 characters instead of 30,000) brings the answer into the excerpts as often as qwen3.5:9b does, and gains 3 points; it costs about 15 s per answer. It needs the larger context: on the Mac mini's 16k context the prompt would overflow.
- **Context size was not the limit before**: with the usual search, one question in 87 reached the 30,000-character cap, and none of the questions whose answer was missing from the excerpts did. A larger context helps only by searching wider.
- **Both models miss values that the KB names but does not give.** On project B, a feature page names a constant (`scanConfirmReads`) without its value; the value sits in a 6,200-character section of constants on four unrelated topics, which search never brought up. Rule 4 of [kb-guidelines.md](kb-guidelines.md) now asks for the page of values to be split into one section per topic, named with the words of the feature.
- **Thinking on the `strong` model** (`reasoning_effort: "high"`, `temperature: 0.6`, `top_p: 0.95`, `max_tokens: 16384`; `fast` still without thinking), with the wider search, gains 4 more points on project A (every reference value and every decision right), 1 on project B and 1 on project C, where it now declines the question outside the KB. It costs about 10 s per answer over the wider search alone on A, and doubles the time on B and C (about 60 s per answer instead of 30). Kept for the `strong` model: an answer in a meeting is worth waiting a minute for, and search queries and detection stay on the `fast` model. On B the wider search was not measured alone, so its share of the point is not known. Of project B's two misses left, one is the value the KB names without giving it, as above; the other is a decision.
- **After the values pages were split by topic** (rule 4 applied to the three KBs), the same production setup — `strong` thinking, the wider search now set by `context_tokens: 32768` — scores 84.88/87 on A (98 %, 66.5 s), 47.00/48 on B (98 %, 60.2 s) and 38.00/39 on C (97 %, 57.7 s). On B the value that search never brought up is now found, and every reference value is right (18/18). On A and C one answer changed each way or the other, within what a `temperature` of 0.6 moves from one pass to the next: on C the question outside the KB was declined in one pass and answered in the other.
- **How to turn thinking on**: the server's chat template turns thinking off by default; `reasoning_effort` alone is then refused (HTTP 500, conflicting settings). It works with `chat_template_kwargs: { enable_thinking: true }` beside it, through `request_options`.

## 2026-11 — Models

Knowledge base of 2026-11-23. The roles are measured separately: `strong` (writes the answer) with `fast` fixed to `qwen3:8b`, then `fast` (rewrites the question into search queries) with the best `strong`.

### `strong`

| `strong` | Score /87 | % | Mean time | Median | 90th percentile | Errors |
|---|---|---|---|---|---|---|
| qwen3:8b | 59.87 | 69 % | 32.3 s | 32.8 s | 47.6 s | 0 |
| qwen3:8b + thinking | 67.22 | 77 % | 67.8 s | 57.6 s | 85.8 s | 0 |
| qwen3.5:9b-q4_K_M | 68.85 | 79 % | 51.6 s | 52.3 s | 66.3 s | 0 |
| gemma4:12b-it-qat | 70.51 | 81 % | 63.2 s | 63.3 s | 81.4 s | 0 |
| qwen3:14b | 65.63 | 75 % | 79.6 s | 81.6 s | 105.6 s | 0 |

| Category | qwen3:8b | qwen3:8b + thinking | qwen3.5:9b-q4_K_M | gemma4:12b-it-qat | qwen3:14b |
|---|---|---|---|---|---|
| Lists | 6.9/15 | 8.2/15 | 8.9/15 | 10.5/15 | 7.6/15 |
| Reference values | 14.0/24 | 16.0/24 | 16.0/24 | 16.0/24 | 17.0/24 |
| Decisions and statuses | 13.0/15 | 14.0/15 | 14.0/15 | 14.0/15 | 13.0/15 |
| Vocabulary and organisation | 9.0/9 | 9.0/9 | 9.0/9 | 9.0/9 | 9.0/9 |
| Mockups | 9.0/9 | 9.0/9 | 9.0/9 | 9.0/9 | 9.0/9 |
| Code | 5.0/12 | 8.0/12 | 9.0/12 | 9.0/12 | 7.0/12 |
| Out of the KB | 3.0/3 | 3.0/3 | 3.0/3 | 3.0/3 | 3.0/3 |

```mermaid
xychart-beta
  title "Score out of 87"
  x-axis ["qwen3:8b", "qwen3:8b + thinking", "qwen3.5:9b-q4_K_M", "gemma4:12b-it-qat", "qwen3:14b"]
  y-axis "Score" 0 --> 87
  bar [59.9, 67.2, 68.9, 70.5, 65.6]
```

```mermaid
xychart-beta
  title "Mean time per answer (s)"
  x-axis ["qwen3:8b", "qwen3:8b + thinking", "qwen3.5:9b-q4_K_M", "gemma4:12b-it-qat", "qwen3:14b"]
  y-axis "Seconds" 0 --> 110
  bar [32.3, 67.8, 51.6, 63.2, 79.6]
```

`fast` is `qwen3:8b` without thinking in every row; `+ thinking` is `reasoning_effort: "medium"` on `strong`.

The baseline is lower than October's (69 % against 90 %): the knowledge base grew harder, not the agent worse. Lists now have 17 rows (the roadmap section is past `SECTION_MAX_CHARS`, so only its first chunk is read), and two default values became per-level tables, which `qwen3:8b` answers with an invented single value.

Thinking on `strong` is the largest gain so far, at twice the time: a minute per answer in a meeting.

`qwen3.5:9b` and `qwen3.5:4b` default to an `nvfp4` build, which Ollama 0.40.6 serves without structured output (`501 structured output is unavailable`): the agent cannot use it. Their `q4_K_M` builds are measured instead.

`gemma4:12b-it-qat` scores best so far, without thinking, and most of its lead is on lists and code. Its time here is not its own: `fast` (`qwen3:8b`) and `strong` (`gemma4`) do not fit in memory together, so Ollama reloads one model per call. Its real time is measured with `gemma4` in both roles.

`qwen3:14b`, measured as a ceiling (it does not fit in a 16 GB meeting), scores below `gemma4:12b`: size alone is not the lever.

`qwen3.5:9b-q4_K_M` without thinking comes second, ahead of `qwen3:8b` with thinking.

`qwen3.5:9b-q4_K_M` with thinking was stopped after 4 questions: 4 to 16 minutes per answer (and 294 s on a one-line smoke test), with no better answers. It thinks without end; not usable in a meeting.

### Deployable configurations

| `fast` / `strong` | Score /87 | % | Mean time | Median | 90th percentile | Errors |
|---|---|---|---|---|---|---|
| qwen3:8b / qwen3:8b | 59.87 | 69 % | 32.3 s | 32.8 s | 47.6 s | 0 |
| qwen3:8b / qwen3:8b + thinking | 67.22 | 77 % | 67.8 s | 57.6 s | 85.8 s | 0 |
| gemma4:12b / gemma4:12b | 65.62 | 75 % | 61.1 s | 62.6 s | 77.0 s | 0 |
| qwen3.5:9b / qwen3.5:9b | 69.64 | 80 % | 41.8 s | 41.2 s | 53.3 s | 0 |
| qwen3.5:4b / gemma4:12b | 72.31 | 83 % | 64.2 s | 64.5 s | 79.2 s | 0 |

| Category | qwen3:8b / qwen3:8b | qwen3:8b / qwen3:8b + thinking | gemma4:12b / gemma4:12b | qwen3.5:9b / qwen3.5:9b | qwen3.5:4b / gemma4:12b |
|---|---|---|---|---|---|
| Lists | 6.9/15 | 8.2/15 | 8.6/15 | 7.6/15 | 10.3/15 |
| Reference values | 14.0/24 | 16.0/24 | 17.0/24 | 21.0/24 | 20.0/24 |
| Decisions and statuses | 13.0/15 | 14.0/15 | 12.0/15 | 14.0/15 | 12.0/15 |
| Vocabulary and organisation | 9.0/9 | 9.0/9 | 9.0/9 | 8.0/9 | 9.0/9 |
| Mockups | 9.0/9 | 9.0/9 | 9.0/9 | 7.0/9 | 9.0/9 |
| Code | 5.0/12 | 8.0/12 | 7.0/12 | 9.0/12 | 9.0/12 |
| Out of the KB | 3.0/3 | 3.0/3 | 3.0/3 | 3.0/3 | 3.0/3 |

```mermaid
xychart-beta
  title "Score out of 87"
  x-axis ["qwen3:8b / qwen3:8b", "qwen3:8b / qwen3:8b + thinking", "gemma4:12b / gemma4:12b", "qwen3.5:9b / qwen3.5:9b", "qwen3.5:4b / gemma4:12b"]
  y-axis "Score" 0 --> 87
  bar [59.9, 67.2, 65.6, 69.6, 72.3]
```

```mermaid
xychart-beta
  title "Mean time per answer (s)"
  x-axis ["qwen3:8b / qwen3:8b", "qwen3:8b / qwen3:8b + thinking", "gemma4:12b / gemma4:12b", "qwen3.5:9b / qwen3.5:9b", "qwen3.5:4b / gemma4:12b"]
  y-axis "Seconds" 0 --> 90
  bar [32.3, 67.8, 61.1, 41.8, 64.2]
```

What a 16 GB meeting can run: one model in both roles, or two that stay loaded together. Times here are real (no model reloaded between calls); the two `qwen3:8b` rows are the step-1 passes, which already ran one model.

`gemma4:12b` alone answers in about a minute, twice `qwen3:8b`'s time, and loses 5 points against `gemma4` with `qwen3:8b` rewriting the queries: it is the better writer, not the better query rewriter.

`qwen3.5:9b-q4_K_M` alone is the best configuration that fits: 80 %, 42 s per answer, one model resident. Unlike `gemma4`, it does not lose points when it also rewrites the queries.

`qwen3.5:4b` rewriting the queries for `gemma4:12b` scores highest (83 %), but the two models are not kept loaded together on 16 GB: Ollama reloads one per call, hence a minute per answer, and a meeting adds the transcription model and Chromium on top.

**Choice: `qwen3.5:9b-q4_K_M` in both roles, without thinking.** +10 points over `qwen3:8b` (69 % → 80 %) for 10 s more per answer, one model resident, and the strongest on reference values (21/24) and code (9/12). Its weak spots are lists (7.6/15, the long roadmap table) and mockups (7/9). Not measured here: the `fast` role's work during the meeting (claims, decisions, topics), to watch in the first live meetings.

### Memory

On 16 GB, a meeting holds the language model, `bge-m3`, the transcription model and, for Meet and Slack, Chromium. `fast` and `strong` are best served by the same model: two different ones are unloaded and reloaded in turn.

Measured with `ollama ps` once a minute during the runs (model and its 16k-token context, on the GPU):

| Model | Resident |
|---|---|
| `bge-m3` | 0.7 GB |
| `qwen3.5:4b-q4_K_M` | 3.4 GB |
| `qwen3.5:9b-q4_K_M` | 5.1 GB |
| `qwen3:8b` | 5.8 GB |
| `gemma4:12b-it-qat` | 7.4 GB |
| `qwen3:14b` | 9.8 GB |

`qwen3.5:9b` takes less memory than `qwen3:8b`, the model it replaces.

## 2026-11 — Transcription

Whisper (`mlx-community/whisper-large-v3-turbo`, the live engine) against Parakeet (`mlx-community/parakeet-tdt-0.6b-v3` through `parakeet-mlx`), on a Mac mini M4 with 16 GB. The audio is 243 utterances of two French Discord meetings, 3.9 minutes in all: the only audio left, since the agent deletes a meeting's audio once it is transcribed. Each was transcribed by hand into a reference: 84 hold speech (466 words), 159 hold only noise (breath, clicks, a cough). Both engines run through the agent's live chain: the audible check, the engine (Whisper with the hint "Otis, la KB"), the hallucination filter.

| Engine | Word error rate | On utterances of 2 s and more | Speech lost | Text on noise | Mean time per utterance | 90th percentile | Real-time factor |
|---|---|---|---|---|---|---|---|
| Whisper large-v3-turbo | **23.7 %** | **11.4 %** | 20/84 | **7/159** | 0.83 s | 0.87 s | 0.47 |
| Parakeet TDT 0.6B v3 | 37.6 % | 26.7 % | 20/84 | 25/159 | **0.12 s** | **0.17 s** | **0.07** |

```mermaid
xychart-beta
  title "Word error rate, % (lower is better)"
  x-axis ["Whisper, all", "Parakeet, all", "Whisper, 2 s+", "Parakeet, 2 s+"]
  y-axis "%" 0 --> 60
  bar [23.7, 37.6, 11.4, 26.7]
```

- **Whisper is kept.** It makes half the errors of Parakeet on the utterances that carry the meeting (2 s and more), and invents text on noise three times less often.
- **Parakeet cannot be told the language.** It detects it per utterance, and on short or noisy French it switched to English: "Okay", "Yeah" on noise, and once a 15-second French sentence came out translated into English. Whisper is forced to French. In a French meeting this alone rules Parakeet out.
- **Parakeet is 7 times faster** (0.12 s per utterance against 0.83 s). Whisper already transcribes about twice as fast as people speak with one worker, so speed is not what holds a meeting back.
- **The 20 utterances lost are the same for both engines**: the audible check drops them before transcription. They are short ("yes", "OK", a cut word); none carried a question or a decision.
- The reference started from a Whisper draft, corrected by ear. This can only favour Whisper slightly; it does not explain a 15-point gap, nor the switches to English.
- Short utterances (under 2 s) are hard for both: 43 % and 55 % errors. Most are a word or two cut by the speaker detection.

## 2026-11 — Lists

qwen3.5:9b in both roles, bge-m3. Long lists (mini-games in production, player states, item types) were the weakest category. The catalogue a list question needed was never in the excerpts: neither its heading ("catalogue of types") nor its rows (a status tag) used a word of the question. The KB was then fixed by following [kb-guidelines.md](kb-guidelines.md): a catalogue page of its own, whose heading names what it lists; one place for each count; a sentence where no single default exists. The agent was not changed.

| Pass | Score /87 | % | Mean time | Answer in the excerpts |
|---|---|---|---|---|
| Before the KB fixes | 69.64 | 80 % | 41.3 s | 78.6/84 |
| After the KB fixes | **74.61** | **86 %** | 41.2 s | 81.0/84 |
| After, plus at most 3 search results per page | 72.89 | 84 % | 41.5 s | 81.0/84 |

| Category | Before | After | After, 3 per page |
|---|---|---|---|
| Lists | 7.6/15 | **13.6/15** | 12.9/15 |
| Reference values | 21.0/24 | 20.0/24 | 20.0/24 |
| Decisions and statuses | 14.0/15 | 14.0/15 | 13.0/15 |
| Vocabulary and organisation | 8.0/9 | 8.0/9 | 8.0/9 |
| Mockups | 7.0/9 | 7.0/9 | 7.0/9 |
| Code | 9.0/12 | 9.0/12 | 9.0/12 |
| Out of the KB | 3.0/3 | 3.0/3 | 3.0/3 |

```mermaid
xychart-beta
  title "Lists, score out of 15"
  x-axis ["Before the KB fixes", "After", "After, 3 per page"]
  y-axis "Score" 0 --> 15
  bar [7.6, 13.6, 12.9]
```

- **The KB fixes nearly doubled the list score** (+6 points on 15 questions), without changing any other category by more than one answer.
- **Capping a page at 3 search results is not kept.** It only reorders the excerpts: section expansion adds the capped chunks back, since they belong to the same section, so the model read the same text in another order. Two answers changed, both for the worse. A page that floods the excerpts is better split into sections (rule 10 of the guidelines) than capped by the agent.

## 2026-11 — Embeddings

| Embedding | Score /87 | % | Mean time | Median | 90th percentile | Errors |
|---|---|---|---|---|---|---|
| bge-m3 | 69.64 | 80 % | 41.3 s | 40.5 s | 53.4 s | 0 |
| embeddinggemma:300m | 69.35 | 80 % | 38.1 s | 37.7 s | 50.5 s | 0 |
| nomic-embed-text-v2-moe | 69.39 | 80 % | 39.9 s | 39.9 s | 50.4 s | 0 |
| qwen3-embedding:0.6b | 64.52 | 74 % | 45.6 s | 41.9 s | 63.3 s | 0 |
| snowflake-arctic-embed2 | 60.08 | 69 % | 40.5 s | 41.2 s | 50.2 s | 0 |

| Category | bge-m3 | embeddinggemma:300m | nomic-embed-text-v2-moe | qwen3-embedding:0.6b | snowflake-arctic-embed2 |
|---|---|---|---|---|---|
| Lists | 7.6/15 | 8.4/15 | 5.4/15 | 7.5/15 | 5.1/15 |
| Reference values | 21.0/24 | 20.0/24 | 19.0/24 | 20.0/24 | 17.0/24 |
| Decisions and statuses | 14.0/15 | 14.0/15 | 15.0/15 | 12.0/15 | 13.0/15 |
| Vocabulary and organisation | 8.0/9 | 8.0/9 | 9.0/9 | 8.0/9 | 8.0/9 |
| Mockups | 7.0/9 | 8.0/9 | 8.0/9 | 6.0/9 | 8.0/9 |
| Code | 9.0/12 | 8.0/12 | 10.0/12 | 8.0/12 | 6.0/12 |
| Out of the KB | 3.0/3 | 3.0/3 | 3.0/3 | 3.0/3 | 3.0/3 |

```mermaid
xychart-beta
  title "Score out of 87"
  x-axis ["bge-m3", "embeddinggemma:300m", "nomic-embed-text-v2-moe", "qwen3-embedding:0.6b", "snowflake-arctic-embed2"]
  y-axis "Score" 0 --> 87
  bar [69.6, 69.4, 69.4, 64.5, 60.1]
```

```mermaid
xychart-beta
  title "Mean time per answer (s)"
  x-axis ["bge-m3", "embeddinggemma:300m", "nomic-embed-text-v2-moe", "qwen3-embedding:0.6b", "snowflake-arctic-embed2"]
  y-axis "Seconds" 0 --> 68
  bar [41.3, 38.1, 39.9, 45.6, 40.5]
```

| Embedding | Answer in the excerpts | Index time | Index size |
|---|---|---|---|
| bge-m3 | 78.6/84 (94 %) | 26 min | 356M |
| embeddinggemma:300m | 76.3/84 (91 %) | 10 min | 346M |
| nomic-embed-text-v2-moe | 73.0/84 (87 %) | 9 min | 346M |
| qwen3-embedding:0.6b | 79.4/84 (94 %) | 29 min | 356M |
| snowflake-arctic-embed2 | 73.5/84 (87 %) | 26 min | 356M |

`qwen3.5:9b-q4_K_M` in both roles; each embedding model indexes the knowledge base and both code repositories from scratch. "Answer in the excerpts" scores the excerpts given to `strong` as if they were the answer: it measures the search alone, but over-counts lists, whose names can be found scattered over several excerpts without the table that lists them.

The first index (`bge-m3`) ran on the knowledge base of 2026-11-23; the others on the next day's, which only added writing rules to its `CLAUDE.md`. Those rules quoted the wrong answers they guard against, and the page was indexed: it appeared in one question's excerpts out of 87, without changing that answer. It is now excluded.

`bge-m3`, `embeddinggemma:300m` and `nomic-embed-text-v2-moe` tie (69.4 to 69.6, within one answer). `embeddinggemma` takes half the memory of `bge-m3` (0.6 GB) and indexes 2.5 times faster, but finds the expected answer in fewer excerpts. `qwen3-embedding:0.6b` finds it most often yet answers worst: its excerpts carry the answer less directly. `qwen3-embedding:4b` was stopped while indexing: the knowledge base and 159 of 1,856 code files in 50 minutes, and 3.8 GB in memory beside the language model.

**Choice: keep `bge-m3`.** No embedding does better, and it finds the expected answer most often among the three that tie. `embeddinggemma:300m` is the fallback if a meeting runs short of memory.

## 2026-10 — Excerpts and query rewriting

Knowledge base of 2026-10-24, `qwen3:8b` for both roles, without thinking (`reasoning_effort: "none"`). The expected answers of that campaign differ from November's (the knowledge base grew from 11 to 17 mini-games in production): these scores are not comparable with the ones above.

| Change | Score /87 | Kept |
|---|---|---|
| Baseline (`main` of 2026-10-24) | 78.04 | — |
| `unexpanded_sections: ['^Maquette']`: a mockup gallery is no longer read whole | 77.95 | yes: same score with 10 % fewer excerpt characters ([#23](https://github.com/sdeparte/kb-meeting-agent/pull/23)) |
| A query-rewriting hint naming what a question about the code asks (file, class, widget…) | 74.18 | no: detected code questions better (4 errors in 37 → 0) but changed every question's queries, losing 5 answers for 2 won |
| Both | 73.18 | — |

Also tried on the 29 questions alone, and dropped:

- Adding, for each identifier an excerpt cites, its row of the reference-values page: no gain, 3 % more characters.
- Searching the code as a last resort when the knowledge base does not answer: the model flagged a complete, correct answer as not covered, and an old audit report in a code repository then gave a wrong one.
- Ordering excerpts by fused rank instead of query order, expanding only the first sections, stripping link URLs: within the noise, or worse on lists.

Lessons:

- **Measure with the conventions loaded.** A harness that skipped `sync()` ran without the glossary and the `authoritative` boost, and scored 3 questions lower than the agent really does.
- **One phrasing is not enough.** With 29 questions, two prompts that differ by one sentence swapped 3 or 4 answers each way; only the 87-question set told a loss from noise.
- **Known failure: lists filtered by status.** "Which mini-games are planned?" fails: the roadmap section is longer than `SECTION_MAX_CHARS` (6,000), so only its first chunk is read, and given the whole table `qwen3:8b` lists every row as planned.
