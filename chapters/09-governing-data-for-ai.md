---
chapter_id: governing-data-for-ai
---

# Governing data for AI

By the end of this chapter you can build the data an AI assistant learns from under the same rules as every other read of your platform. You'll admit only records whose authors agreed to that use, replace their personal data with pseudonyms and measure what the detector missed, remove duplicates found with MinHash, keep the source of every record with it, and have the pipeline write and check a dataset card on every run. You'll also be able to quote what the EU AI Act says about training data.

The platform, the online learning platform this book follows, wants a course assistant that answers from what learners write in their reviews. It plans to ground the assistant on that text first, and later to fine-tune it on the same text. `review_corpus`, one of the four SQL pipelines that [chapter 4](#lineage-from-pipelines) captures lineage from, copies every row of `learning.reviews` into `ai.review_corpus`, with each review's course and rating. [Chapter 2](#a-catalog-you-can-test) found that `ai.review_corpus` has no owner and no classification, and the copy has four more problems. It holds every review, whether or not its author agreed to their text training an AI. Its text holds names and emails, which [chapter 3](#finding-personal-data) found in reviews. Most of its reviews repeat each other. And nothing in it says where a record came from, so nobody can show that a review was allowed in, or find it again when its author changes their mind.

This chapter rebuilds the job with the book's shared module for AI data, `lib.ai_data`, and the assistant learns only from that governed build: `pipelines/review_corpus.sql` stays as [chapter 4](#lineage-from-pipelines)'s ungoverned copy, so [CI](#run-every-rule-as-one-job) keeps checking its lineage. The module runs the pipeline's own SQL through the enforcement layer that [chapter 6](#enforcing-policies-on-queries) built, replaces the personal data left in the text, removes duplicates, and writes the corpus, its lineage and its dataset card. Its settings are in `governance/ai_data.toml`, reviewed like a policy, and so are the answers the code needs to legal questions, each a placeholder that the platform's legal team replaces with its answer and reason.

## Admit only reviews whose authors consented {#admit-consented-reviews}

On the platform, consent to one use doesn't cover another, because the question a learner answers names the use. Article 5(1)(b) of the EU's General Data Protection Regulation (GDPR) says that personal data shall be "collected for specified, explicit and legitimate purposes and not further processed in a manner that is incompatible with those purposes" ([GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj)). The code reads the recorded answer to whether training an AI is covered from `[legal.consent]` in `governance/ai_data.toml`, and decides consent per record when the corpus is built, not from the account's sign-up and not once for the whole table.

`crm.learners.ai_training_consent` records whether a learner agreed to their text training the platform's AI. [Chapter 5](#narrow-by-attribute) made it an attribute the access policy reads, so a read of `learning.reviews` for the purpose `ai-training` keeps only the reviews whose author's answer is true, with contact details removed. `lib.ai_data.read` runs the `SELECT` of `pipelines/review_corpus.sql` through [the enforcement layer](#enforcing-policies-on-queries) as `analyst-1`, the data-science principal, stating the purpose. `lib.ai_data.build` refuses to run unless the layer filters on the column the consent answer names. Compare three builds: the plain pipeline, `pipelines/review_corpus.sql` run as written; the governed read; and a consent filter written by hand.

[Example: corpus-consent-filter](../examples/corpus-consent-filter.py)

Copied as written, the plain pipeline would put {{out:corpus-consent-filter:plain pipeline, labelled EMAIL_ADDRESS values}} labelled emails and {{out:corpus-consent-filter:plain pipeline, labelled PERSON values}} labelled names into the corpus, from {{out:corpus-consent-filter:reviews the plain pipeline copies}} reviews.

The governed read keeps {{out:corpus-consent-filter:reviews the governed build reads, as analyst-1 for ai-training}} reviews, the ones whose authors said yes. Without a purpose, the same principal gets {{out:corpus-consent-filter:reviews read without the purpose}} reviews, {{out:corpus-consent-filter:of them, with their text}} of them with their text, so a job that forgets to state its purpose gets nothing it could train on.

Notice that the filter written by hand looks like respect for consent, which is why it's the one to recognize: it leaves out the learners who said no. It keeps {{out:corpus-consent-filter:reviews a filter on refusals keeps}} reviews, and {{out:corpus-consent-filter:of them, by learners never asked}} of them, {{out:corpus-consent-filter:share by learners never asked}}, are by learners who were never asked. The README of the platform's generated data says consent is unknown for sign-ups before Jun 1, 2025, and every learner with no answer signed up from {{out:corpus-consent-filter:learners never asked signed up}}. An unknown answer isn't a yes. A corpus built with that filter would be mostly text that no consent covers, and nothing about it would look wrong: no error, a plausible row count, and a condition on the consent column that a reviewer would read as correct. The enforcement layer's filter tests `IS TRUE`, so an unknown answer counts as no, which [chapter 6](#build-row-filters-from-data) built for exactly this case.

On the platform, every review was written under one set of terms, so the card states one licence, read from `[legal.licence]`. A corpus that mixes sources, such as reviews and forum posts, needs a licence per record too, which is one reason [every record keeps its source table](#carry-provenance).

**Working rule:** Decide consent per record, when the corpus is built, from the answer your legal team says covers the use, and admit only records whose answer is yes: never filter out the refusals and keep the rest. Build the corpus through the enforcement layer with its purpose stated, and have the build check that the layer filters on that answer. Keep the legal team's answers, with their reasons, in a reviewed file the code reads, and carry licences per record when a source mixes them.

## Replace personal data in the text, then measure what's left {#replace-personal-data}

Consent decides whose text may enter the corpus. It doesn't make the text free of personal data: a review names its instructor, or gives its author's email for questions. Before such text trains or grounds a model, the corpus job detects the personal data in it, replaces each value, and measures what's left, because a detector's output lists what it found and never what it missed. [The truth](#measure-against-labelled-spans), chapter 3's labelled spans, marks every piece of personal data the generator placed in the reviews. `lib.ai_data.left` counts how many labelled values are still in the text after a step, matching by value, since every replacement moves the offsets after it.

The reviews arrive from the enforcement layer with its `redact_contacts` mask applied, which replaces emails and phone numbers with `[email]` and `[phone]` ([chapter 6](#write-masks-as-sql)). [Chapter 3](#tune-the-recognizers)'s detector, `lib.pii.platform_detector`, runs Presidio's pattern recognizers with no language model, and no pattern finds a name.

A name that's already on record can be searched for directly. A deny list is a list of values that a system must catch or refuse. In detecting personal data, it's a list of known words, such as staff names, that the detector flags wherever they appear. `lib.ai_data.detector` adds one to Presidio's recognizers, of the names the platform knows: every word of every instructor's name, which Presidio escapes and matches as a whole word, ignoring case unless told otherwise ([Presidio's pattern recognizer](https://github.com/data-privacy-stack/presidio/blob/2.2.364/presidio-analyzer/presidio_analyzer/pattern_recognizer.py)). The list comes from `crm.instructors`, which `analyst-1` may not read. So the platform team's own job, named in `[names]` in `governance/ai_data.toml`, builds it with the platform's own access, as the enforcement layer reads `crm.learners` for consent, and hands the corpus job the list, never the table. The card records which job built it and how many words it holds. `lib.ai_data.known_names` stands for that job. Each value found becomes a keyed pseudonym, which [the next section](#consistent-pseudonyms) builds. Measure each step on the reviews the corpus reads, then try a longer list, with every learner's name in it too:

[Example: corpus-personal-data-left](../examples/corpus-personal-data-left.py)

The enforcement layer's mask leaves {{out:corpus-personal-data-left:masked by the enforcement layer, EMAIL_ADDRESS left}} emails and {{out:corpus-personal-data-left:masked by the enforcement layer, PERSON left}} names, and the pattern recognizers leave {{out:corpus-personal-data-left:then the pattern recognizers, PERSON left}} names, since no pattern finds a name.

Only the instructors' list removes names. With its names added, the detector leaves {{out:corpus-personal-data-left:then the instructors' names, PERSON left}} names and makes no false positives, although its list holds short words that ordinary text could contain: `{{out:corpus-personal-data-left:words in the list of 3 characters or fewer}}`.

The longer list, with every learner's name in it too, makes {{out:corpus-personal-data-left:false positives, with learners' names}} false positives. The most common, `{{out:corpus-personal-data-left:most common false positives}}`, are surnames that are also English words, and the list turns `Some videos are out of date.` into `{{out:corpus-personal-data-left:a review after}}` in the corpus.

Matching case avoids both. Matched only as written, the longer list makes no false positives and leaves no names, because every name in these reviews is capitalized. On real text it would miss the names typed in lowercase that [chapter 3 found in tickets](#where-patterns-fail). The platform keeps the instructors' list, matched in any case: instructors are the people reviews talk about, and the corpus job then holds their names instead of every learner's.

The list's result holds for this data only. The labelled spans are generated, and the generated reviews name only instructors, so they can't contain the case a list of instructors misses, such as a classmate's name. For names nobody listed, the detector to try is a named-entity model. [Chapter 3](#compare-a-named-entity-model) compared one, OpenAI's Privacy Filter, from a recording of its detections, scored against the labelled spans with `lib.pii.score`. Score it the same way, on the reviews the corpus reads:

[Example: privacy-filter-on-the-corpus](../examples/privacy-filter-on-the-corpus.py)

On these reviews the model can't replace the list, and this data can't show what it adds, since every name in it is on the list. It finds {{out:privacy-filter-on-the-corpus:names the model finds, exactly}} of the {{out:privacy-filter-on-the-corpus:labelled names}} labelled names exactly and misses {{out:privacy-filter-on-the-corpus:names the model misses}}, most often `{{out:privacy-filter-on-the-corpus:names it misses most often}}`, where the list misses none.

Of its {{out:privacy-filter-on-the-corpus:the model's detections}} detections, {{out:privacy-filter-on-the-corpus:of them, overlapping no labelled span of their type}} overlap no labelled span of their type. Where text names people no list holds, run both, measured this way first.

The text that comes out can still identify people. A detector misses spans, the text can identify someone without a name, and each record keeps a review ID that leads back to its author through `learning.reviews`. The GDPR's Recital 26 says: "Personal data which have undergone pseudonymisation, which could be attributed to a natural person by the use of additional information should be considered to be information on an identifiable natural person" ([GDPR, Recital 26](https://eur-lex.europa.eu/eli/reg/2016/679/oj)). So we call the corpus pseudonymized, never anonymized.

**Working rule:** Detect personal data in corpus text after the enforcement layer's masks, add the identifiers your platform holds about the people the text is about, and measure what's left against labelled data, by value, after every change to the detector. Prefer a short list of the names your text is about to every name you hold, since a long list matches ordinary words. Have a job that may read the names build the list, and record which list each corpus used. Measure a named-entity model the same way before you rely on it for names no list holds. Keep the list out of the corpus, and call the result pseudonymized.

## Keep pseudonyms consistent with a keyed hash {#consistent-pseudonyms}

A detected name can be replaced by a placeholder, `<PERSON>`, or by a pseudonym. A pseudonym, in data protection, is a stand-in for a name or another identifier, often the same one each time so that records can be matched. It hides who is meant only while nothing else, such as a lookup table or another column, gives them away. The platform's reviews name an instructor by first name only, and no two instructors share a first name, so here each pseudonym stands for one person, and two reviews that praise the same instructor still say so.

Presidio's anonymizer has a `hash` operator, and since version 2.2.361 it salts each hash at random by default, for security ([Presidio anonymizer](https://presidio.dataprivacystack.org/anonymizer/)). A random salt makes each hash unlinkable to the next, and so useless as a pseudonym. To get the same hash for the same value, the docs say you "**must** explicitly provide a `salt` parameter", at least 128 bits (16 bytes) long.

The corpus job uses its own keyed hash instead, through Presidio's `custom` operator, which takes a lambda that must return a string. A keyed pseudonym is a code that replaces an identifier such as a name or a user ID, computed by hashing the identifier with a secret key. Under one key, the same identifier always gets the same code, but nobody without the key can recompute it from a guess. `lib.ai_data.pseudonym` makes the corpus's pseudonyms: it computes an HMAC with SHA-256 of the entity type and the case-folded value, under a key only the corpus job holds, and keeps eight hexadecimal digits.

HMAC is a way of combining a secret key with a hash function to make a short code for a message. Only someone with the key can make or check the code, so it can show that a message is genuine and unchanged, or serve as a pseudonym that nobody else can compute. RFC 2104 describes it, and one of its stated goals is "To have a well understood cryptographic analysis of the strength of the authentication mechanism based on reasonable assumptions on the underlying hash function" ([RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)). Python's standard library has it, as `hmac`, so the job has no reason to key a hash any other way.

Two of the corpus's reviews name the same instructor, and replacing that name both ways shows which way keeps the two linked:

[Example: keyed-pseudonyms](../examples/keyed-pseudonyms.py)

Presidio's `hash` gives the same name a different value in each of the two reviews, and gives one review a different value each time it's hashed. Presidio also refuses a fixed salt that's too short, here 10 bytes, with `{{out:keyed-pseudonyms:a fixed salt of 10 bytes}}`, as the docs say. The keyed hash gives both reviews `{{out:keyed-pseudonyms:keyed pseudonyms}}`, and the name typed in lowercase gets `{{out:keyed-pseudonyms:the name typed in lowercase}}` too.

The enforcement layer's `pseudonymize` mask, run by the layer on the same name, gives `{{out:keyed-pseudonyms:the enforcement layer's pseudonymize mask, on the same name}}`. It's SHA-256 over the layer's key followed by the value, as [chapter 6](#write-masks-as-sql) writes it, not an HMAC, because the layer's masks are SQL and DuckDB {{version:duckdb}} has no HMAC function. The two are different constructions under different keys, so the corpus's pseudonyms can't be joined with the ones the layer shows analysts.

Consistency has two costs. Whoever holds the key and a list of names can compute every pseudonym, as chapter 6 showed for emails, so the key lives in a secret manager, never in the corpus, the repository or a log. Keyed pseudonyms also keep apart reviews that placeholders would merge: {{out:names-and-near-duplicates:keyed pseudonyms, distinct texts}} distinct texts against {{out:names-and-near-duplicates:placeholders, distinct texts}}, which [the next section](#near-duplicates-with-minhash) measures. We recommend keyed pseudonyms where the text's meaning depends on telling people apart, as in a ticket that names an agent and a learner, and placeholders where nothing downstream needs to.

**Working rule:** Make pseudonyms with HMAC under a key only the job holds, and give each corpus or audience whose pseudonyms must not join a key of its own. Never use Presidio's `hash` operator without a salt for pseudonyms, since at its pinned version each hash is random. Pseudonymize a person's ID rather than a word of their name when two people can share one, and use a plain placeholder when nothing downstream needs to tell people apart.

## Find near-duplicates with MinHash {#near-duplicates-with-minhash}

Once its names are [pseudonymized](#consistent-pseudonyms), the corpus's next problem is repetition: templates, copies, a review pasted twice, the same sentence from many people. Repetition is a privacy problem as well as a quality one. Kandpal, Wallace and Raffel found that "a sequence that is present 10 times in the training data is on average generated ~1000 times more often than a sequence that is present only once" ([Kandpal et al., 2022](https://arxiv.org/abs/2202.06539)).

Some of that repetition isn't exact. A near-duplicate is a text or record that's almost the same as another, differing only in small edits such as formatting or a few words. Comparing for identical text misses it, so it's found by scoring similarity and setting a threshold.

The score used here is Broder's, and it starts by cutting each text into small pieces. A shingle is a short run of consecutive words or characters in a text, taken at every position so that neighbouring shingles overlap. Comparing two texts' sets of shingles shows how much of their wording they share.

Resemblance is a measure, from 0 to 1, of how much two documents overlap: the number of different short runs of words or characters (shingles) they share, divided by the number that appear in either. It is used to find near-duplicates. Broder defined it as the Jaccard similarity of two sets of shingles. He showed that sampling the smallest shingles under a random permutation gives an unbiased estimate of it ([Broder, 1997](https://doi.org/10.1109/SEQUEN.1997.666900)). Taking the smallest under each of many permutations gives a signature ([Mining of Massive Datasets, section 3.3](http://infolab.stanford.edu/~ullman/mmds/ch3n.pdf)).

A MinHash signature is a short list of numbers computed from a set, such as all the short runs of characters in a text. The share of positions where two signatures agree estimates how similar the two sets are, without comparing the sets themselves.

`lib.ai_data.deduplicate` removes exact copies first, by SHA-256 of the case-folded text with runs of white space made one. It compares what's left as sets of 5-character shingles with datasketch's `MinHash` and `MinHashLSH`, which returns [candidate pairs](#tune-lsh-then-confirm), and confirms each candidate by its exact Jaccard similarity. The platform counts a confirmed pair at 0.8 or more as near-duplicates, unless it differs only in a name, and of each group of duplicates the record with the lowest review ID stays. The duplicate step runs on the pseudonymized reviews, and each stage reports what it removed:

[Example: corpus-duplicates](../examples/corpus-duplicates.py)

Most of the corpus repeats itself. Of the {{out:corpus-duplicates:reviews read}} reviews read, {{out:corpus-duplicates:share of the reviews read that duplicate another}} repeat another: {{out:corpus-duplicates:exact duplicates removed}} are exact copies, and only {{out:corpus-duplicates:distinct texts}} texts are distinct. That's mostly the generator's doing, since it builds reviews from a handful of fixed sentences, so measure the share on your own text before training on it.

The most repeated text, "{{out:corpus-duplicates:the most repeated text}}", alone appears {{out:corpus-duplicates:its copies}} times.

MinHash then confirms {{out:corpus-duplicates:near-duplicate pairs confirmed}} pairs at 0.8 or more, such as two reviews at a similarity of {{out:corpus-duplicates:its Jaccard similarity}} that differ only in their instructor's pseudonym. Of those pairs, {{out:corpus-duplicates:of them, differing only in a name}} differ only in a name, which the platform keeps apart, so near-duplicates remove {{out:corpus-duplicates:near-duplicates removed}}.

Why pairs that differ only in a name stay apart comes down to what one threshold means at different lengths. Compare the corpus's reviews with the names as written, with keyed pseudonyms and with plain placeholders, then split every pair of distinct texts by whether it differs only in a name:

[Example: names-and-near-duplicates](../examples/names-and-near-duplicates.py)

Which pairs reach 0.8 depends on what stands in for each name. With the names as written, {{out:names-and-near-duplicates:names as written, pairs at 0.8 or more}} pairs reach 0.8, and with keyed pseudonyms {{out:names-and-near-duplicates:keyed pseudonyms, pairs at 0.8 or more}}, since a pseudonym is longer than most first names and so a larger share of a short review. With plain placeholders, the {{out:names-and-near-duplicates:placeholders, distinct texts}} distinct texts hold {{out:names-and-near-duplicates:placeholders, pairs at 0.8 or more}}.

Among the pseudonymized texts, {{out:names-and-near-duplicates:pairs that differ only in a name}} pairs differ only in which pseudonym they hold, at similarities from {{out:names-and-near-duplicates:their Jaccard similarity}}, and the threshold splits them by length alone: those below 0.8 are {{out:names-and-near-duplicates:their length in characters, below 0.8}} characters long, and those at 0.8 or more are {{out:names-and-near-duplicates:their length in characters, at 0.8 or more}} characters long.

So the task, not the threshold, decides whether such reviews are duplicates: for a model that learns how learners describe courses, they are, and for one that learns what learners say about each instructor, they aren't. The platform's assistant answers about each course and its instructor, so `name_only_pairs_are_duplicates = false` in `governance/ai_data.toml`, and `deduplicate` never merges two texts that are the same once their pseudonyms are placeholders. The threshold decides the other pairs. The most similar of those, at {{out:names-and-near-duplicates:the most similar pair that differs in more than a name}}, is a review with and without its sentence about the instructor: two different reviews. The platform keeps 0.8, above that pair with a margin.

Deduplicating on text folds reviews of different courses into one record, under the review ID and course of its first review, so the corpus keeps {{out:corpus-duplicates:records kept}} records, and {{out:corpus-duplicates:records that stand for reviews of several courses}} of them stand for reviews of several courses. For training that's the point, since the model learns from the text. For grounding an answer about one course it costs recall, which [the provenance section](#carry-provenance) takes up.

**Working rule:** Deduplicate training text in two steps, exact copies by a hash of the normalized text and then near-duplicates by MinHash, each confirmed by its exact similarity, and report how much each step removed. Pseudonymize first, so that no name reaches the comparison or the sketches and the comparison can tell which pairs differ only in a name. Keep those pairs apart when the text's meaning depends on whom it names, and compare on placeholders when it doesn't. Choose the threshold by reading the pairs close above and below it in your own text.

## Tune LSH for recall, then confirm every pair {#tune-lsh-then-confirm}

[MinHash signatures](#near-duplicates-with-minhash) make each comparison cheap, and the next step avoids making most of them. Locality-sensitive hashing (LSH) is a way to find similar items without comparing every pair: it uses hash functions that tend to put similar items in the same bucket, so that only items that share a bucket need comparing. It's often used to find near-duplicate documents.

MinHash LSH makes its buckets from the signatures, which it cuts into b bands of r rows. A candidate pair is two items that a fast, approximate method has flagged as possibly similar, so that only such pairs, and not every pair in the collection, go on to an exact comparison. Here two texts become a candidate pair when all the rows of any one band match.

Two similar texts can still miss each other in every band. The chance of a candidate, in locality-sensitive hashing, is the probability that two items are picked for an exact comparison, given how similar they are. A good setting makes it high for similar pairs and low for the rest. Leskovec, Rajaraman and Ullman derive it for a pair with Jaccard similarity s ([Mining of Massive Datasets, chapter 3](http://infolab.stanford.edu/~ullman/mmds/ch3n.pdf)):

P(candidate) = 1 − (1 − sʳ)ᵇ

It's an S-shaped curve: a pair well below the threshold is rarely a candidate, a pair well above it nearly always, and near the threshold it's close to a coin toss.

Where the curve climbs depends on b and r. In locality-sensitive hashing, a fast way to find near-duplicates, the approximate threshold is an estimate of the similarity above which two items are likely to be flagged as a possible match. With each item summarized as b bands of r hash values, it's (1/b)^(1/r). datasketch's documentation warns of both kinds of error: "There will be false positives - sets that do not satisfy your threshold but returned, and false negatives - qualifying sets that are not returned" ([datasketch, MinHash LSH](https://ekzhu.github.io/datasketch/lsh.html)).

With {{out:corpus-duplicates:distinct texts}} distinct texts, the platform can afford to compare every pair exactly, {{out:lsh-misses-near-duplicates:pairs compared exactly}} pairs, and that gives the exact pairs to measure LSH against. LSH sees only similarity, so it must return every pair at 0.8, whatever the name rule then decides. Score LSH against the exact comparison, tuned for 0.8 and tuned lower, each under datasketch's default hashing and under the hashing it used before its 2.0.0 release:

[Example: lsh-misses-near-duplicates](../examples/lsh-misses-near-duplicates.py)

Tuned for 0.8, datasketch's default LSH returns {{out:lsh-misses-near-duplicates:affine32, LSH tuned for 0.8, candidate pairs}} candidate pairs, misses {{out:lsh-misses-near-duplicates:affine32, LSH tuned for 0.8, missed}} of the {{out:lsh-misses-near-duplicates:pairs at a Jaccard similarity of 0.8 or more}} pairs that reach 0.8, and so confirms only {{out:lsh-misses-near-duplicates:affine32, LSH tuned for 0.8, confirmed}} of them.

The formula says why. With the {{out:lsh-misses-near-duplicates:affine32, LSH tuned for 0.8, bands}} bands of {{out:lsh-misses-near-duplicates:affine32, LSH tuned for 0.8, rows per band}} rows datasketch chose, a pair at similarity 0.8 becomes a candidate with a probability of {{out:lsh-misses-near-duplicates:chance of a candidate at similarity 0.8, LSH tuned for 0.8}}, one at 0.9 with {{out:lsh-misses-near-duplicates:chance of a candidate at similarity 0.9, LSH tuned for 0.8}}, and the approximate threshold is {{out:lsh-misses-near-duplicates:the approximate threshold, (1/b)^(1/r)}}, above the threshold asked for.

{{fig:lsh-candidate-chance}} draws both curves: tuned for 0.6, the curve sits further left, reaching {{out:figure-lsh-candidate-chance:tuned for 0.6, chance of a candidate at similarity 0.8}} at 0.8.

![Tuning LSH lower makes a pair at 0.8 a near-certain candidate](../examples/figures/lsh-candidate-chance.svg "The chance a pair becomes a candidate, against its similarity, for LSH tuned for 0.6 and for 0.8")

[Example: figure-lsh-candidate-chance](../examples/figure-lsh-candidate-chance.py)

Under the default scheme, tuned for 0.6, LSH finds every pair and returns {{out:lsh-misses-near-duplicates:affine32, LSH tuned for 0.6, candidate pairs}} candidates. Each candidate costs one exact comparison, against {{out:lsh-misses-near-duplicates:pairs compared exactly}} for comparing every pair, and the exact comparison discards every pair below 0.8. So the platform tunes LSH for 0.6 and confirms at 0.8, both settings in `governance/ai_data.toml`.

datasketch's 2.0.0 release made `affine32` the default permutation scheme of MinHash, and [its release notes](https://github.com/ekzhu/datasketch/releases/tag/v2.0.0) say that hash values differ from earlier versions, so they advise rebuilding persisted sketches and LSH indexes, or passing `MinHash(..., scheme="legacy")`. With the legacy scheme, LSH tuned for 0.8 returns {{out:lsh-misses-near-duplicates:legacy, LSH tuned for 0.8, candidate pairs}} candidates and confirms {{out:lsh-misses-near-duplicates:legacy, LSH tuned for 0.8, confirmed}}, so a count recorded under one scheme isn't reproduced under the other.

Tuned for 0.6, both schemes find all {{out:lsh-misses-near-duplicates:pairs at a Jaccard similarity of 0.8 or more}} pairs. With high recall and an exact check, the result depends on the similarity, not on the hash functions.

datasketch refuses to mix schemes in one index, with `{{out:lsh-misses-near-duplicates:a legacy sketch in an index of affine32 sketches}}`, but it won't stop you comparing old counts with new ones. The book's examples pin datasketch at {{version:datasketch}} and write `scheme = "affine32"` into the settings, so an upgrade can't change a recorded count without a reviewed change.

**Working rule:** Tune LSH below your similarity threshold, so that it misses few pairs, and confirm every candidate by its exact similarity. Measure LSH's misses against an exhaustive comparison on a sample of your corpus whenever its settings, its library or the text change. Pin the MinHash library, write its hashing scheme into your settings, and never compare counts or stored sketches made under different schemes.

## Carry provenance on every record {#carry-provenance}

A record that can't be traced to its source can't be checked, corrected or removed. Provenance is the record of where a piece of data or an answer came from and how it was produced: its source, the steps that made it and when. It lets someone check the result or trace a mistake back. For each record of the corpus, it answers three questions: which table the record came from, which row, and which run of which job put it in the corpus. [Chapter 4](#send-run-events) gives the platform the last part: every run of a job sends OpenLineage events, with a run ID derived from the run's time and the job's name, and column lineage parsed from the job's SQL.

`lib.ai_data.build` writes every record with its provenance beside the review's own columns: `source_table`, `review_id`, `job` and `run_id`. It sends the job's run events with `lib.lineage.record`. One choice there matters: the lineage is parsed from the query as the enforcement layer ran it, with the consent filter and the mask in it, not from the SQL in `pipelines/review_corpus.sql`. Build the corpus, then follow one record back to its run:

[Example: corpus-provenance](../examples/corpus-provenance.py)

Following a record back shows what the lineage has to record. The record "{{out:corpus-provenance:a record's text}}" came from `{{out:corpus-provenance:its source_table}}`, review {{out:corpus-provenance:its review_id}}, written by the job `{{out:corpus-provenance:its job}}`, and its `run_id` is the run of the job's `COMPLETE` event.

That run read `{{out:corpus-provenance:the run's inputs}}`, and its lineage says the rows were filtered by `{{out:corpus-provenance:rows filtered by, as run}}`, the [`INDIRECT` inputs](#add-indirect-inputs) that decide which rows exist, and that `body` is a `{{out:corpus-provenance:body, as run}}` of the review's text.

Parsed from the pipeline's SQL as written, the same job's rows are filtered by {{out:corpus-provenance:rows filtered by, as written}}, and `body` is an `{{out:corpus-provenance:body, as written}}` copy. That would say personal text was copied unchanged, with no consent column involved. The query as run is what happened, so it's what the lineage records.

Provenance makes the corpus checkable after the fact. Joining every record back through `learning.reviews` to its author finds {{out:corpus-provenance:records whose author consented}} records whose author consented, a check the platform can run on any old build against today's answers.

Provenance also lets retrieval respect each reader's permissions. OWASP asks applications built on language models to "Implement fine-grained access controls and permission-aware vector and embedding stores" ([OWASP LLM08:2025](https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/)). The platform answers one person from an index built from this corpus, which keeps each record's `review_id` with its vectors. Before a retrieved record reaches the model, the retrieval layer asks the enforcement layer, as the person being answered, which of those reviews they may read, the way [chapter 6](#query-on-someones-behalf) runs an assistant's queries, and drops the rest. An instructor then gets only records from their own courses. A record that stands for reviews of several courses carries the first review's ID, so the check fails closed: for each of the {{out:corpus-duplicates:records that stand for reviews of several courses}} such records, it may hide a text the person could have read, and never shows one they couldn't.

**Working rule:** Give every record its source table, its row's ID, and the job and run that wrote it, and record the job's lineage from the query as it ran, filters and masks included. Check old builds against today's consent through that provenance. Filter every retrieval by the reader's own decision on each record's source row before a model sees it.

## Generate the dataset card from the run {#generate-the-dataset-card}

A dataset card is a document kept with a dataset that says what's in it, where it came from and what was done to it. It's for whoever trains a model on the data, or audits one. The platform's card has to be checked by code as well as read by people, so it's written in a standard format.

Croissant is a format, published by MLCommons, for describing machine-learning datasets so that software can read the description. It has set fields for what a dataset holds, who made it, its licence and its files. Akhtar and colleagues describe it ([Akhtar et al., 2024](https://arxiv.org/abs/2403.19546)), and its 1.1 specification makes a card checkable: "Croissant datasets must declare that they conform to the versioned schema, e.g. http://mlcommons.org/croissant/1.1", and every dataset must give a description, licence, name, URL, creator and publication date. For provenance, the specification recommends the W3C PROV Ontology (PROV-O) ([Croissant 1.1](https://docs.mlcommons.org/croissant/docs/croissant-spec-1.1.html)). Its responsible-AI vocabulary adds properties such as `rai:dataCollection` and `rai:personalSensitiveInformation` ([Croissant RAI 1.0](https://docs.mlcommons.org/croissant/docs/croissant-rai-spec.html)). A card written by hand describes the data someone meant to build; a card generated by the run describes the data it built.

`lib.ai_data.card` generates the platform's card with mlcroissant {{version:mlcroissant}}, MLCommons' Python library for Croissant. The run supplies the counts, the corpus file's SHA-256, a field for every column, and three PROV-O properties:

- `prov:wasDerivedFrom` is a property in PROV, the W3C's vocabulary for recording where data came from. It links a piece of data to the source it was made from, in a form that software can read. Here it names the tables that the pipeline's own SQL reads, which the values come from.
- `prov:wasInfluencedBy` is a relation in PROV, the W3C's vocabulary for the origins of data, saying that one thing had some effect on another, without saying how. It can mark a source that shaped a result but didn't supply its values. Here it names the table that the enforcement layer's rewrite adds, which only decides which rows exist.
- `prov:wasGeneratedBy` names the run.

mlcroissant writes them through its `extra_properties` argument but adds no `prov` prefix to the card's context, so the module adds it. The creator is the owner of `ai.review_corpus` in `governance/metadata.toml`. The licence, the name, URL, description and use cases come from `governance/ai_data.toml`, and `lib.ai_data.card_problems` is the platform's own check of the result. Generate the card, first with mlcroissant's default `conformsTo`:

[Example: corpus-dataset-card](../examples/corpus-dataset-card.py)

Left to its default, mlcroissant writes `{{out:corpus-dataset-card:conformsTo, mlcroissant's default}}`, although its own `LATEST_VERSION` is 1.1 ([mlcroissant source](https://github.com/mlcommons/croissant/blob/v1.1.1/python/mlcroissant/mlcroissant/_src/core/context.py)), so a card would declare a version it wasn't written for. The platform writes `{{out:corpus-dataset-card:conformsTo, written out}}`.

The card's `datePublished`, `{{out:corpus-dataset-card:datePublished, the run's}}`, is the build's time, because the platform publishes a card only with the build it describes. Its `version`, `{{out:corpus-dataset-card:version, the run's}}`, takes the build's date as its major number. Croissant recommends MAJOR.MINOR.PATCH, where a new major version means "the existing data has been changed (edited, removed or shuffled records across splits)", and any nightly build may remove records.

The card names the sources `{{out:corpus-dataset-card:the sources the card names}}`, the influence `{{out:corpus-dataset-card:the tables that decided which rows, as the card names them}}` and the activity `{{out:corpus-dataset-card:the activity the card names}}`, and lists preprocessing steps with the run's counts.

The warnings mlcroissant reports, {{out:corpus-dataset-card:mlcroissant's warnings}} in all, are about recommended properties, here `citeAs`, not about the problem the platform's check finds: `creator` is missing. `ai.review_corpus` has no owner in the metadata file, the gap [chapter 2](#test-the-catalog-against-the-metadata) found, so the card stays unpublished until the table has an owner. [Chapter 10](#run-every-rule-as-one-job) reports the same gap on every run, as a finding already on main.

mlcroissant can also read a card back, with `mlc.Dataset`, but at {{version:mlcroissant}}, with rdflib {{version:rdflib}} and pandas {{version:pandas}}, reading emits a `DeprecationWarning` from rdflib and a `Pandas4Warning`, and returns text fields as bytes. So the book's examples only write cards, and check them with the platform's own code.

**Working rule:** Generate the card in the run that builds the data, with every count, hash, source and version taken from that run, and write the format's version out. Check the card with your own code for every property the specification requires, since the library's validator doesn't report them all, and don't publish or train on a corpus whose card fails.

## Quote what the EU AI Act says about training data {#what-the-ai-act-says}

The EU's Artificial Intelligence Act, Regulation (EU) 2024/1689, addresses training data in several places. This section quotes two of them, Article 10 and Article 53(1)(d), and we interpret neither.

For high-risk AI systems, Article 10(2) says that training, validation and testing data sets "shall be subject to data governance and management practices", and lists what those practices concern. They include data collection processes and the origin of data, with the original purpose of collecting personal data, and data preparation such as annotation, labelling, cleaning, updating, enrichment and aggregation ([AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)).

Article 10(3) asks for data sets that are "relevant, sufficiently representative, and to the best extent possible, free of errors and complete in view of the intended purpose" ([AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)).

Regulation (EU) 2026/1744, the Digital Omnibus on AI, published Jul 24, 2026, leaves these passages as quoted. It replaces paragraphs 1 and 6 of Article 10, deletes paragraph 5, and inserts an Article 4a, "Processing of special categories of personal data for bias detection and correction". It also sets when Chapter III, Sections 1 to 3, which include Article 10, apply: from 2 December 2027 to high-risk AI systems classified under Article 6(2) and Annex III, and from 2 August 2028 to those classified under Article 6(1) and Annex I ([Regulation (EU) 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744/oj)).

For providers of general-purpose AI models, Article 53(1)(d) requires them to "draw up and make publicly available a sufficiently detailed summary about the content used for training of the general-purpose AI model, according to a template provided by the AI Office." The European Commission published that template as C(2025) 8311 ([Commission template](https://digital-strategy.ec.europa.eu/en/library/explanatory-notice-and-template-public-summary-training-content-general-purpose-ai-models), [PDF](https://ec.europa.eu/newsroom/dae/redirection/document/118480)).

Its [explanatory notice](https://digital-strategy.ec.europa.eu/en/library/explanatory-notice-and-template-public-summary-training-content-general-purpose-ai-models) says that a downstream entity that modifies a model already placed on the Union market can become the provider of the resulting model, under the Commission guidelines on general-purpose AI models that the notice names. In that case the modifying entity reports only the training content used for the modification.
The Act's Annex III is titled "High-risk AI systems referred to in Article 6(2)", and its point 3, "Education and vocational training", includes "(b) AI systems intended to be used to evaluate learning outcomes, including when those outcomes are used to steer the learning process of natural persons in educational and vocational training institutions at all levels" ([AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)). We quote it because the platform is an education platform, and stop there. Whether any system of the platform's is high-risk under Article 6 is another question, and none of this chapter's code depends on the answer.

**Working rule:** Quote the Act as amended, from the Official Journal, with a link and the date you read it, because the Omnibus moved both text and dates. Keep the law out of your pipeline's logic: generate the card's facts from the run, and let the people who answer legal questions decide which passages apply.

## What goes wrong in production {#ai-data-in-production}

A corpus gives no warning. The model trains, the card is published, and the problems surface later, in what the model says or in a request nobody can answer.

### A learner withdraws after the build {#withdrawn-after-the-build}

Like marketing's list in [chapter 7](#consent-at-query-time), a corpus records who had consented on the day it was built. Take the corpus that `lib.ai_data.build` writes in the nightly run of Oct 1, the Oct 1 build, and withdraw the consent of the author of one of its records. Then rebuild the corpus in the same folder the next night, without generating its card again, and check each build against today's consent, as a training run does before it starts:

[Example: consent-withdrawn-after-build](../examples/consent-withdrawn-after-build.py)

The Oct 1 build holds {{out:consent-withdrawn-after-build:Oct 1 build, records from the learner who withdrew}} record by that learner, and the Oct 2 build holds {{out:consent-withdrawn-after-build:Oct 2 build, records from the learner who withdrew}}, so the next corpus leaves the learner out. The two builds are different runs, with their own run IDs. The next training run has to leave the learner out too, and so does the next index.

Checked through provenance against today's answers, the Oct 1 build has {{out:consent-withdrawn-after-build:Oct 1 build, records whose author consents today}} records whose author consents, so a training run that makes the check refuses it. The Oct 2 build passes with {{out:consent-withdrawn-after-build:Oct 2 build, records whose author consents today}}.

What was made from the Oct 1 build before the withdrawal keeps the review: a copy of its file, an index built from it, a model fine-tuned on it. The European Data Protection Board considers that "AI models trained with personal data cannot, in all cases, be considered anonymous" ([EDPB Opinion 28/2024](https://www.edpb.europa.eu/our-work-tools/our-documents/opinion-board-art-64/opinion-282024-certain-data-protection-aspects_en)).

Article 7(3) of the GDPR gives the right to withdraw consent at any time. It says that withdrawing doesn't affect the lawfulness of processing based on consent before the withdrawal, that the person must be told of this right before giving consent, and that withdrawing must be no harder than giving it ([GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj)). [Chapter 7](#consent-at-query-time) quotes the first sentences of the same article and says what a withdrawal changes in the platform's code.

The code's part is to find, through provenance, every build that holds the record, and, by run ID, every model and index made from those builds. It then reads what happens to them from `[legal.withdrawal]` in `governance/ai_data.toml`. The legal team's answer for a model made from the Oct 1 build is `{{out:consent-withdrawn-after-build:a model made from the Oct 1 build, the legal team's answer}}`, a placeholder under which the job lists such models for the legal team and changes nothing. If the answer is that a model must not keep the review, the one way to remove it that we can vouch for is to train the model again on a build without it.

The card failed too, without a sound. Its last preprocessing step still reads "{{out:consent-withdrawn-after-build:the Oct 1 card says}}" The file holds {{out:consent-withdrawn-after-build:records in the corpus file now}} records, and the platform's check finds {{out:consent-withdrawn-after-build:problems with the Oct 1 card, checked against the corpus now}} problems: the missing creator, and a file whose SHA-256 isn't the one the card states. A card that isn't generated again with its data describes another dataset.

**Working rule:** Record which build, by run ID, every model and index was made from. Before every training run, check the build's records against today's consent and the file's hash against its card, and refuse a build that fails either. When a learner withdraws, find the builds that hold their records and the models made from them, and let your legal team's answer in config decide what happens to those.

### Other failures {#other-ai-data-failures}

- **A filter on refusals that keeps the unknowns.** Built with it, the corpus held {{out:corpus-consent-filter:reviews a filter on refusals keeps}} reviews instead of {{out:corpus-consent-filter:reviews the governed build reads, as analyst-1 for ai-training}}, mostly by learners never asked. Notice it by counting the corpus's records per consent answer, through their provenance: any answer but yes is a defect.
- **Personal data a model memorizes from its text.** Carlini and colleagues extracted training text from a language model, including public personal information such as names, phone numbers and email addresses, even though each such sequence appeared in a single document ([Carlini et al., 2021](https://arxiv.org/abs/2012.07805)). The plain pipeline's corpus holds {{out:corpus-consent-filter:plain pipeline, labelled EMAIL_ADDRESS values}} labelled emails, {{out:corpus-consent-filter:plain pipeline, distinct labelled EMAIL_ADDRESS values}} of them distinct and {{out:corpus-consent-filter:of them, written once}} written only once, and duplicates repeat whatever a detector misses in every copy. Measure what's left against labelled samples of your own text, and deduplicate before training.
- **A pseudonym key that leaks.** With the corpus's key and a list of instructors' names, anyone can compute every pseudonym in the corpus. When the key may have leaked, rotate it, rebuild every corpus made with it, and find by run ID the copies and models made from builds under the old key, as for a withdrawal.

## What this chapter decided {#ai-data-decisions}

- **The corpus is built through the enforcement layer,** as `analyst-1` for `ai-training`: only reviews whose author's `ai_training_consent` is true, contacts masked, an unknown consent counted as no.
- **Every legal answer the code needs is a placeholder for the legal team** in `[legal]` in `governance/ai_data.toml`: the consent that admits a record, the card's licence, and what happens to models made before a withdrawal.
- **Personal data is detected after the enforcement layer's masks,** with the pattern recognizers and the platform team's list of instructors' names, and replaced by keyed pseudonyms. Privacy Filter is measured, not added. The corpus is pseudonymized, never anonymized.
- **Pseudonyms are HMAC-SHA256 under the corpus job's own key,** not the enforcement layer's SHA-256 over key and value, and never Presidio's randomly salted `hash`.
- **Duplicates are removed in two steps,** exact copies by SHA-256, then near-duplicates from MinHash LSH tuned for 0.6 and confirmed at a Jaccard similarity of 0.8, never merging texts that differ only in a name. datasketch and its scheme, `affine32`, are pinned.
- **Every record keeps its provenance,** `source_table`, `review_id`, `job` and `run_id`, and a training run checks its build against today's consent first.
- **The dataset card is Croissant 1.1 with RAI 1.0,** generated by the run, checked by the platform's own code, and unpublished until `ai.review_corpus` has an owner.
- **Answers for one person come from an index of the corpus,** filtered by that person's decision on each record's source review.
- **The EU AI Act is quoted as amended and linked, never interpreted.** A corpus is only as clean as what was admitted into it. Each record is decided when the corpus is built, each record keeps its source, so a decision can be traced back to the review it came from, and the card says what was done with the rest.
