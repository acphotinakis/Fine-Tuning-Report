Shared by Andrew. This is a copy of a chat between Claude and Andrew. Content may include unverified or unsafe content that does not represent the views of Anthropic. Shared snapshot may contain attachments and data not displayed here.
How should I layout a white paper for a school project that evaluates different fine tuned models against a custom AI model all trained on a financial corpus
Here's a structure that works well for a model-comparison white paper. A white paper is a bit more reader-friendly than an academic paper. It puts the key findings up front, then backs them up with methods and evidence.
Suggested layout
01. Title page
Title, your name(s), course, date. A subtitle can carry the main finding, e.g. "How a purpose-built model compares to fine-tuned LLMs on financial NLP tasks."
02. Executive summary (½–1 page)
Write this last. Cover the question, what you compared, the headline result and one or two takeaways. Someone who reads only this page should still get the point.
03. Introduction and motivation
Why finance is hard for general-purpose models: jargon, numbers, time-sensitive facts
The question you're answering, e.g. "Does a custom model trained on a financial corpus beat fine-tuned general models, and at what cost?"
A short list of what your paper contributes
04. Background and related work
Briefly cover earlier finance-specific models such as FinBERT and BloombergGPT, and the fine-tuning methods you used (full fine-tuning, LoRA, etc.). Keep it short. Its job is to explain why your setup makes sense.
05. Data: the financial corpus
Sources, size (documents and tokens), time range, document types (filings, news, earnings calls, etc.)
Preprocessing and cleaning
Train/validation/test splits. Split by time, so the models never train on text from after the test period. Look-ahead leakage is the most common flaw in finance ML, and graders notice when it's missing.
06. Models compared
Baselines: each base model with no fine-tuning (zero-shot). This shows how much fine-tuning actually helped.
Fine-tuned models: which base models, which fine-tuning method, and the hyperparameters
Custom model: its architecture and why you designed it that way
A summary table: model, parameter count, training method, training compute/time
07. Evaluation method
Tasks: e.g. sentiment classification, named entity recognition (NER), question answering over numbers, summarization
Metrics for each task: accuracy/F1, exact match, ROUGE, etc.
Fairness rules: same data, same splits, comparable compute budget, multiple random seeds
Practical measures: inference speed, memory use, cost
08. Results
One main comparison table, with models as rows and tasks/metrics as columns
A few charts, e.g. a grouped bar chart of scores by task and a performance-vs-cost scatter plot
Report mean ± standard deviation across seeds wherever you can
09. Analysis and discussion
Where the custom model wins or loses, and why you think that happens
Error analysis: 3–5 example failures (number handling, negation, rare terms)
Trade-offs: accuracy vs. size, speed and training effort
10. Limitations and ethics
Corpus bias, a small test set, hallucinations, the risk of relying on model output for financial decisions, and what you'd change with more time.
11. Conclusion and recommendations
Restate the answer to your question and say which model you'd choose for which use case.
12. References and appendices
Put the full hyperparameter tables, prompt templates, extra results and dataset details in the appendices.
Tips
Length: about 8–15 pages for a school white paper. Put detail in the appendices so the main text stays readable.
Visuals: one clear table and 2–4 charts beat a lot of small ones.
Answer the main question: keep coming back to it. Every section should help answer "is the custom model worth it?"
I can turn this into a doc with the section headings and short prompts under each, ready for you to fill in.
Is there a specific format that the title page should look like
No, white papers don't have one required title-page format. Check your assignment instructions first. If your instructor wants a style guide like APA or IEEE, that guide's title-page rules win. If nothing is specified, a clean layout like this is standard:
Typical white paper title page (top to bottom, centered):
Title: large and bold, and it should say what you studied. Example: Purpose-Built vs. Fine-Tuned: Evaluating Language Models on Financial Text
Subtitle (optional): smaller. It can state the scope or the headline finding.
Author name(s)
Course name/number and instructor
School name
Date
Optional extras:
Your school's logo, or a simple graphic near the top
The words "White Paper" as a small label above the title
A one-line abstract or key takeaway near the bottom
If you need APA 7 (student version), everything sits in the upper half of the page, centered and double-spaced: the bold title, then your name, department and school, course, instructor and due date. There's a page number in the top right and no running head.
If you need IEEE (common for CS and engineering), there's usually no separate title page. The title, authors and affiliations go at the top of page one, right above the abstract.
General tips:
Keep the page uncluttered, with lots of white space
Use the same font as the body text, just larger and bolder for the title
Don't put a table of contents or any body text on the title page
For this project, can you help me break down the different sections and give me some ideas of what to write primarily for the introduction and the background work. I should have enough to write about for the models, data, and evaluation methods already
For this project, can you help me break down the different sections and give me some ideas of what to write primarily for the introduction and the background work. I should have enough to write about for the models, data, and evaluation methods already. https://github.com/acphotinakis/LLMTrainBench
I'll look through your repo so the intro and background ideas fit what you actually built.

