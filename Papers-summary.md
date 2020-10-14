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

# Comment Inconsistency Detection
## Deep Just-In-Time Inconsistency Detection Between Comments and Source Code

[Sheena Panthaplackel, Junyi Jessy Li, Milos Gligoric, Raymond J. Mooney, 2020,  
Deep Just-In-Time Inconsistency Detection Between Comments and Source Code](https://arxiv.org/abs/2010.01625)

### Task 
Paper's task is to determine whether a comment is inconsistent,
or semantically out of sync with the corresponding method.


This paper proposed a way to solve two different types of inconsistency problems:
- **Post hoc**: Here, only the existing version of the comment/method pair is available; the code changes that triggered the inconsistency are unknown. 
- **Just-in-time**: Here, the goal is to catch inconsistencies
before they are committed. Unlike the post hoc setting,
old code is available, allowing us to analyze the changes in code. 

### Problem specifics 

The authors focus on identifying inconsistencies in comments comprising API documentation for Java methods.
Namely, they address inconsistencies
in the **@return tag** comment, and the **@param tag** comment. Additionally, they examine inconsistencies in the less-structured **summary comment**, which
comes from the **first sentence** of the main description.
### Model 
First, the comment encoder, a bi-GRU encodes the sequence of tokens in comment.
They update these representations from the comment encoder with more context about how they relate to
the other tokens through multi-head self-attention with hidden states of the comment encoder 

 Next, they learn code representations with a code
encoder, which can be a sequence encoder or an abstract syntax tree (AST) encoder. (for processing AST they used **GGNN**)
They capture relationship between code and comment parts by computing multi-head
attention between each hidden state of the comment encoder
and the hidden states of the code encoder.

They combine the context vectors resulting from both attention modules. 
These are then passed through another biGRU encoder. 
They take the final state of this encoder to be the vector representation of the full comment, and they
feed it through fully-connected and softmax layers.

### Dataset 

Dataset is collected from commit histories of open-source Java projects. Comparing consecutive
commits and corresponding code and comments changes the authors extract positive or negative examples,
depends on whether comment was changed or not. 

For **@return** examples,
the authors require there to be a **code change** to at least one **return
statement** or the return type of the method. They apply the **same constraint to summary comment** examples.
Moreover, they only use examples for **@param** comments in which
an **argument name or type is changed** within the method.


### Baselines
- Lexical overlap (just-in-time baseline). Which classifies comment as
inconsistent if at least one of its tokens matches a code token
belonging to deleted or replaced span in code.
- [Corazza, Maggio, and Scanniello (2018)](https://www.researchgate.net/publication/309746910_Coherence_of_comments_and_method_implementations_a_dataset_and_an_empirical_investigation) This post hoc
bag-of-words approach classifies whether a comment is coherent with the method that it accompanies using an SVM
with TF-IDF vectors corresponding to the comment and
method. 
- CodeBERT BOW. Baseline based on CodeBERT work improved by the authors.  In the post hoc
setting, they computed the average embedding vectors of code and comment. These
vectors are concatenated and fed through a feedforward network. In the just-in-time setting, they computed the average
embedding vector of new-old code edit sequence. 
- [Liu et al. (2018)](https://ieeexplore.ieee.org/document/8377652) This is a just-in-time approach for detecting whether a block/line comment becomes inconsistent
upon changes to the corresponding code snippet.  Liu et al. propose a random forest classifier which leverages features which capture aspects of the code changes
(e.g., whether there is a change to a while statement),
the comment (e.g., number of tokens), and the relationship between the comment and code (e.g., cosine similarity between representations in a shared vector space).

### Metrics

- Precision, Recall, F1 and Accuracy (for inconsistency task)
- Accuracy, METEOR, BLEU-4, SARI and GLEU (for comment updating after inconsistency detection task)

### Results
1. **Inconsistency**

    In the **post hoc**
setting, the authors find that their models can achieve higher
F1 scores than the bag-of-words approach proposed by
Corazza, Maggio, and Scanniello (2018); however, they **underperform** the CodeBERT BOW  baseline and significantly underperform all just-in-time models, including
the simple rule-based baseline. (F1=65 at post hoc vs F1=75 at Liu rule-based approach).

    Additionally, by encoding the syntactic structures
of the comment and code changes, their **just-in-time models
outperform** this rule-based baseline as well as all other baselines and post hoc approaches. 

    Their just-in-time models outperform the rule-based and
feature-based baselines, without any hand-engineered rules
or features. However, by incorporating surface **features** into
their just-in-time models, we **can further boost performance**
(by statistically significant margins)

2. **Comment updating** 

    The authors propose different approaches (Pretrained update + detection, Jointly trained update + detection) for using 
    inconsistency detection in comment updating. Pretrained update outperforms baseline (previous Panthaplackel et al. comment update work)
    significantly and reach **62.3** exact new comment match accuracy on small filtered test set and **57.3** 
    on full test set. 
    
### Open source

To be opened (*"The data and code will be made publicly available."*)

### Related Work

[ Rabbi, F.; and Siddik, M. S. 2020 Detecting Code Comment Inconsistency Using Siamese Recurrent Network.](https://dl.acm.org/doi/pdf/10.1145/3387904.3389286)


# Connecting Code and Comments

## Associating Natural Language Comment and Source Code Entities

[Sheena Panthaplackel,1 Milos Gligoric,2 Raymond J. Mooney,1 Junyi Jessy Li, 
Associating Natural Language Comment and Source Code Entities](https://www.researchgate.net/publication/337967547_Associating_Natural_Language_Comment_and_Source_Code_Entities)

### Task 

The authors formulate a task
which aims to learn explicit associations between entities
in a comment and elements in the corresponding source
code.

### Problem specifics 

In this work they focused on Javadoc **@return comments**
They also targeted on noun phrase entities. (So, associations were constructed between method's source code
and NP(noun phrases) in @return part of JavaDoc comments)

### Model

The authors design a set of features that encompasses surface features, word representations, code token representations, cosine similarity between terms, code structure, and the Java
API.

(Exact matching with return statement feature, pretrained embeddings for code tokens and 
comment tokens, parent and granparent AST node type one-hod encodings, etc)

They develop two models representing different ways to tackle proposed task: binary classification and sequence labeling.

- Binary classification. Given a sequence of code tokens and an NP in the comment,
they independently classify each token as associated or not
associated. Their classifier is a feedforward neural network. 

-  Sequence Labeling. The intuition behind structuring
the problem this way is that the classification of a given code
token can often depend on classifications of nearby tokens. They constructed a CRF
model by applying a neural CRF layer
on top of a feedforward neural network. 


### Dataset 

Comments and code were found in Java open source repositories. 

The authors propose noisy supervision data extraction method. . Essentially, entities in comments are considered to have a higher
chance of being associated with entities in source code if
they were edited “at the same time”, which can be approximated by “at the same commit”.  Namely, they label any code token that is
added in a given commit as associated with the NP that is
introduced in the comment within the same commit, and they
label all other code tokens as not associated with the NP.

They got a total of **970 examples** after filtering.

### Baselines

- Random
- Subtoken matching
- Presence in return statement

### Metrics

They evaluate their models using micro-level precision, recall,
and F1 metrics

### Results

Both of their models outperform the baselines by wide margins, resulting **0.610 F1** for binary clasifier model vs *0.485* for best baseline.  

### Open source

Full dataset (including annotated test set) + models source code provided on [Github](https://github.com/panthap2/AssociatingNLCommentCodeEntities)  