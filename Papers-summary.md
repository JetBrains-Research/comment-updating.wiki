*This wiki page - list of summaries of papers related to comment updating
 and comment inconsistency detection.*



# Comment updating



## Automating Just-In-Time Comment Updating
[//]: <> (TODO: Add authors)

[Zhongxin Liu, Xin Xia, Meng Yan, and Shanping Li. 2020. Automating JustIn-Time Comment Updating. In 35th IEEE/ACM International Conference on
Automated Software Engineering (ASE ’20), September 21–25, 2020, Virtual
Event, Australia. ACM, New York, NY, USA, 13 pages. ](https://conf.researchr.org/details/ase-2020/ase-2020-papers/45/Automating-Just-In-Time-Comment-Updating)

### Task

The authors leverages a novel
neural sequence-to-sequence model to learn comment 
update patterns from extant code-comment co-changes and can automatically
generate a new comment based on its corresponding old comment
and code change.

### Problem specifics

Dataset was built from Java programs. The authors concentrate 
on co-changes between methods and their header comments (method comments).  In addition, for comments, their
approach captures update patterns at sentence level, i.e., **updates
one comment sentence at a time**.


### Model 

Model leverages two distinct Bi-LSTM encoders, to encode the edit
sequence and the old comment, respectively, and generates the new
comment through an LSTM decoder.
An encoder-side co-attention mechanism is leveraged to learn the
relationships between the code change and the old comment. Two
**pointer generators**  are used in the decoder to enable copying tokens from both the new code and the old comment during
generation.

As for code and comment representation, they first build a **unified vocabulary** from all training code and comment tokens. Then
they use a pre-trained **fastText model** to obtain the word embedding of each token.



### Dataset

- Code and comments changes were collected from list of 1500 
Java repositories from Github.   All the repositories have no less than 500
commits. 

- One-line comments were filtered from dataset. 

- The authors focused
on the description section and deleted the tag section in each doc.

- The comments containing “(non-Javadoc)” or non-ascii
characters were filtered out. 

- Comments were split on sentences. Sentences from old and new 
comment were compared with each other using the word-level Levenshtein distance. 
Based on this matrix, the old and new sentences are
matched in a best-fit way. If the distance of a pair is larger than the old sentence’s length
and 5, this pair should be regarded as a rewrite instead of an update. 
Hence such pairs were filtered out.

As a result, they
constructed **172,745** method-comment co-change samples.

### Baselines 

-  Origin. Origin outputs
the old comments as results.

- FracoUpdater. [Fraco](https://www.cs.mcgill.ca/~martin/papers/ase2017.pdf) is a tool proposed by Ratol and
Robillard to detect fragile comments with respect to rename refactorings and is shown to perform better than Eclipse’s refactoring
tool.

- NNUpdater. NNUpdater is an IR-based baseline proposed by the authors for this
task.  (finding nearest neighbour for code diffs & old comment in knowledge base)

### Metrics

- Accuracy
- Recall@5
- AED. AED measures the average edits developers need to perform
to perfectly update comments after using a JIT comment updater
- RED. RED is similar to AED, but measures the average of relative edit
distances. 

### Results 

The proposed model outperforms all the baselines in terms of all evaluation metrics. . It
can correctly update comments in 1672 **(16.7%)** cases on the first
tries, over 7 times more than the best-performing baseline, and can
generate correct comments for 26.1% of the test samples within 5
attempts. The RED of CUP indicates that CUP can help developers
reduce their efforts in JIT comment updating

### Open source

- [Dataset, trained model and archived results](https://tinyurl.com/jitcomment) 
- [Github](https://github.com/tbabm/CUP)

## Learning to Update Natural Language Comments Based on Code Changes

[Sheena Panthaplackel, Pengyu Nie, Milos Gligoric, Junyi Jessy Li, Raymond J. Mooney 2020,
Learning to Update Natural Language Comments Based on Code Changes, Association for Computational Linguistics](https://arxiv.org/abs/2004.12169 )

### Task

Authors model is trained to generate a sequence of **edit actions**,
which are to be applied to the existing comment,
by conditioning on learned representations of the
code edits and existing comment. 

### Problem specifics

 - This work concentrate **only** on editing part of comments related to **@return tag** inside JavaDoc methods comments.

- This work proposed an approach for generation **edit sequence**, not just new comment.  


### Model 

The authors extract **linguistic and lexical features** for tokens
in code edits and old comment, which were shown to
improve learning associations between @return
comment and source code entities in their [**prior
work**](https://arxiv.org/abs/1912.06728). They incorporate
these features into the network as one-hot vectors
that are concatenated with token embeddings
and then passed through a linear layer.

They design an encoder-decoder architecture consisting of three components: a two-layer, bidirectional GRU that encodes the code changes, another two-layer, bidirectional GRU that encodes the existing comment, and a GRU that is trained to decode a sequence of edit actions. 
Attention mechanism over the hidden states of
the two encoders is used. 


Because actions relating to deletions will include tokens in old comment, and actions relating to insertions are likely to include tokens in code edit, they equip the decoder with a **pointer network** to accommodate copying tokens.

Furthermore, the authors incorporate two heuristics to **rescore** the candidates: 
 - Similarity to old comment
 - Generation likelihood. The authors designed **generation model**, for generation comments for code from scratch. They compute the
length-normalized probability of this generation-model generating the candidate comment. As they claim, this reranking score gives preference to comments that are more likely for new code and are more
consistent with the general style of comments.

### Dataset 

Examples were extracted from popular, open-source
Java projects using GitHub’s commit history. 

Researchers focused on the
code changes that **preserve the method names**. 

Despite having mined commit histories for thousands of projects, upon filtering, the authors are left with
a total of **7,239** examples.

### Baselines 

- Copy old comment
- Return type substitution. If the return type of old code appears in old comment and the
return type is updated in the code, new type is substituted in new code.
- Return type substitution w/ null handling.  As
an addition to the previous method, they also check
whether the token null is added to either a
return statement or if statement in the code  
- Generation model (generates comment from scratch)

### Metrics 
- Accuracy
- METEOR, BLEU-4
- SARI, GLEU (text editing metrics)
- Human evaluation (Nine students and one full-time developer, conducted a total of
500 evaluations, across 250 distinct test examples)

### Results

Their edit models beat all other models with wide, statistically significant, margins on
SARI, which explicitly measures performance on
edit operations. Although two of the baselines achieve slightly
higher BLEU-4 scores than their best model. ("*these
differences are not statistically significant, and our
model is better at editing comments, as shown
by the results on exact match, SARI, and GLEU*")

As for human evaluation, the reranked edit model beats
the strongest baseline and reranked generation-model by
wide statistically-significant margins.

### Open source

[Github: Code and dataset](https://github.com/panthap2/LearningToUpdateNLComments)