Read a page
I read your repo's README. Here's a breakdown that fits your actual project: a decoder-only model trained from scratch compared with open-source models adapted to the same financial text, trained locally on an Apple Silicon MacBook Pro with 48 GB of unified memory.
Section breakdown, adjusted for your project
Executive summary. Write this last, once you have results.
Introduction. The problem, why it matters, your research question and your contributions.
Background and related work. Domain-specific language models, ways to adapt a model, the architecture ideas your model uses, and how language models are evaluated.
Data. The corpus, tokenization and splits (you have this covered).
Models. The scratch model, plus Qwen 2.5, SmolLM2 and Pythia with LoRA/QLoRA (covered).
Training setup. Hardware, compute budget, hyperparameters. Make this its own short section, because your laptop-scale constraint is part of the story.
Evaluation method (covered).
Results.
Discussion. Trade-offs, cost and error analysis.
Limitations and future work. You can draw on the experimental modules in your repo here.
Conclusion.
Introduction: ideas
Aim for about 1–1.5 pages with this four-part arc.
01. Hook: why finance needs specialized language models
Financial text is full of jargon ("basis points, " "EBITDA, " "guidance"), dense with numbers and very sensitive to context: "beat estimates" and "missed estimates" mean opposite things.
General-purpose language models are trained mostly on web text, so financial language is a small slice of what they've seen.
Firms have answered by building finance-specific models, but those took enormous budgets.
02. The gap: what's unclear for smaller teams
Most domain-specific work comes from organizations with large GPU clusters. A student, a small firm or a solo analyst faces a different choice.
Option A: train a small model from scratch on only the domain corpus.
Option B: take an existing general-purpose model and adapt it cheaply with LoRA or QLoRA.
Nobody gives clear guidance on which works better on consumer hardware. That framing is the strongest angle for your paper, since it turns the laptop from a limitation into the point of the study.
03. Your research question, for example:
Under a consumer-hardware compute budget, how does a small transformer pretrained from scratch on financial text compare to general-purpose open models adapted to the same corpus with parameter-efficient fine-tuning, in language-modeling quality, task accuracy and resource cost?
You could add sub-questions:
Does seeing only in-domain data make up for a model being much smaller and trained on far fewer tokens?
Which adaptation gives the biggest improvement over its base model?
What do memory use and training time cost relative to the accuracy gained?
04. Contributions (a 3–4 bullet list)
A reproducible pipeline (LLM Flow) for pretraining a small model and adapting open models on the same financial corpus
A controlled comparison that holds the data fixed
Comparisons that work across different tokenizers. Your README notes that per-token losses from different tokenizers are not treated as directly comparable, which is why bits per byte matters.
Practical guidance for teams with limited compute
Background and related work: ideas
Organize this section by theme, not as a list of papers. Each subsection should end by tying back to your project.
2.1 Domain-specific language models in finance
FinBERT (2019–2020): BERT adapted to financial text, mainly for sentiment analysis
BloombergGPT (2023): about 50B parameters, trained on a mix of Bloomberg's own financial data and general data. It's the clearest example of the "build your own" approach, and it was very expensive.
FinGPT: an open-source alternative that adapts existing models cheaply instead of training from scratch
Tie-in: your project tests a scaled-down version of the same build-vs-adapt debate.
2.2 Domain-adaptive pretraining
Gururangan et al. (2020), "Don't Stop Pretraining", showed that continuing to pretrain a general model on domain text improves results in that domain.
Tie-in: this supports the continued-pretraining and adapter approach your baselines use.
2.3 Parameter-efficient fine-tuning
LoRA (Hu et al., 2021) freezes the base model and trains small low-rank matrices instead, which cuts memory and storage use a lot.
QLoRA (Dettmers et al., 2023) adds 4-bit quantization of the base model, which lets larger models fit on modest hardware.
Tie-in: this is what makes adapting Qwen, SmolLM2 and Pythia feasible on your setup.
2.4 Building blocks of modern small transformers
Your scratch model uses modern components including RoPE, RMSNorm, and grouped-query attention. Explain briefly why each one matters:
RoPE (Su et al., 2021): rotary position embeddings, which encode relative position well
RMSNorm (Zhang & Sennrich, 2019): a cheaper replacement for LayerNorm
Grouped-query attention (Ainslie et al., 2023): makes attention more memory-efficient during inference
Scaling laws (Kaplan et al., 2020; Hoffmann et al. / "Chinchilla", 2022): how model size and amount of training data trade off. This helps you explain why a model with about 51M parameters is at a disadvantage and what would count as a fair test.
2.5 The comparison models
Write one short paragraph per model:
Pythia (EleutherAI, 2023): built for research, with transparent training data and checkpoints, so it makes a clean baseline
SmolLM2 (Hugging Face): small models trained on carefully curated, high-quality data
Qwen 2.5 (Alibaba): a strong multilingual general-purpose model family
2.6 Evaluating language models
Perplexity vs. bits per byte: perplexity depends on the tokenizer, while bits per byte normalizes by raw text length, so models with different tokenizers can be compared fairly. This directly justifies one of your core metrics.
Task-based evaluation: QA and extraction accuracy show whether the model is actually useful, not just good at predicting the next token.
You could briefly mention existing finance benchmarks (FinQA, Financial PhraseBank, FiQA) as context or future work.
One thing to watch
Your README says scratch-model training is underway and no comparative results exist yet. So write the introduction around the question, not the answer. Contribution bullets like "we find that…" can wait until the results are in.
The years and authors above are from what I know of these papers without looking them up, so check each citation against the original before you finalize your references. I can turn this into a doc with these section headings and the bullets as writing prompts.
Files hidden when shared
How is this for the first section of related work?
It's a solid start. The main idea comes through, the citations are in the right places, and FinBERT is a good first example. Some changes would make it stronger:
Content
Soften "the first example." "First" is easy to challenge, and there's even a second, separate FinBERT (Yang et al., 2020). "One of the earliest and most widely cited" is safer.
Describe the method more precisely. As far as I know, Araci didn't only fine-tune BERT. He first further pretrained it on financial news text, then fine-tuned it on labeled sentiment datasets. That two-step process ties directly to your project's continued-pretraining approach, so it's worth spelling out. Check the paper's methods section to confirm the details.
Say what it outperformed. "General language models across multiple metrics" is vague. Name the benchmarks or the previous best approaches it beat, and ideally add one number from the paper.
"Researchers" (plural). The paper came from Araci's master's thesis. "Araci hypothesized…" is more accurate.
Link it back to your project. A related-work paragraph should end by connecting to your study. FinBERT is an encoder-only classifier, and your models are decoder-only generative models. That difference is a natural lead-in.
"Confirms" overclaims. One model "supports" an idea; it doesn't confirm it.
Writing and LaTeX
The first sentence is a comma splice, so split it into two sentences. Also, "financial" shouldn't be capitalized.
Use FinBERT~\cite{...} is. There's currently no space after the closing brace (}is). The ~ keeps the name and the citation number on the same line.
"researchers solution" should be "researchers' solution."
Add hyphens: "general-purpose, " "domain-specific."
"being unable to be used effectively for" is wordy. "performing poorly on" says the same thing.
Revised version:
latex
Specialized language models are not a new idea in finance. One of the
earliest and most widely cited examples is FinBERT~\cite{araci2019finbertfinancialsentimentanalysis}, 
developed at the University of Amsterdam for financial sentiment analysis.
Araci observed that general-purpose models performed poorly on financial
sentiment tasks because of the domain's specialized vocabulary and the
scarcity of labeled financial data. His approach built on BERT
(Bidirectional Encoder Representations from Transformers)~\cite{devlin2019bertpretrainingdeepbidirectional}:
the model was further pretrained on a corpus of financial news and then
fine-tuned on labeled financial sentiment datasets. FinBERT outperformed
prior state-of-the-art methods on these benchmarks, supporting the idea
that domain-specific training improves performance on domain-specific
tasks. However, FinBERT is an encoder-only model built for classification
and does not generate text, leaving open whether these benefits carry
over to the decoder-only generative models studied in this paper.
The last sentence sets up your next paragraph nicely. That could be BloombergGPT, the large-scale generative version of the same idea.
Files hidden when shared
I thought the last sentence did this?
You're partly right. Your last sentence does connect FinBERT to the paper's overall premise, that specialized models do better on domain-specific tasks, and that's a real link.
What it doesn't do is show how your study differs from or builds on FinBERT. A reader finishes the paragraph knowing that specialization helped back then, but not what's still open or why your paper is needed. Good related-work paragraphs usually make one of these moves at the end:
What's different: FinBERT is an encoder-only classifier; you study decoder-only generative models.
What's still unanswered: whether a small model trained from scratch can match general models adapted with LoRA.
What scale it worked at: for example, contrasting with your consumer-hardware setup.
So you don't need to replace your sentence, just extend it. Keep your "specialization helps" point, then add a clause naming the gap:
…supporting the idea that domain-specific training improves performance on domain-specific tasks. However, FinBERT is an encoder-only model built for classification, leaving open whether these benefits carry over to decoder-only generative models.
Your sentence says why FinBERT matters, and the added clause says why your paper is still needed.
