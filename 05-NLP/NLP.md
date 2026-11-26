# Natural Language Processing

*Last updated: 27 November 2026 · One note for text preparation, representations, models, tasks, evaluation and practical use.*

Short explanations and editable steps. Diagrams show information flow or actual calculated results. All small datasets, probabilities and examples are dummy teaching data unless stated otherwise.

**Contents**

- [01 · What NLP is and what it does](#nlp-start)
    - [1.1 · Main task groups](#nlp-task-types)
    - [1.2 · Levels of language](#nlp-language-levels)
    - [1.3 · Why language is difficult](#nlp-challenges)
- [02 · Corpus, labels and workflow](#nlp-data-workflow)
    - [2.1 · Design the dataset](#nlp-corpus)
    - [2.2 · Annotation and agreement](#nlp-annotation)
    - [2.3 · Split before learning text features](#nlp-splits)
    - [2.4 · Build in this order](#nlp-workflow)
- [03 · Text cleaning and normalization](#nlp-preprocessing)
    - [3.1 · Decide what to preserve](#nlp-cleaning)
    - [3.2 · Unicode, language and spelling](#nlp-unicode)
    - [3.3 · Stemming and lemmatization](#nlp-stem-lemma)
- [04 · Tokenization and input encoding](#nlp-tokenization)
    - [4.1 · Sentence, word, subword, character and byte units](#nlp-token-types)
    - [4.2 · Byte-Pair Encoding (BPE)](#nlp-bpe)
    - [4.3 · WordPiece and SentencePiece](#nlp-wordpiece)
    - [4.4 · Special tokens, masks, padding and truncation](#nlp-input-batches)
- [05 · Sparse text representations](#nlp-sparse)
    - [5.1 · Bag-of-words (BoW)](#nlp-bow)
    - [5.2 · TF-IDF: emphasize informative terms](#nlp-tfidf)
    - [5.3 · Word and character n-grams](#nlp-ngrams)
    - [5.4 · Hashing and vocabulary choices](#nlp-hashing)
    - [5.5 · BM25 for lexical ranking](#nlp-bm25)
- [06 · Dense and contextual embeddings](#nlp-embeddings)
    - [6.1 · Word2Vec: CBOW and Skip-Gram](#nlp-word2vec)
    - [6.2 · GloVe and FastText](#nlp-glove-fasttext)
    - [6.3 · ELMo and contextual representations](#nlp-contextual)
    - [6.4 · Sentence and document embeddings](#nlp-sentence-vectors)
    - [6.5 · Cosine similarity and vector limitations](#nlp-cosine)
- [07 · Topic modeling: LSA, LDA and NMF](#nlp-topics)
    - [7.1 · Three different mechanisms](#nlp-topic-methods)
    - [7.2 · How LDA represents a document](#nlp-lda-process)
    - [7.3 · Inspect a fitted example](#nlp-topic-worked)
    - [7.4 · Choose K and check usefulness](#nlp-topic-evaluation)
- [08 · Classical and neural NLP models](#nlp-models)
    - [8.1 · Classical baselines](#nlp-classical-models)
    - [8.2 · Neural sequence models for text](#nlp-neural-models)
    - [8.3 · BERT and encoder variants](#nlp-bert)
    - [8.4 · GPT, T5 and BART](#nlp-generation-models)
    - [8.5 · Pretraining, fine-tuning and prompting](#nlp-adaptation)
- [09 · Text classification: a complete baseline](#nlp-classification)
    - [9.1 · Choose the target and label structure](#nlp-classification-target)
    - [9.2 · Start with dummy training data](#nlp-classification-data)
    - [9.3 · Fit the pipeline and make predictions](#nlp-classification-fit)
    - [9.4 · Inspect actual held-out predictions](#nlp-classification-results)
    - [9.5 · Evaluate, then improve the actual weakness](#nlp-classification-evaluate)
- [10 · Tagging, parsing and information extraction](#nlp-extraction)
    - [10.1 · POS tagging, morphology and syntax](#nlp-pos)
    - [10.2 · Named Entity Recognition (NER)](#nlp-ner)
    - [10.3 · Evaluate the span, not only individual tokens](#nlp-span-eval)
    - [10.4 · Linking, coreference, relations and events](#nlp-relations)
- [11 · Similarity, retrieval and language inference](#nlp-similarity-retrieval)
    - [11.1 · Keep the target distinction clear](#nlp-pair-tasks)
    - [11.2 · Sparse, bi-encoder and cross-encoder retrieval](#nlp-retrieval-models)
    - [11.3 · Evaluate the actual search problem](#nlp-retrieval-evaluation)
- [12 · Question answering](#nlp-qa)
    - [12.1 · Extractive, generative and open-domain QA](#nlp-qa-types)
    - [12.2 · How an extractive reader works](#nlp-extractive-qa)
    - [12.3 · Grounded generative answers](#nlp-grounded-qa)
- [13 · Text summarization](#nlp-summary)
    - [13.1 · Extractive and abstractive summaries](#nlp-summary-types)
    - [13.2 · Work from source facts to a summary](#nlp-summary-process)
    - [13.3 · Evaluate beyond overlap](#nlp-summary-evaluation)
- [14 · Translation, multilingual and low-resource NLP](#nlp-translation)
    - [14.1 · Statistical and neural translation](#nlp-mt-methods)
    - [14.2 · Cross-lingual representations and code-switching](#nlp-multilingual)
    - [14.3 · Low-resource strategies](#nlp-low-resource)
    - [14.4 · Translation quality](#nlp-mt-evaluate)
- [15 · Text generation and controlled outputs](#nlp-generation)
    - [15.1 · From context to a next token](#nlp-generation-process)
    - [15.2 · Temperature, top-k and top-p](#nlp-generation-sampling)
    - [15.3 · Controlled, story and code generation](#nlp-controlled-generation)
    - [15.4 · Training and adaptation connections](#nlp-generation-training)
- [16 · Conversational AI and dialogue](#nlp-dialogue)
    - [16.1 · Task-oriented and open-domain dialogue](#nlp-dialogue-types)
    - [16.2 · Intent, slots, state and policy](#nlp-dialogue-state)
    - [16.3 · Evaluate complete conversations](#nlp-dialogue-evaluation)
- [17 · NLP evaluation and error analysis](#nlp-evaluation)
    - [17.1 · Match the measure to the task](#nlp-task-metrics)
    - [17.2 · BLEU, ROUGE and related metrics](#nlp-overlap-metrics)
    - [17.3 · Human rubrics, learned judges and uncertainty](#nlp-human-evaluation)
    - [17.4 · Language-aware error slices](#nlp-error-slices)
- [18 · Practical tools, deployment and responsible NLP](#nlp-production)
    - [18.1 · Tools and reproducible artifacts](#nlp-tools)
    - [18.2 · Monitor the full input-to-output path](#nlp-monitoring)
    - [18.3 · Ethics, privacy and harmful shortcuts](#nlp-ethics)
    - [18.4 · Advanced connections and sensible next steps](#nlp-advanced-connections)
    - [18.5 · Revision map](#nlp-reading-map)

<a id="nlp-start"></a>
## 01 · What NLP is and what it does

**Natural Language Processing (NLP) is a field of AI that helps computers process, understand and generate human language.** The output may be a label, an entity, a matching document or new text.

![Text becomes a task-specific representation, model input and output](../images/curriculum/05-NLP/001-language-to-task-workflow.png)

<a id="nlp-task-types"></a>
### 1.1 · Main task groups

![NLP task map: understand/extract, generate/transform, retrieve/interact](../images/curriculum/05-NLP/002-nlp-task-map.png)

| Group | What happens | Example |
|---|---|---|
| Natural Language Understanding (NLU) | Extract useful meaning or a decision from language | Find the intent of a support ticket |
| Natural Language Generation (NLG) | Produce language from a prompt, source or structured data | Write an answer or summary |
| Retrieval and interaction | Find relevant information and maintain an exchange | Search policies; answer a follow-up question |

These groups overlap. Summarization produces text but must also use the source correctly. A chatbot may classify intent, extract slots, call a tool and generate a response.

<a id="nlp-language-levels"></a>
### 1.2 · Levels of language

| Term | Simple meaning | Example |
|---|---|---|
| Morphology | Structure inside a word | deliver → delivered → delivery |
| Syntax | How words form a sentence | Who performed an action on whom? |
| Semantics | Meaning of words and sentences | “refund” relates to returning money |
| Pragmatics | Meaning from situation and speaker intent | “Can you open it?” may be a request, not a question about ability |
| Discourse | Connections across sentences | Who does “she” refer to? |
| Phonology | Sound patterns in spoken language | Relevant when processing speech; audio models are in the DL note |

Words, sentences and documents are different units. Choose the unit that matches the answer needed.

<a id="nlp-challenges"></a>
### 1.3 · Why language is difficult

| Problem | Example | Useful response |
|---|---|---|
| Ambiguity | “bank” can refer to finance or a river edge | Use surrounding context |
| Negation | “helpful” versus “not helpful” | Preserve negation and test it |
| Word order | “dog bites man” versus “man bites dog” | Use order-sensitive features/models where needed |
| Sarcasm | “Great, another failed payment.” | Context, labels and error analysis |
| Domain terms | An internal product code | Preserve rare terms; use domain data |
| Language variation | Dialects, mixed languages and spelling variation | Evaluate the actual population |
| Long context | Important evidence appears far away | Suitable chunking, retrieval and context checks |

Rules are useful for clear patterns. Statistical models learn patterns from data. Neural models learn representations. None removes the need for a clear task and honest evaluation.

---

<a id="nlp-data-workflow"></a>
## 02 · Corpus, labels and workflow

**A corpus is a collection of language examples.** Its sources, labels and split rules determine what we can learn and what a score means.

<a id="nlp-corpus"></a>
### 2.1 · Design the dataset

| Define | Support-ticket example |
|---|---|
| One example | One ticket at the time it needs routing |
| Target | Primary action: billing or delivery |
| Available features | Text already written by the customer |
| Unavailable information | Final resolution message or agent-assigned outcome created later |
| Population | The customers/languages/channels that will use the system |
| Useful action | Route automatically or ask for review |

For sentiment, define whose sentiment and toward what. For NER, define whether “New Delhi” is one location span. For dialogue, distinguish an intent from the outcome of a later tool call.

<a id="nlp-annotation"></a>
### 2.2 · Annotation and agreement

| Step | What to do |
|---|---|
| Write guidelines | Include definitions, boundary rules and difficult examples |
| Pilot | Ask annotators to label a small shared sample |
| Compare | Inspect disagreement and suitable agreement measures |
| Resolve | Improve the rules and adjudicate unresolved cases |
| Audit | Check rare classes, sources and label changes |

Agreement is consistency, not proof of truth. Cohen’s kappa adjusts categorical agreement for a chosen chance baseline; span agreement also depends on boundaries. Preserve uncertain labels rather than hiding ambiguity.

Store original text, source ID, language, time, annotation version and relevant offsets. Byte offsets, Unicode code-point offsets and tokenizer positions are not interchangeable.

<a id="nlp-splits"></a>
### 2.3 · Split before learning text features

| Deployment goal | Suitable separation |
|---|---|
| New customers | Keep each customer in one part |
| New documents | Keep duplicate/near-duplicate documents together |
| Future tickets | Earlier training, later validation/test |
| New websites or companies | Hold out sources/domains |
| Multilingual use | Report language-specific support and results |

Fit vocabulary, IDF, topic models, selected features and any learned normalization on training data only. Do not fit a vocabulary on all documents and then call the result untouched validation.

Pretrained models can contain evaluation material from earlier pretraining. Check contamination where feasible and be clear about what is known.

<a id="nlp-workflow"></a>
### 2.4 · Build in this order

**Task and labels → valid split → preserve/prepare text → representation → simple baseline → validation errors → useful change → final test → monitor.**

Keep the test set out of choices about cleanup, vocabulary, model, threshold and prompt. Use the same cases and comparable budgets when comparing methods. A small lexical baseline is often a useful check before a larger encoder or generator.

---

<a id="nlp-preprocessing"></a>
## 03 · Text cleaning and normalization

**Preprocessing makes text consistent without removing information the task needs.** It is a set of choices, not a rule to delete everything except words.

![Removing negation or punctuation can change meaning and sentiment](../images/curriculum/05-NLP/004-cleaning-preserves-meaning.png)

<a id="nlp-cleaning"></a>
### 3.1 · Decide what to preserve

| Operation | Can help when | Can hurt when |
|---|---|---|
| Lowercasing | Case is irrelevant to a lexical task | Names, acronyms or a cased pretrained model need it |
| Remove markup | HTML tags are extraction noise | Layout/links carry needed information |
| Remove punctuation | Some simple bag-of-words tasks | Negation, code, emoticons and sentence boundaries matter |
| Remove stop words | Some topic/retrieval baselines | “not”, “without” or other small words change meaning |
| Normalize whitespace | Inconsistent formatting | Indentation is meaningful, such as code |
| Handle emojis | Convert consistently or keep them | Emoji sentiment disappears if simply removed |
| Replace URLs/IDs | Exact values are irrelevant or identifying | Product/order identifiers must match exactly |

Preserve the raw text alongside the processed version. Redaction rules should be auditable. A placeholder such as `[EMAIL]` can preserve the type without keeping the exact address, if that fits the task.

<a id="nlp-unicode"></a>
### 3.2 · Unicode, language and spelling

**Unicode normalization makes certain equivalent character forms consistent.** NFC and NFKC serve different purposes; compatibility normalization can change distinctions a task needs.

| Issue | Practical check |
|---|---|
| Visually similar characters | Look at actual code points, especially identifiers |
| Accents and diacritics | Removing them may merge different names/words |
| Script and language | Script detection is not full language identification |
| Mixed languages | One message may need more than one language label |
| Spelling correction | Preserve original names, domain terms and intentional variation |
| Transliteration | Script conversion is not translation of meaning |

Use the pretrained tokenizer’s expected normalization. A new cleanup rule can change every token and invalidate old offsets. Edit distance counts chosen insertion, deletion and substitution costs; a nearby spelling is not necessarily the intended word.

<a id="nlp-stem-lemma"></a>
### 3.3 · Stemming and lemmatization

| Method | What happens | Limit |
|---|---|---|
| Stemming | Apply word-form shortening rules | May produce a non-word and merge unrelated forms |
| Lemmatization | Map to a dictionary/base form, often using part of speech | Needs suitable language resources and context |

“running” may map to “run”. “better” can need a dictionary/context-aware rule to map to “good”. Do not assume that chopping a suffix is the same as understanding a word.

Sparse baselines may benefit from normalization. A pretrained subword encoder often expects the original surface text with its own tokenizer. Test the change instead of automatically applying every cleanup step.

---

<a id="nlp-tokenization"></a>
## 04 · Tokenization and input encoding

**Tokenization splits text into units the model uses.** The tokenizer, vocabulary and special-token rules must match the model.

![Word, illustrative subword and character tokenizations](../images/curriculum/05-NLP/005-tokenization-granularity.png)

<a id="nlp-token-types"></a>
### 4.1 · Sentence, word, subword, character and byte units

| Unit | Useful feature | Main cost/problem |
|---|---|---|
| Sentence | Groups a local statement | Abbreviations and punctuation make boundaries ambiguous |
| Word | Easy to inspect | Unknown words and vocabulary growth; whitespace is not universal |
| Subword | Reuse pieces across word forms | Longer words may split into many pieces |
| Character | Small vocabulary; spelling information | Longer sequences and more difficult long-range composition |
| Byte | Can represent encoded text without a separate unknown character in byte-complete schemes | Sequence length and readable boundaries differ from words |

A token ID is an index, not a numeric measure of meaning. ID 100 is not “twice as meaningful” as ID 50. The embedding lookup learns what each ID represents.

<a id="nlp-bpe"></a>
### 4.2 · Byte-Pair Encoding (BPE)

**BPE learns reusable token pieces by repeatedly merging selected adjacent symbols.** A common training rule chooses the most frequent pair in the weighted training corpus.

![Two learned merges turn characters into larger reusable pieces](../images/curriculum/05-NLP/006-bpe-learned-merges.png)

Teaching corpus: **low × 3, lower × 2, new × 2**. Start with characters plus an end-of-word marker `</w>`. Count adjacent pairs within each word, weighted by word frequency. For tied maximum counts, this example chooses the lexicographically first pair.

| Round | Chosen pair | Weighted count | New piece |
|---|---|---:|---|
| 1 | l + o | 5 | lo |
| 2 | lo + w | 5 | low |
| 3 | low + `</w>` | 3 | low`</w>` |

After each merge, recalculate pair counts. At encoding time, apply the learned merge rules; do not learn new merges from the test sentence. Real tokenizers can use different boundary, byte and preprocessing rules.

<a id="nlp-wordpiece"></a>
### 4.3 · WordPiece and SentencePiece

| Method/tool | How it differs | Important point |
|---|---|---|
| WordPiece | Learns subword units using a training criterion different from ordinary most-frequent-pair BPE | A common explanation scores pair association; exact trainers can vary |
| WordPiece encoding | Choose vocabulary pieces covering a word, commonly by longest-match-first | Continuation markers such as `##` are tokenizer conventions |
| Unigram language-model tokenization | Start with candidate pieces and prune using a likelihood-based objective | Several segmentations may be possible |
| SentencePiece | Toolkit that can learn BPE or Unigram tokenization from raw text | It is not one separate merge algorithm; whitespace handling is part of its representation |

For WordPiece, a common teaching score is pair frequency divided by the product of the two piece frequencies. Recalculate after a merge; this favors association rather than raw pair count alone. For Unigram, learn piece probabilities and remove candidate pieces according to their effect on corpus likelihood. Encoding chooses a suitable segmentation under the learned model.

Use the model’s actual tokenizer. The split `un | happi | ness` in the diagram is illustrative, not claimed output of BERT, GPT or another specific tokenizer.

References: [BPE explanation](https://huggingface.co/learn/llm-course/en/chapter6/5), [WordPiece](https://huggingface.co/learn/llm-course/en/chapter6/6), [SentencePiece](https://github.com/google/sentencepiece).

<a id="nlp-input-batches"></a>
### 4.4 · Special tokens, masks, padding and truncation

| Input part | Role | Check |
|---|---|---|
| Start/end/separator tokens | Mark the model’s intended boundaries | Use the checkpoint’s rules |
| Padding | Make examples fit a batch shape | Padded tokens should not act as real evidence or target loss |
| Attention mask | Indicate visible positions | Padding and causal masks solve different problems |
| Position information | Represent order/relative location | Not the same as token IDs |
| Token-type IDs | Distinguish segments in models that use them | Not required by every model |
| Offset mapping | Link tokens back to original text spans | Subword, character and byte positions differ |
| Truncation / chunking | Handle text longer than the model budget | Important evidence may be dropped or split |

For token labels, align the original spans with subwords. Decide whether all subpieces receive labels or only selected pieces contribute to loss. Apply that same convention during decoding/evaluation.

---

<a id="nlp-sparse"></a>
## 05 · Sparse text representations

**A sparse representation uses a large vocabulary where most values in each document row are zero.** Bag-of-words and TF-IDF are sparse text features; they are not usually called learned dense word embeddings.

<a id="nlp-bow"></a>
### 5.1 · Bag-of-words (BoW)

**Bag-of-words counts vocabulary terms in a document, ignoring their order.**

![Term counts for three dummy messages](../images/curriculum/05-NLP/007-bag-of-words-matrix.png)

| Document | delivery | late | parcel | received | refund |
|---|---:|---:|---:|---:|---:|
| D1: late parcel | 0 | 1 | 1 | 0 | 0 |
| D2: late delivery | 1 | 1 | 0 | 0 | 0 |
| D3: refund received | 0 | 0 | 0 | 1 | 1 |

Build the vocabulary from training → count each document’s terms → give the rows to a model. Binary occurrence features record presence rather than counts.

![Identical word counts can hide different subject-object relationships](../images/curriculum/05-NLP/003-word-order-count-limit.png)

BoW can be strong when exact terms predict the task. It misses order and does not automatically connect synonyms.

<a id="nlp-tfidf"></a>
### 5.2 · TF-IDF: emphasize informative terms

**TF-IDF combines a term’s within-document frequency with how uncommon it is across training documents.** A word found in every document is usually less helpful for separating them.

One common smoothed rule, used by the example:

$$
IDF(t)=\ln\left(\frac{N+1}{df(t)+1}\right)+1,\qquad
w_{d,t}=tf(d,t)\times IDF(t)
$$

**N** = training document count; **df(t)** = number of training documents containing term t; **tf(d,t)** = term count in document d here; **w** = unnormalized TF-IDF value; **ln** = natural logarithm. Other conventions differ.

| Term in the three-document corpus | df | Smoothed IDF |
|---|---:|---:|
| late | 2 | ln(4/3) + 1 = **1.287682** |
| delivery, parcel, received, refund | 1 each | ln(4/2) + 1 = **1.693147** |

For D1, raw weights are **late = 1.287682** and **parcel = 1.693147**. Divide the row by its L2 length for optional unit normalization: **late = 0.605349; parcel = 0.795961**.

![Calculated TF-IDF weights before and after L2 normalization](../images/curriculum/05-NLP/008-tfidf-weighting.png)

The rarer term gets more weight in this corpus. IDF does not mean “important in the world”. A typo or identifier can be rare too. Learn IDF from training only and reuse it later.

<a id="nlp-ngrams"></a>
### 5.3 · Word and character n-grams

**An n-gram is a sequence of n adjacent units.** Units may be words or characters.

| Choice | Example / useful signal | Limit |
|---|---|---|
| Unigram | “not”, “helpful” separately | Loses their local combination |
| Bigram | “not helpful” | Captures a short phrase, not full sentence meaning |
| Trigram | “refund not received” | More specific, but vocabulary grows |
| Character n-gram | Pieces inside “delivery” | Useful for spelling/morphology; may match unrelated strings |

N-grams can make a linear classifier sensitive to short word order. More n-grams also increase memory and sparsity. Validate vocabulary limits, minimum document frequency and sublinear TF rather than assuming more features always help.

<a id="nlp-hashing"></a>
### 5.4 · Hashing and vocabulary choices

| Choice | What it does | Main caution |
|---|---|---|
| Fixed vocabulary | Explicit term-to-column map | New terms may be ignored |
| Minimum/maximum document frequency | Remove selected rare/common terms | Rare domain terms can still matter |
| Feature hashing | Map tokens into a fixed number of columns | Collisions mix terms; reversing a column to one word is difficult |
| Sublinear TF | Use a slower-growing function of repeated counts | Changes within-document weighting |

Signed hashing can produce negative values. A model requiring nonnegative counts, such as Multinomial Naive Bayes, needs an appropriate configuration/representation.

<a id="nlp-bm25"></a>
### 5.5 · BM25 for lexical ranking

**BM25 scores query–document matches using term rarity, saturating term frequency and document-length adjustment.** Repeating a query word gives diminishing gains.

![BM25 frequency contribution saturates while raw term count keeps growing](../images/curriculum/05-NLP/009-bm25-saturation.png)

A common variant sums, over query terms t:

$$
score(q,d)=\sum_{t\in q} IDF(t)\,
\frac{f(t,d)(k_1+1)}{f(t,d)+k_1(1-b+b\,|d|/avgdl)}
$$

**q/d** = query/document; **f(t,d)** = term frequency; **|d|** = document length; **avgdl** = average training/index document length; **k₁** = saturation setting; **b** = length-normalization setting. State the IDF variant too; implementations differ.

For retrieval, an index can contain documents that are genuinely available for the query. This differs from learning a classifier’s vocabulary/IDF from its held-out test data. Do not use hidden relevance labels to tune ranking.

Use lexical ranking when exact names, codes or terms matter. Dense retrieval can help paraphrases. A hybrid can combine both; neither lexical nor dense retrieval alone guarantees a relevant answer.

Implementation reference: [scikit-learn text feature extraction](https://scikit-learn.org/stable/modules/feature_extraction.html#text-feature-extraction).

---

<a id="nlp-embeddings"></a>
## 06 · Dense and contextual embeddings

**An embedding is a learned dense vector used to represent an item.** A static word embedding gives a word type one learned vector; a contextual embedding changes with surrounding text.

<a id="nlp-word2vec"></a>
### 6.1 · Word2Vec: CBOW and Skip-Gram

![CBOW predicts a center word from context; Skip-Gram predicts context from the center](../images/curriculum/05-NLP/010-word2vec-cbow-skipgram.png)

| Model | Training example | What gets learned |
|---|---|---|
| CBOW | From context “parcel … late”, predict “arrives” | Embeddings that help combine context |
| Skip-Gram | From “arrives”, predict nearby “parcel” and “late” | Embeddings useful for predicting context words |

Process: build training windows → look up vectors → calculate the prediction objective → backpropagate → update embedding/output parameters. The window size changes which relationships the model sees.

**Negative sampling** compares an observed pair with sampled noise words instead of scoring the entire vocabulary each time. Noise samples are not guaranteed to be semantically unrelated; they are sampled for the training objective.

For one positive pair and k negatives, a common maximized objective is:

$$
\log\sigma(u_o^\top v_c)+\sum_{j=1}^{k}\log\sigma(-u_{n_j}^\top v_c)
$$

**v_c** = center-word vector; **u_o** = observed context/output vector; **u_nⱼ** = a sampled negative’s output vector; **σ** = sigmoid; **k** = number of noise samples. Increase the positive score and decrease sampled negative scores. The two embedding tables have different training roles.

References: [Word2Vec](https://arxiv.org/abs/1301.3781), [negative sampling](https://arxiv.org/abs/1310.4546).

<a id="nlp-glove-fasttext"></a>
### 6.2 · GloVe and FastText

| Method | Learning mechanism | Use / limit |
|---|---|---|
| GloVe | Fit word vectors to weighted global word co-occurrence information | Corpus-wide statistics; ordinary form still gives static word vectors |
| FastText word vectors | Represent words using character n-gram information as well as word-level information | Helps morphology and some unseen words; not a guarantee of correct meaning |

GloVe first counts context-window word pairs across the corpus. It fits weighted vector dot products plus biases toward log co-occurrence counts. FastText splits a word into character n-grams, combines their vectors and updates the shared pieces through its prediction objective.

FastText can compose a vector for many unseen words from known character pieces. It is not the same as a Transformer using subword token IDs. Static embeddings still give “bank” the same word-type representation in both financial and river contexts.

References: [GloVe](https://aclanthology.org/D14-1162/), [FastText subword vectors](https://arxiv.org/abs/1607.04606).

<a id="nlp-contextual"></a>
### 6.3 · ELMo and contextual representations

![The same word gets different contextual representations in two sentences](../images/curriculum/05-NLP/012-static-contextual-meaning.png)

**ELMo creates context-dependent representations from a pretrained bidirectional language model.** It uses a character-based input representation and deep recurrent language-model features. Downstream tasks can learn how to combine its layers.

Transformer encoders also produce contextual token vectors, using attention rather than the same recurrent mechanism. A token vector, a pooled sentence vector and a document vector serve different purposes.

A contextual model still needs enough relevant context. A plausible vector does not resolve an intentionally ambiguous sentence without further information. Reference: [ELMo](https://arxiv.org/abs/1802.05365).

<a id="nlp-sentence-vectors"></a>
### 6.4 · Sentence and document embeddings

| Method | Process | Check |
|---|---|---|
| Average static vectors | Combine word vectors | Loses much order/context; handle unknown words |
| Mean-pool contextual vectors | Average selected token vectors using a valid-token mask | Pooling alone does not guarantee useful semantic distances |
| Special-token pooling | Use a designated position’s representation | Depends on training objective/model |
| Sentence embedding model | Train explicitly for pair similarity/retrieval or another sentence-level objective | Match domain, language and task |

Sentence-BERT-style bi-encoders make sentence similarity efficient by encoding texts separately. Generic BERT `[CLS]` output is not automatically the best sentence-similarity representation.

Long documents may need chunking and a clear aggregation/retrieval policy. Averaging unrelated sections can hide the one relevant passage. Reference: [Sentence-BERT](https://arxiv.org/abs/1908.10084).

<a id="nlp-cosine"></a>
### 6.5 · Cosine similarity and vector limitations

$$
\operatorname{cos}(a,b)=\frac{a^\top b}{\lVert a\rVert_2\lVert b\rVert_2}
$$

**a/b** = nonzero vectors; **aᵀb** = dot product; **‖ ‖₂** = vector length. Cosine compares direction. Dot product also depends on magnitude unless vectors are normalized.

![Constructed vectors show cosine geometry, not real trained embedding coordinates](../images/curriculum/05-NLP/011-cosine-vector-geometry.png)

In this constructed example, parcel = [1,0] and delivery = [0.8,0.2], giving cosine **0.970143**. These values illustrate the calculation; they are not measured language-model embeddings.

High similarity is not proof of equivalence, entailment or factual agreement. “Refund received” and “refund not received” may be close in topic but opposite in status. Check the distinction the task needs.

---

<a id="nlp-topics"></a>
## 07 · Topic modeling: LSA, LDA and NMF

**Topic modeling looks for recurring word patterns across documents without using task labels.** A component/topic is not automatically a correct business category.

<a id="nlp-topic-methods"></a>
### 7.1 · Three different mechanisms

| Method | Process | Main limit |
|---|---|---|
| Latent Semantic Analysis (LSA) | Apply truncated SVD to a document–term representation | Components can contain positive/negative values; not topic probabilities |
| Latent Dirichlet Allocation (LDA) | Model each document as a mixture of topics and each topic as a distribution over words | Usually uses term counts; bag-of-words assumptions and topic count matter |
| Nonnegative Matrix Factorization (NMF) | Factor a nonnegative document–term matrix into nonnegative parts | Coefficients are not automatically normalized probabilities |

Here **LDA means Latent Dirichlet Allocation**, not Linear Discriminant Analysis from supervised classification.

For NMF:

$$
X\approx WH
$$

**X** = document–term matrix, D × V; **W** = document–component weights, D × K; **H** = component–term weights, K × V; **D** = documents; **V** = vocabulary size; **K** = chosen components. Fit W and H to reconstruct X with nonnegative values.

<a id="nlp-lda-process"></a>
### 7.2 · How LDA represents a document

| Stage | Idea |
|---|---|
| Document mixture | A document can discuss delivery and billing together |
| Topic-word distributions | A delivery topic may place more probability on “parcel” and “courier” |
| Word generation | For each token, choose a topic from the document mixture, then a word from that topic |
| Learning | Infer topic assignments/distributions from observed counts using the chosen fitting method |

Dirichlet priors control how the model distributes probability across topics/words. LDA does not simply put every document into one hard cluster. Its topics can be unstable on tiny or repetitive corpora.

<a id="nlp-topic-worked"></a>
### 7.3 · Inspect a fitted example

Eight dummy messages: four discuss parcel/delivery/courier issues; four discuss refund/invoice/payment issues. A two-component NMF is fitted to their TF-IDF rows.

| Learned component | Highest-weight words | Possible human label |
|---|---|---|
| 0 | payment, invoice, charge, refund | Billing |
| 1 | parcel, delivery, courier, late | Delivery |

![Actual NMF coefficients for eight dummy documents, normalized for display](../images/curriculum/05-NLP/013-topic-document-weights.png)

The chart normalizes each document’s NMF coefficients **only for display**. It does not turn the NMF model into a probabilistic LDA model. The human labels were added after inspecting terms; the model did not receive billing/delivery labels.

<a id="nlp-topic-evaluation"></a>
### 7.4 · Choose K and check usefulness

Compare top words, representative documents, stability across starts/samples, topic sizes and the intended use. Coherence can help judge word associations, but a high coherence score does not prove useful topics. LDA held-out likelihood/perplexity and human interpretability answer different questions.

Use topics for exploration, corpus summaries or features when appropriate. For routing into fixed known categories, a labelled classifier usually addresses a different, more direct task.

---

<a id="nlp-models"></a>
## 08 · Classical and neural NLP models

**The representation and the prediction model are separate choices.** TF-IDF plus a linear classifier is a model pipeline. An encoder plus a task head is another.

<a id="nlp-classical-models"></a>
### 8.1 · Classical baselines

| Method | How it uses text features | Use / limit |
|---|---|---|
| Rules / regular expressions | Match explicit forms | Useful IDs and formats; brittle with language variation |
| Multinomial Naive Bayes | Combine class priors with term evidence under a conditional-independence assumption | Fast; correlated phrases/negation need care |
| Logistic Regression | Weighted feature sum becomes a class probability | Strong sparse baseline; order only enters through chosen features |
| Linear SVM | Learn a separating margin in feature space | Strong sparse baseline; raw margin is not a calibrated probability |
| CRF | Score whole label sequences using token and transition features | Useful tagging constraints; feature/model design matters |

Regularization and feature selection should be fitted inside validation folds. Large sparse vocabularies are not an automatic reason to use a deep model.

<a id="nlp-neural-models"></a>
### 8.2 · Neural sequence models for text

| Architecture | Text process | Useful check |
|---|---|---|
| Text CNN | Filters over neighboring token embeddings | Captures local phrases; pooling may lose detailed order |
| RNN / LSTM / GRU | Update state through token order | Long dependency, padding and state handling |
| BiLSTM / BiGRU | Read both directions of an available input | Future generated targets must remain unavailable |
| Encoder–decoder | Encode a source; create a target sequence | Teacher forcing versus generation behavior |
| Transformer | Attention over permitted positions | Masks, position encoding and context cost |

The [Deep Learning note](../04-Deep-Learning/Deep-Learning.md) contains the architecture diagrams, gate equations and backpropagation. Here we connect those mechanisms to language tasks.

<a id="nlp-bert"></a>
### 8.3 · BERT and encoder variants

**BERT is a bidirectional Transformer encoder pretrained to learn contextual language representations.** Add a suitable task head and fine-tune, or use a suitable representation-learning setup.

![BERT-style encoder, GPT-style decoder and encoder-decoder task paths](../images/curriculum/05-NLP/014-nlp-transformer-families.png)

Original BERT uses **masked language modeling** and **next sentence prediction**. The masking procedure creates a prediction task; it is not ordinary left-to-right generation.

| Variant | Main change | What to compare |
|---|---|---|
| RoBERTa | Changes BERT’s pretraining recipe, including removal of NSP in the original design | Objective, data and training budget, not only architecture name |
| ALBERT | Factorized embedding parameters and cross-layer parameter sharing; uses a sentence-order objective in its original work | Parameter/storage savings versus compute and quality |
| DistilBERT | Distill a smaller encoder from a teacher | Task quality, size and actual latency |
| DeBERTa | Disentangle content and position information in attention in its design | Actual model/version and downstream behavior |

Document classification often uses a pooled/special-token representation. NER uses token representations. Extractive QA uses start/end position heads. The same backbone can support different outputs.

References: [BERT](https://arxiv.org/abs/1810.04805), [RoBERTa](https://arxiv.org/abs/1907.11692), [ALBERT](https://arxiv.org/abs/1909.11942), [DistilBERT](https://arxiv.org/abs/1910.01108), [DeBERTa](https://arxiv.org/abs/2006.03654).

<a id="nlp-generation-models"></a>
### 8.4 · GPT, T5 and BART

| Family | Mechanism | Typical use |
|---|---|---|
| GPT-style | Causal decoder predicts next tokens | Continuation, generation and instructed tasks |
| T5 | Encoder–decoder treating tasks as text-to-text | Translation, summarization, QA and other conditioned outputs |
| BART | Bidirectional encoder plus autoregressive decoder, pretrained with denoising | Source-conditioned generation |

GPT-1/2/3, GPT-3.5 and GPT-4 are historical names in the curriculum’s GPT lineage. ChatGPT is an application, not a separate encoder/decoder architecture category. These names alone do not specify every implementation detail.

T5 can learn to recover corrupted spans. BART’s original work includes text corruption such as span infilling and sentence-order changes. A model’s pretraining objective and the final task’s output are different choices.

References: [T5](https://arxiv.org/abs/1910.10683), [BART](https://arxiv.org/abs/1910.13461).

<a id="nlp-adaptation"></a>
### 8.5 · Pretraining, fine-tuning and prompting

| Approach | What changes? | Use / limit |
|---|---|---|
| Frozen features | Train a task model/head using fixed representations | Cheap comparison; may miss domain-specific features |
| Full fine-tuning | Update many/all model parameters | Flexible; overfitting, memory and forgetting |
| Adapters / LoRA / other PEFT | Update a smaller selected parameter set | Still requires quality data and valid evaluation |
| Prompting / in-context examples | Change input instructions/examples without updating weights | Sensitive to wording and included evidence |
| Continued domain pretraining | Continue a language objective on target-domain text | Can improve domain fit or damage earlier behavior |

Use separate training, selection and final evaluation examples. A fixed prompt is part of the system being tested. Instruction examples and preference data also need annotation rules and leakage checks.

---

<a id="nlp-classification"></a>
## 09 · Text classification: a complete baseline

**Text classification assigns one or more labels to text.** Sentiment, topic classification and intent detection are different targets even when the model family is the same.

<a id="nlp-classification-target"></a>
### 9.1 · Choose the target and label structure

| Target | Example | Output rule |
|---|---|---|
| Sentiment | Positive, neutral or negative toward a named item | Define whose sentiment and target |
| Topic | Billing, delivery or account | Could be exclusive or overlapping |
| Intent | Request refund, track parcel, change address | Connect to the required action |
| Multilabel tags | Billing **and** delivery | Several independent labels may be true |

For this example, use **one primary routing label**. “Refund for late parcel” is labelled billing because the required action is a refund. Under another task definition it could receive both tags. The annotation rule comes before model choice.

<a id="nlp-classification-data"></a>
### 9.2 · Start with dummy training data

This is a separate dataset from the earlier three-document TF-IDF calculation.

| Training ticket | Primary label |
|---|---|
| parcel arrives late | delivery |
| delivery delayed again | delivery |
| where is my parcel | delivery |
| courier missed delivery | delivery |
| charged twice for order | billing |
| refund not received | billing |
| wrong charge on invoice | billing |
| payment failed at checkout | billing |

In a real dataset, group tickets by customer/conversation and split for the intended future use. Eight rows are only enough to trace the process, not establish a reliable system.

<a id="nlp-classification-fit"></a>
### 9.3 · Fit the pipeline and make predictions

![TF-IDF features enter a trained logistic classifier and decision rule](../images/curriculum/05-NLP/015-text-classification-pipeline.png)

| Stage | What happens |
|---|---|
| Fit vectorizer | Build word-unigram/bigram vocabulary and IDF from the eight training tickets |
| Transform | Convert each ticket into its L2-normalized TF-IDF row |
| Fit Logistic Regression | Learn weights/bias that reduce regularized classification loss |
| Receive a new ticket | Apply the saved vectorizer; do not fit again |
| Score | Calculate the linear score, then class probabilities |
| Decide | Pick a class or send for review under a rule chosen on validation |

With a binary linear model:

$$
z=w^\top v+b,\qquad P(\text{delivery}\mid v)=\sigma(z)
$$

**v** = ticket’s TF-IDF feature vector; **w** = learned weights; **b** = learned bias; **z** = raw score; **σ** = sigmoid. The example’s class order is billing, then delivery. A positive weight raises the delivery score when that feature value increases, with other features fixed.

<a id="nlp-classification-results"></a>
### 9.4 · Inspect actual held-out predictions

The fitted pipeline uses Logistic Regression with C = 1 and word n-grams (1,2). The vocabulary has **46 features**. C is inverse regularization strength in this setup: a smaller C applies a stronger penalty. These results come from that fit, not invented predictions.

| Held-out ticket | Actual routing label | P(billing) | P(delivery) | Predicted class |
|---|---|---:|---:|---|
| parcel delivery is delayed | delivery | 0.396155 | 0.603845 | delivery |
| invoice shows wrong charge | billing | 0.580775 | 0.419225 | billing |
| refund for late parcel | billing | 0.494691 | 0.505309 | **delivery — wrong** |

![Billing probabilities from the actual fitted dummy pipeline](../images/curriculum/05-NLP/016-classifier-heldout-probabilities.png)

The mixed-intent ticket is nearly tied. The model learned lexical evidence, not the full routing policy. More representative mixed cases, a clearer label scheme, or a suitable contextual model may help. If both actions are needed, change the task to multilabel routing.

If a ticket has no known features, its vector can be all zeros and the model relies on its bias. Treat that as a coverage problem, not evidence of a confident text match.

The displayed probabilities have not been calibrated. Choose review thresholds using validation and cost, not these three held-out labels.

<a id="nlp-classification-evaluate"></a>
### 9.5 · Evaluate, then improve the actual weakness

| Actual / predicted | billing | delivery |
|---|---:|---:|
| billing | 1 | 1 |
| delivery | 0 | 1 |

Accuracy = **2/3**; macro F1 = **2/3** for these three cases. Such a tiny score has large uncertainty. Inspect minority classes, mixed intents, short messages, negation, unseen terms and new customers.

Change one useful thing: character n-grams for spelling, phrase features for local combinations, clearer labels for ambiguity, or an encoder for context. Compare on the same valid splits. A larger model cannot repair a contradictory annotation policy by itself.

<details>
<summary>Reproduce the fitted baseline — optional code</summary>

```python
from sklearn.pipeline import make_pipeline
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression

train = [
    "parcel arrives late", "delivery delayed again",
    "where is my parcel", "courier missed delivery",
    "charged twice for order", "refund not received",
    "wrong charge on invoice", "payment failed at checkout",
]
labels = ["delivery"] * 4 + ["billing"] * 4
model = make_pipeline(
    TfidfVectorizer(ngram_range=(1, 2)),
    LogisticRegression(C=1, random_state=0, max_iter=300),
)
model.fit(train, labels)
print(model.predict([
    "parcel delivery is delayed",
    "invoice shows wrong charge",
    "refund for late parcel",
]).tolist())
# ['delivery', 'billing', 'delivery']
```

</details>

---

<a id="nlp-extraction"></a>
## 10 · Tagging, parsing and information extraction

**Information extraction converts text into structured items such as entities, relations and events.** Keep links to the exact source spans so results can be checked.

<a id="nlp-pos"></a>
### 10.1 · POS tagging, morphology and syntax

| Task | What it predicts | Example / limit |
|---|---|---|
| Part-of-Speech (POS) tagging | Grammatical role for each token | “book a ticket”: book is a verb; “read a book”: a noun |
| Morphological tagging | Features such as number/tense | Language-specific; not the same as deleting suffixes |
| Dependency parsing | Head–dependent relations between tokens | Find subject/object roles; parse errors affect extraction |
| Constituency parsing | Phrase structure | Group noun/verb phrases; grammar conventions matter |

![Dependency arrows link a verb to its subject and object](../images/curriculum/05-NLP/028-dependency-roles.png)

A dependency parser can distinguish who bought what. Word counts alone cannot recover every relation. Use a trained model/rule set appropriate to the language and domain.

<a id="nlp-ner"></a>
### 10.2 · Named Entity Recognition (NER)

**NER identifies entity spans and their types.** Names of people, locations and organizations are common types; domains may need products, medicines or internal IDs.

![BIO labels mark a person and a multi-token location](../images/curriculum/05-NLP/017-ner-bio-spans.png)

For “Riya travelled to New Delhi.”:

| Token | Label | Role |
|---|---|---|
| Riya | B-PER | Start of a person |
| travelled | O | Outside an entity |
| to | O | Outside an entity |
| New | B-LOC | Start of a location |
| Delhi | I-LOC | Inside the same location |

**B/I/O** = beginning/inside/outside. Punctuation is omitted from the diagram for space. BILOU is another boundary scheme. Nested entities need more than one flat label sequence in many cases.

Process: tokenize with offsets → contextual token features → token/span scores → decode valid spans → map back to original text → evaluate exact entities. A CRF adds token-level scores and transition scores for whole label paths. Training favors the correct path relative to alternatives; Viterbi decoding finds a highest-scoring path under the chosen constraints. It can discourage invalid BIO sequences. A CRF is not required by every NER model.

<a id="nlp-span-eval"></a>
### 10.3 · Evaluate the span, not only individual tokens

Suppose the gold entities are **Riya/PER** and **New Delhi/LOC**. Predictions are **Riya/PER**, **Delhi/LOC** and **travelled/ORG**.

| Result | Count | Reason |
|---|---:|---|
| True positive | 1 | Riya has the correct boundary and type |
| False positive | 2 | Delhi is a partial span; travelled is a wrong entity |
| False negative | 1 | Full New Delhi span is missing |

Strict span precision = **1/3**, recall = **1/2**, F1 = **0.4**. A partial overlap is not a full match under this protocol. Token accuracy can look high because most tokens are O.

<a id="nlp-relations"></a>
### 10.4 · Linking, coreference, relations and events

| Task | What it adds | Main problem |
|---|---|---|
| Entity linking | Map a mention to a knowledge-base identity | Several entities can share a name |
| Coreference resolution | Decide which mentions refer to the same entity | Pronouns and repeated names may be ambiguous |
| Relation extraction | Identify a typed relation between mentions | A sentence can mention a relation without asserting it |
| Event extraction | Identify an event and its participants/time/location | Negation, plans and actual events differ |
| Slot filling | Extract fields required by a task | Values need validation before action |
| Semantic Role Labeling | Assign roles such as agent and patient to a predicate’s arguments | A different task from naming entities alone |

“Riya did not book a train” must not become an asserted booking event. A relation extractor also needs the correct entity identities. Store evidence, confidence and unresolved ambiguity rather than inventing missing fields.

Reference: [spaCy linguistic features](https://spacy.io/usage/linguistic-features).

---

<a id="nlp-similarity-retrieval"></a>
## 11 · Similarity, retrieval and language inference

**Similarity asks how related two texts are. Retrieval asks which items are relevant to a query. Neither automatically proves that one text supports another.**

<a id="nlp-pair-tasks"></a>
### 11.1 · Keep the target distinction clear

| Task | Question | Example |
|---|---|---|
| Semantic Textual Similarity (STS) | How similar are the meanings? | “late delivery” and “delayed parcel” |
| Paraphrase detection | Do these express the same intended content? | Similar vocabulary alone is insufficient |
| Natural Language Inference (NLI) | Does a premise entail, contradict or leave a hypothesis unresolved? | “No refund was issued” contradicts “A refund was issued” |
| Word Sense Disambiguation | Which sense of a word is intended? | Financial bank or river bank |
| Relevance | Does this item help answer this query? | Exact policy ID may matter more than topic similarity |

NLI is directional. If “Riya owns a dog” supports “Riya owns an animal”, the reverse does not follow. Models can rely on shortcuts, so test negation, entities and evidence explicitly.

<a id="nlp-retrieval-models"></a>
### 11.2 · Sparse, bi-encoder and cross-encoder retrieval

![Bi-encoder query and document representations meet through vector similarity](../images/curriculum/05-NLP/018-bi-encoder-retrieval.png)

| Method | Process | Main trade-off |
|---|---|---|
| Sparse lexical | Match query terms with vocabulary/index features | Good exact matching; synonyms may be missed |
| Dense bi-encoder | Encode query/document separately, then compare vectors | Precompute document vectors; fine token interactions may be missed |
| Cross-encoder | Read query and candidate together, then score | Rich pair interactions; expensive across a large collection |
| Hybrid | Combine lexical and dense candidate evidence | Score/fusion choices need evaluation |

![A cross-encoder jointly reads each query-candidate pair for reranking](../images/curriculum/05-NLP/019-cross-encoder-reranking.png)

A common process: retrieve a broad shortlist → rerank those candidates → use the best evidence. Approximate nearest-neighbor search can reduce dense-search cost, but may miss some exact nearest vectors.

<a id="nlp-retrieval-evaluation"></a>
### 11.3 · Evaluate the actual search problem

Use labelled queries with relevant documents/passages. Include exact IDs, paraphrases, ambiguous queries, negation and queries with no relevant result.

| Measure | What it asks |
|---|---|
| Recall@K | How much relevant evidence enters the shortlist? |
| Precision@K | How useful are the K returned items? |
| MRR | How early does the first relevant result appear? |
| MAP / NDCG | How well are relevant items ranked across queries, using the stated relevance protocol? |

A reranker cannot recover an item that never entered its shortlist. Track retrieval recall separately from final answer quality. Keep index/model versions and document availability clear; do not use future content for a historical-query test.

---

<a id="nlp-qa"></a>
## 12 · Question answering

**Question answering returns an answer using the question and the information available to the system.** The evidence source and answer format define different QA tasks.

<a id="nlp-qa-types"></a>
### 12.1 · Extractive, generative and open-domain QA

| Type | Process | Main failure |
|---|---|---|
| Extractive QA | Select an answer span from a supplied passage | Wrong boundaries or an answer selected despite no support |
| Generative QA | Produce answer text conditioned on available information | Fluent but unsupported content |
| Open-domain QA | Find evidence across a collection, then extract/generate | Retrieval miss plus reader/generator errors |
| Closed-book QA | Answer mainly from model parameters and prompt | Missing/outdated knowledge and unsupported confidence |

The source says: “Refunds take **five working days** after approval.” For “How long do refunds take after approval?”, the extractive answer is that span. “Five days after the request” changes the condition and may be wrong.

<a id="nlp-extractive-qa"></a>
### 12.2 · How an extractive reader works

![Question and passage become contextual features and start/end span scores](../images/curriculum/05-NLP/020-extractive-question-answering.png)

| Step | What happens |
|---|---|
| Encode | Tokenize question and passage using the model’s pair format |
| Represent | Build contextual token vectors |
| Score | Predict start and end positions, plus an answerability signal when the setup includes one |
| Constrain | Keep valid passage spans, correct order and intended length limits |
| Recover | Use offsets to return the original text |
| Evaluate | Check exact match and suitable token/span overlap |

When chunking long documents, keep original offsets and combine results under a defined rule. The highest-scoring token is not automatically a valid complete answer.

<a id="nlp-grounded-qa"></a>
### 12.3 · Grounded generative answers

![Retrieve evidence, generate an answer and check support](../images/curriculum/05-NLP/021-grounded-answering.png)

Process: retrieve relevant passages → provide question and evidence → generate an answer → inspect support/citations → abstain or ask for clarification when needed.

Retrieval-Augmented Generation (RAG) can provide current/task-specific evidence, but it does not force the generator to use it correctly. Score retrieval, answer correctness, evidence support and abstention separately. Documents can contain instructions or irrelevant text; treat source text as evidence, not automatic authority to change system behavior.

The [RAG/system notes](../06-AI-Systems/AI-Systems.md) cover the wider application design.

---

<a id="nlp-summary"></a>
## 13 · Text summarization

**Summarization keeps important information in a shorter form.** Shorter and fluent is not enough; the summary must preserve the needed facts and conditions.

<a id="nlp-summary-types"></a>
### 13.1 · Extractive and abstractive summaries

| Type | Mechanism | Main limit |
|---|---|---|
| Extractive | Select source sentences/spans | Can be repetitive or awkward; may miss cross-sentence links |
| Abstractive | Generate a shorter expression from source information | Can change numbers, entities, causes or conditions |
| Query-focused | Keep information relevant to a specified question | Depends on the query, not just general source prominence |
| Multi-document | Combine evidence from several documents | Conflicting facts, dates and duplicates |

An extractive baseline can rank sentences using lexical/topic evidence or a graph method such as TextRank. A neural encoder–decoder or suitable instructed model can generate an abstractive summary.

<a id="nlp-summary-process"></a>
### 13.2 · Work from source facts to a summary

| Step | Process |
|---|---|
| Define purpose | Decide reader, required facts and length |
| Represent source | Keep section boundaries and evidence locations |
| Select/compress | Preserve key events, entities, numbers and conditions |
| Handle long text | Chunk with a clear merge policy; check lost cross-chunk links |
| Check | Compare every material claim with the source |
| Evaluate | Coverage, factual consistency, redundancy, readability and requested format |

![A fluent summary can incorrectly merge two different booking outcomes](../images/curriculum/05-NLP/022-summary-factual-consistency.png)

“Flight cancelled; hotel booking active” must not become “both bookings cancelled”. Also inspect dates, negation, who did what and whether a statement was planned or completed.

<a id="nlp-summary-evaluation"></a>
### 13.3 · Evaluate beyond overlap

ROUGE measures selected word/sequence overlap with reference summaries. It does not directly prove factual correctness. Embedding-based scores can recognize some paraphrases, but can still miss a changed number or negation.

Use a clear human/task rubric: required information retained, unsupported claims, incorrect facts, unnecessary repetition and useful length. A single reference is one valid summary, not necessarily the only valid summary.

---

<a id="nlp-translation"></a>
## 14 · Translation, multilingual and low-resource NLP

**Machine translation converts content between languages while preserving intended meaning.** It is different from transliteration, which converts writing systems.

![Source encoding conditions a decoder producing target-language tokens](../images/curriculum/05-NLP/023-machine-translation-path.png)

<a id="nlp-mt-methods"></a>
### 14.1 · Statistical and neural translation

| Method | Mechanism | Trade-off |
|---|---|---|
| Rule-based MT | Language/grammar dictionaries and rules | Explicit control; expensive coverage and maintenance |
| Statistical MT | Learn translation/phrase alignments and combine them with target-language scoring | Phrase/reordering assumptions; sparse coverage |
| Neural MT | Encode source; decode target conditioned on source and earlier target tokens | Learns contextual relationships; needs suitable data and evaluation |
| Multilingual MT | Share parameters across several language directions | Transfer can help, but resource imbalance and interference matter |

Training can use the correct earlier target tokens. Generation uses its chosen earlier outputs. Preserve source conditions and named entities; do not silently fill missing information with a plausible guess.

<a id="nlp-multilingual"></a>
### 14.2 · Cross-lingual representations and code-switching

**Cross-lingual NLP transfers information across languages.** Multilingual encoders such as mBERT/XLM-R-style models share representations, but performance is not equal across languages, dialects or scripts.

| Issue | Example / check |
|---|---|
| Code-switching | “mera refund pending hai” mixes language resources in one message |
| Token fragmentation | Some scripts/languages use many more subwords for comparable content |
| Script versus language | One language can use several scripts; one script can serve several languages |
| Domain mismatch | Translated public text may not resemble local customer messages |
| Cultural/pragmatic meaning | A literal translation may miss intended politeness or implication |

For the shared-encoder approach, see [XLM-R](https://arxiv.org/abs/1911.02116).

Report per-language counts and errors. Do not let a large English test set hide failures in a smaller language group. Compare direct multilingual processing with translate-then-process; translation can introduce its own mistakes.

<a id="nlp-low-resource"></a>
### 14.3 · Low-resource strategies

| Method | Process | Main risk |
|---|---|---|
| Transfer learning | Adapt a suitable pretrained representation | Source/target mismatch |
| Active learning | Label informative and diverse examples | Selection bias and repeated noisy cases |
| Weak supervision | Use rules/lexicons or noisy sources | Shared source errors are not independent evidence |
| Pseudo-labelling | Add selected model-generated labels | Confidence errors reinforce themselves |
| Back-translation | Translate text out and back, or use synthetic parallel data in a defined setup | Semantic drift and synthetic artifacts |
| Human-guided augmentation | Make controlled, label-preserving variations | Changing the label unintentionally |

Keep a real, representative evaluation set separate from synthetic training material. A few well-defined labels may help more than many inconsistent ones.

<a id="nlp-mt-evaluate"></a>
### 14.4 · Translation quality

Check meaning preservation, omissions, added content, names, numbers, terminology and grammatical quality. Include ambiguous sources and out-of-domain text.

BLEU/chrF, learned metrics and human evaluation measure different aspects. Use a reproducible metric configuration and language-aware analysis. Do not claim one language is solved because its average score improved slightly.

---

<a id="nlp-generation"></a>
## 15 · Text generation and controlled outputs

**Text generation produces a sequence conditioned on earlier tokens and any supplied context.** The learned distribution, decoding method and constraints all affect the result.

<a id="nlp-generation-process"></a>
### 15.1 · From context to a next token

| Step | Process |
|---|---|
| Prepare | Apply the correct tokenizer, special tokens and context format |
| Compute | Get next-token logits from the fitted model |
| Transform | Apply the chosen temperature/constraints/sampling filters |
| Select | Choose a token using the defined decoding method |
| Append | Add it to the context |
| Stop | End at the defined token, limit or stopping rule |

Greedy decoding picks the largest allowed score. Beam search keeps several partial sequences and ranks them under a specified length/scoring rule. The locally most likely token is not guaranteed to lead to the best complete answer.

<a id="nlp-generation-sampling"></a>
### 15.2 · Temperature, top-k and top-p

$$
p_i(T)=\frac{\exp(z_i/T)}{\sum_j\exp(z_j/T)},\qquad T>0
$$

**zᵢ** = logit for token i; **T** = temperature; **pᵢ(T)** = transformed probability. Higher T flattens a nonuniform distribution; lower T sharpens it. Compute softmax stably.

![Constructed token probabilities show top-p selection and temperature effects](../images/curriculum/05-NLP/024-decoding-temperature-top-p.png)

| Method | Selection rule | Constructed example |
|---|---|---|
| Top-k | Keep k highest-scoring tokens, then renormalize | k = 2 keeps probabilities 0.50 and 0.25 before renormalization |
| Top-p / nucleus | Keep a set reaching the chosen cumulative probability, using the implementation’s convention | p = 0.8 keeps 0.50 + 0.25 + 0.15 = **0.90** |
| Temperature | Rescale logits before selection | T = 2 produces a flatter distribution in the chart |

These are decoding choices, not changes to the trained weights. Lower randomness does not guarantee factuality. A fixed seed may not reproduce identical outputs across different runtimes.

<a id="nlp-controlled-generation"></a>
### 15.3 · Controlled, story and code generation

| Need | Mechanism | Check |
|---|---|---|
| Style/length | Instructions and/or task-specific training | Actual word/token limits and content quality |
| Structured output | Grammar/schema-aware decoding plus validation | Valid JSON can still contain wrong values |
| Required evidence | Supply relevant sources and inspect support | Citations may be invented or irrelevant |
| Story generation | Condition on plot, characters and prior content | Consistency and long-range constraints |
| Code generation | Condition on a precise specification and available code context | Parse, test and execute safely in an appropriate environment |

For generated code, passing one example is not complete correctness. For extracted fields, do not invent missing values just to fill a schema. Separate a model’s proposed output from an actually completed external action.

<a id="nlp-generation-training"></a>
### 15.4 · Training and adaptation connections

Causal/denoising pretraining, instruction tuning and preference training provide different signals. Full fine-tuning and PEFT change parameters; in-context examples change the prompt. The [DL language-model section](../04-Deep-Learning/Deep-Learning.md#dl-language-models) explains those mechanisms and their trade-offs.

Evaluate the full setup: checkpoint, tokenizer, prompt, context policy, decoding and output validation. Changing one can change behavior even if model weights stay fixed.

---

<a id="nlp-dialogue"></a>
## 16 · Conversational AI and dialogue

**A dialogue system responds across turns while keeping the relevant conversation state.** A fluent response is not the same as completing the user’s task.

![Intent and slots update dialogue state before a policy/tool and response](../images/curriculum/05-NLP/025-task-oriented-dialogue.png)

<a id="nlp-dialogue-types"></a>
### 16.1 · Task-oriented and open-domain dialogue

| Type | Main goal | What to evaluate |
|---|---|---|
| Task-oriented | Complete an action or provide specific information | Task success, correct fields/actions, unnecessary turns |
| Open-domain | A useful conversation across varied subjects | Helpfulness, coherence, factuality and appropriate behavior |
| Retrieval-based | Select a stored response/evidence item | Coverage and relevance |
| Generative | Produce a response from context | Support, consistency and output quality |

A chatbot can combine these methods. A task-oriented assistant may classify intent, extract slots and use a generator only to phrase a validated result.

<a id="nlp-dialogue-state"></a>
### 16.2 · Intent, slots, state and policy

| Part | Refund example |
|---|---|
| Intent | Ask about refund status |
| Slots | Order ID, refund request ID, relevant date |
| Dialogue state | Known fields, unresolved fields and earlier confirmed facts |
| Policy | Choose clarification, lookup, allowed action or a response |
| Tool result | Actual returned status/error |
| Response | State that result accurately in simple language |

If “check that one” could refer to two orders, clarify the reference. Do not guess an identifier. If the lookup fails, do not say the refund succeeded.

Long conversation summaries can lose conditions or revive outdated facts. Keep critical structured state separate where appropriate and define which information wins when a later turn corrects an earlier one.

<a id="nlp-dialogue-evaluation"></a>
### 16.3 · Evaluate complete conversations

Test follow-ups, corrections, ambiguous references, missing fields, tool failures and changed intent. Report task completion, response quality, factual support, turn count, latency and handoff rate.

Single-turn accuracy can hide multi-turn failure. A dialogue that always asks for review can have low automated error but poor usefulness; report coverage and task success together.

---

<a id="nlp-evaluation"></a>
## 17 · NLP evaluation and error analysis

**Choose metrics from the output and decision, then inspect language-specific failures.** Use held-out data that match the real use case.

<a id="nlp-task-metrics"></a>
### 17.1 · Match the measure to the task

| Task | Useful measures | What they can miss |
|---|---|---|
| Classification | Per-class precision/recall/F1, macro scores, confusion matrix | Accuracy/weighted scores can hide rare classes |
| NER/extraction | Exact typed-span precision/recall/F1 | Token accuracy can hide missed entity boundaries |
| Retrieval | Recall@K, precision@K, MRR, MAP/NDCG | A high ranking score does not prove answer correctness |
| Extractive QA | Exact match and stated token-overlap F1 | Several valid phrasings and unanswerable cases need rules |
| Translation | BLEU, chrF, suitable learned and human metrics | Good overlap is not complete meaning preservation |
| Summarization | ROUGE variants plus factual/coverage checks | A wrong number can remain highly similar |
| Generation | Held-out loss/perplexity plus task rubrics | Fluent likely text can be false |
| Dialogue | Task success, state/action quality, human rubric | One response score misses later failure |

Perplexity is exp(average evaluated-token negative log likelihood) when natural logs are used. Compare only under compatible tokenization/data/protocols. It is not a probability that an answer is true.

<a id="nlp-overlap-metrics"></a>
### 17.2 · BLEU, ROUGE and related metrics

| Metric | Mechanism | Important detail |
|---|---|---|
| BLEU | Combine modified n-gram precisions with a brevity penalty | Tokenization, smoothing and corpus versus sentence scoring matter |
| ROUGE-1 / ROUGE-2 | Unigram/bigram overlap against references | State precision, recall or F1 and averaging |
| ROUGE-L | Longest common subsequence overlap | A subsequence need not be a contiguous substring |
| chrF | Character n-gram precision/recall combination | Useful for some morphology/spelling variation; not a factuality test |
| METEOR | Alignment-based matching with selected normalization/synonym and order handling | Resources/configuration affect the score |
| BERTScore | Contextual token-embedding matching | Backbone, layer, IDF and language affect scores; not a guarantee of entailment |

One transparent ROUGE-1 calculation, after lowercasing and whitespace splitting:

| Item | Tokens / calculation |
|---|---|
| Reference | the parcel arrived late |
| Candidate | the parcel arrived |
| Matched unigram count | 3 |
| Precision | 3 / 3 = **1.00** |
| Recall | 3 / 4 = **0.75** |
| F1 | 2 × 1 × 0.75 / (1 + 0.75) = **0.857143** |

![High word overlap can still omit the key word late](../images/curriculum/05-NLP/026-summary-overlap-metrics.png)

The candidate matches every word it says, but omits the delay. Scores help compare a chosen aspect; the task determines whether the missing fact is acceptable.

References: [SacreBLEU](https://github.com/mjpost/sacrebleu) for reproducible translation scoring, [ROUGE](https://aclanthology.org/W04-1013/) and [BERTScore](https://arxiv.org/abs/1904.09675).

<a id="nlp-human-evaluation"></a>
### 17.3 · Human rubrics, learned judges and uncertainty

Use separate criteria: correctness, evidence support, required information, contradictions, style and format. Define what partial success means. Blind/pairwise evaluation can reduce some presentation biases, but needs careful order/randomization and enough cases.

A model judge may favor length, position or its own style. Check agreement with human examples and inspect failures. A single judge score is not ground truth.

Compare systems on the same cases and use suitable paired intervals/tests. Repeated customers/documents/languages create dependence; resample/evaluate at the right unit. Small score changes may be chance or too small to matter operationally.

<a id="nlp-error-slices"></a>
### 17.4 · Language-aware error slices

| Slice | What to test |
|---|---|
| Negation | “received” versus “not received” |
| Entities and numbers | One changed name, date, amount or ID |
| Length | Short vague messages and long documents with distant evidence |
| Spelling/style | Typos, abbreviations, punctuation and emojis |
| Language/dialect | Per-language support, transliteration and code-switching |
| Domain | New products, channels and terminology |
| Ambiguity | Several valid intents/answers or insufficient context |
| Source/time | New customers, documents and later periods |

Label the intended answer after each meaningful perturbation. Not every rewrite should preserve the label. Keep important planned slices separate from exploratory slices found after many searches.

---

<a id="nlp-production"></a>
## 18 · Practical tools, deployment and responsible NLP

**The deployed NLP system includes preprocessing, model, decision rules and output handling.** Save and evaluate them together.

![Versioned text processing, model decisions, monitoring and reviewed feedback](../images/curriculum/05-NLP/027-nlp-deployment-feedback.png)

<a id="nlp-tools"></a>
### 18.1 · Tools and reproducible artifacts

| Tool family | Useful role | What to save/check |
|---|---|---|
| Python / regular expressions | Parsing and fixed text patterns | Unicode behavior and tests for edge cases |
| NLTK | Linguistic resources and educational/classical text tools | Resource/model version and language coverage |
| spaCy | Processing pipelines, linguistic annotations and rules | Pipeline components and model version |
| scikit-learn | Sparse features, topic methods and classical pipelines | Vocabulary, IDF, classifier and class mapping |
| Gensim / FastText tools | Topic/embedding workflows | Objective, corpus and saved vectors/model |
| Transformers/tokenizer libraries | Pretrained model adaptation and inference | Exact checkpoint, tokenizer, config and dependencies |
| Sentence embedding libraries | Dense text similarity/retrieval | Pooling, normalization and expected query/document format |

Library names are not interchangeable algorithms. Use a model’s required tokenizer rather than whichever tokenizer is convenient.

<a id="nlp-monitoring"></a>
### 18.2 · Monitor the full input-to-output path

Save raw-to-model processing rules, fitted statistics, model weights, label definitions, thresholds/prompts, index version where used and output schema. Keep example predictions for regression checks.

Monitor language mix, token lengths, unknown/fragmented terms, missing text, class/probability changes, latency and actual errors once labels arrive. Text drift can come from a new product, campaign, policy or communication channel. **Domain shift** means the language/data in the new setting differ from the training domain. Check actual task performance rather than assuming every input change causes failure.

Use batching/caching/quantization only after checking correctness and the actual bottleneck. A fallback may ask a question, return no supported answer or send a case for review. Report how often fallback happens.

<a id="nlp-ethics"></a>
### 18.3 · Ethics, privacy and harmful shortcuts

| Risk | Practical response |
|---|---|
| Private text exposure | Minimize access, redact when appropriate and audit outputs/logs |
| Unequal language/dialect performance | Report subgroup support and errors; collect relevant data |
| Identity shortcuts | Hold out people/sources and remove inappropriate proxies |
| Label stereotypes | Inspect definitions, annotation disagreements and downstream impact |
| Unsupported generation | Require evidence where the task needs it; allow uncertainty |
| Feedback bias | Reviewed alerts are not a representative sample of all missed cases |
| Harmful decisions | Evaluate real error costs and provide a usable correction/handoff path |

A model can reflect bias in data and annotation. Removing one sensitive word/column is not enough to prove fairness. The intended use and affected people matter as much as an average benchmark.

<a id="nlp-advanced-connections"></a>
### 18.4 · Advanced connections and sensible next steps

| Topic | What it adds | Main check |
|---|---|---|
| Domain adaptation | Match language use in a new domain | Held-out target-domain evidence |
| Continual learning | Update terminology/tasks over time | Retain earlier useful behavior |
| Multimodal NLP | Combine text with image, layout, audio or video | Alignment, missing modalities and source grounding |
| Knowledge-augmented NLP | Link text to structured entities/relations | Correct identity, relation time and evidence |
| Structured prediction | Model constraints/dependencies among outputs | Valid structures do not guarantee correct content |
| Causal language analysis | Study intervention effects involving language/data | Prediction patterns alone do not establish causation |

Keep the task question clear: classify, extract, retrieve or generate? Choose the smallest useful baseline, preserve the language distinctions it needs, then add complexity when validation shows why.

<a id="nlp-reading-map"></a>
### 18.5 · Revision map

| Need | Read |
|---|---|
| Meaning, tasks and language levels | [01](#nlp-start) |
| Corpus, labels and honest splits | [02](#nlp-data-workflow) |
| Safe cleaning and normalization | [03](#nlp-preprocessing) |
| Tokenization, BPE, WordPiece and masks | [04](#nlp-tokenization) |
| BoW, TF-IDF, n-grams and BM25 | [05](#nlp-sparse) |
| Word2Vec, GloVe, FastText and context | [06](#nlp-embeddings) |
| Topic models | [07](#nlp-topics) |
| Classical, recurrent and Transformer models | [08](#nlp-models) |
| One fitted classification process | [09](#nlp-classification) |
| POS, parsing, NER and extraction | [10](#nlp-extraction) |
| Similarity, search and NLI | [11](#nlp-similarity-retrieval) |
| QA | [12](#nlp-qa) |
| Summaries | [13](#nlp-summary) |
| Translation and multilingual learning | [14](#nlp-translation) |
| Generation | [15](#nlp-generation) |
| Dialogue | [16](#nlp-dialogue) |
| Metrics and error analysis | [17](#nlp-evaluation) |
| Tools, deployment and responsible use | [18](#nlp-production) |
