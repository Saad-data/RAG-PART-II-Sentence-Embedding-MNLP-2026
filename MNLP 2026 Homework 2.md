**MNLP 2026:** 

**Homework 2 Presentation** 

Slides provided by:  

Roberto Navigli 

Luca Gioffré 

Luca Moroni 

Alberte Fernandez-Castro 

Bruno Gatti 

Francesco Ortame 

Leonardo Colosi 

Marina Iuliana Aur 

Elena Marafatto  
**Definition of attending student** 

● **Attending students** are students who regularly attend the course. They have to  complete **two homeworks**: 

○ one to be delivered during the course 

○ one to be delivered 10 days before each exam session and, in any case, **by the September session** 

● **Non-attending students** are students submitting both homeworks at any exam  session (including January and February) and/or attending students who failed the  homeworks. They must take the **full exam** (more details in the next slides) 

○ Their homeworks must be delivered 10 days before each exam session (for  instance, if the exam date is December 25th, the homework will be delivered by  15th by midnight++ (the \++ means we will not be strict with the submission  hour) 

2 Multilingual Natural Language Processing \- prof. Roberto Navigli ![][image1]  
**Homework Organization![][image2]**

Each HW has *base requirements* and *additional requirements*: 

● **Attending students**: must explore *at least one* additional requirement beyond  base requirements for the HW to be accepted 

● **Non-attending students** (i.e., *students taking the full exam*) must explore more  additional requirements (*at least two*) beyond base requirements for the HW to  be accepted 

3 Multilingual Natural Language Processing \- prof. Roberto Navigli ![][image3]  
**Homework Organization![][image4]**Homeworks will be carried out in groups of 2: 

Groups cannot be changed: 

● The same group **must do both HW1 and HW2** 

● All group members **are bound to present together (same session, same day)** at the final  exam, so please make sure that you book those days for your joint presentation **as soon as  the exam sessions are published** 

● Presentations should be **personal and individual** (i.e., *different*, no slide overlap) for each  group member – this means **the same project is presented twice in a row** 

If group members want to split, they can do it at any time **BUT**: 

● If done *after* the delivery of the first HW, **they will no longer**  

**be considered attending students** 

4 Multilingual Natural Language Processing \- prof. Roberto Navigli ![][image5]  
**Register on Infostud Before the exam\!\!\!\!\!\!**  
**Homework Evaluation![][image6]Grading Approach:** 

● HW1: Binary assessment (Pass/Fail) 

○ A “Pass” may include “Low-Pass” cases 

● HW2: Binary assessment (Pass/Fail) 

○ A “Pass” may include “Low-Pass” cases 

● Final grade is the result of the oral exam 

○ Keeping into account the quality of HWs and performance during the oral exam The **oral exam** will revolve around: 

● Homework presentations (overall **10 minutes**) 

● Starting from your homeworks, theory questions (potentially on the **whole course program**) 

6 Multilingual Natural Language Processing \- prof. Roberto Navigli ![][image7]  
**HWs Evaluation: Low-Pass![][image8]**

Categories of **common errors** include (but are not limited to): 

● Partial compliance with the **requirements** (e.g. report format, expected work,  etc.) 

● Low-quality **presentation** (quality of text, layout, clarity, etc.) 

● Weak **experimental setup**: superficial comparison/discussion of  systems/models/baselines, etc. 

● One or more **theoretical errors** (e.g., metrics implemented in wrong ways) ● Difficulty/Problems in **code execution** 

7 Multilingual Natural Language Processing \- prof. Roberto Navigli ![][image9]  
**Potential causes of failure ![][image10]**

**These are strict, indisputable, objective reasons for failure:** ● **Missing** report 

● **Wrongly formatted** report (e.g., not using the ACL format) – this is unfair to the other  students 

● **Missing** files (e.g., missing code or mandatory files) 

● **Missing** sections in the report 

● **Missing mandatory** (base) requirements 

● **Lower** number of additional requirements 

**● Plagiarism** 

**Therefore no redressing request will be accepted.**

8 Multilingual Natural Language Processing \- prof. Roberto Navigli ![][image11]  
**Important information about your exam** 

● The exam will be divided into an **oral presentation** and **a series of questions** ● **Slide presentations** must be delivered **one day before each exam session** 

● You will have **10 minutes to present your work**. Managing the time of your presentation is  part of the skills required to pass the exam 

● The questions will **cover both the homework and theoretical knowledge** 

● Students will be expected to justify their **approach** to the homework, the **setup** they used,  the **metrics**, **baselines,** etc. 

● Theoretical questions will focus on the foundational knowledge covered in class 

Even if your HWs are very good you can **still fail**  

**the exam** if your **oral exam** does **not match** the  

**content** or **quality of your HWs**\! 

9 Multilingual Natural Language Processing \- prof. Roberto Navigli ![][image12]  
**Getting help** 

If you want to reach out for further clarification, you have two options: 1\. Write a post on Classroom 

a. First search for relevant or related posts 

b. If you can’t find anything, then make a post yourself 

2\. Send us an e-mail if the issue concerns only your project and nobody else a. The object of the e-mail MUST start with “**\[MNLP 2026\]**”   
i. If you don’t use this object, our automatic filters will not find your email → NO REPLY ii. Put **everyone** (see below) in CC, so you get more chances of a faster response 

**Mail:** sapienzanlp@diag.uniroma1.it (this will reach all TAs \+ Prof. Navigli)

10 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**Homework 2 \- Augmented  Generation and Evaluation Implement a full RAG system**

**HW 2 \- Task Definition** 

Augmented Generation and Evaluation (1/4) 

In *Homework 1*, you built semantic search systems to **retrieve relevant passages  (chunks) from a Knowledge Base** given a query. 

In *Homework 2*, you will actually use these retrieved passages to **augment the LLM  prompts with trusted, non-parametric knowledge\!** 

HW1 HW2 

*Query*   
Retrieval 

Chunks in the  Knowledge Base  (KB)   
Augmented Generation 

*Query* Factually grounded response

Top-k relevant  

chunks 

12 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Task Definition** 

Augmented Generation and Evaluation (2/4) 

Given **top-k retrieved chunks** (from your HW1)… 

**Goal 1**: Combine the chunks with the question to create an **augmented prompt**. 

`Who was the first`    
Query 

Augmented prompt

`emperor of Rome?` Top-k retrieved chunks 

`Augustus is widely regarded as the first Roman  emperor, marking the transition from Republic to  Empire.` 

`Augustus consolidated power after defeating Marco  Antonio and Cleopatra, becoming the sole ruler of  Rome.` 

`Augustus built an altar in Rome to celebrate  peace, called “Ara Pacis Augustae”, still  visitable today.`   
`Given this information:` 

`1. Augustus is widely regarded as the  [...]` 

`2. Augustus consolidated power after  [...]` 

`3. Augustus built an altar in Rome to  [...]` 

`Reply to the following question: “Who was the first emperor of Rome?”` 

13 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Task Definition** 

Augmented Generation and Evaluation (2/4) 

Given **top-k retrieved chunks** (from your HW1)… 

**Goal 1**: Combine the chunks with the question to create an **augmented prompt**. 

`Who was the first  emperor of Rome?`   
Query 

Top-k retrieved chunks 

Augmented prompt `Given this information:`   
`Augustus is widely regarded as the first Roman`  

`1. Augustus is widely regarded as the`    
Beware\! not all information will be    
`emperor, marking the transition from Republic to`  

`[...]`   
`Empire.`   
completely relevant…

`2. Augustus consolidated power after`  

`Augustus consolidated power after defeating Marco  Antonio and Cleopatra, becoming the sole ruler of  Rome.` 

`Augustus built an altar in Rome to celebrate  peace, called “Ara Pacis Augustae”, still  visitable today.`   
`[...]` 

`3. Augustus built an altar in Rome to  [...]` 

`Reply to the following question: “Who was the first emperor of Rome?”` 

14 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Task Definition** 

Augmented Generation and Evaluation (3/4) 

Given the **augmented prompt…** 

**Goal 2**: **Generate a response** with an LLM. 

Augmented prompt 

`Given this information:` 

`1. Augustus is widely regarded as the [...] 2. Augustus consolidated power after [...] 3. Augustus built an altar in Rome to [...]` 

`Reply to the following question:` 

`“Who was the first emperor of Rome?”`   
LLM response

`The first emperor of Rome was  Augustus.` 

15 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Task Definition** 

Augmented Generation and Evaluation (4/4) 

Given the **LLM output…** 

**Goal 3**: **Evaluate** the LLM response against a ground-truth. 

LLM response 

`The first emperor of  Rome was Augustus.` 

Ground-truth response `Augustus` 

*Do they match?*

16 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Task Definition** 

Augmented Generation and Evaluation (5/5)

*General idea:* 

1\. Select the **relevant chunks from the test set** you extracted in HW1 (if you have  multiple retrievers, choose which ones you want to use) 

2\. Build **augmented prompts** using the retrieved chunks 

3\. **Generate responses** to them with an LLM (only open-weight models, no commercial ones like GPT-5 or Claude) 

4\. **Evaluate and discuss** the responses 

In practice, you need to build a full RAG pipeline\! (see MNLP slides on RAG) 

17 Multilingual Natural Language Processing \- prof. Roberto Navigli   
Dataset  
**HW 2 \- Dataset** 

Hugging Face Dataset 

The **dataset** is the **same provided for Homework 1**, still accessible from here. Load it directly in Python using: 

from datasets import load\_dataset 

ds \= load\_dataset( 

“sapienzanlp-course-materials/hw-mnlp-2026” 

)

19 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Dataset** 

Dataset Features 

**Feature Description** 

wikipedia\_title (str) Title of source wikipedia page from which the chunks are extracted wikidata\_id (str) ID of wikidata entry relative to wikipedia page query (str) A single question in natural language 

query\_id (str) The question (query) identifier 

candidate\_chunks (List\[str\]) List of candidate answers (only one is correct) n\_candidates (int) Number of candidate answers (length of candidate\_chunks) answer (str) The correct answer (chunk), an element of candidate\_chunks 

answer\_pos (int) Position of answer (the correct answer) in candidate\_chunks short\_answer (List\[str\]) Exact short answer to query. Subset of answer.  
20 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Dataset** 

(New) Dataset Features 

Compared to HW1, you have access to some **new features**: 

Wikidata ID You might need this for **additional requirements**\! (more on this  in the *additional requirements* section) 

Short Answer This is your **target response**, i.e., what the LLM should generate 

But how is “Short Answer”  

different from “Answer”?

21 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Dataset** 

Answer vs Short Answer 

An example of answer vs short answer: Answer 

`Lady with an Ermine (Italian: Dama con l'ermellino [ˈdaːma kon  lermelˈliːno]; Polish: Dama z gronostajem) is a painting by  Leonardo da Vinci from around 1489–1490 and one of Poland's  national treasures. The subject of the portrait is Cecilia`  

`Where is the lady`  

`with an ermine`  

`located?`

Short Answer 

`Gallerani, painted at a time when she was the mistress of Ludovico  Sforza, Duke of Milan, and Leonardo was in the service of the  duke. The painting is one of only four portraits of women painted  by Leonardo, the others being the Mona Lisa, the portrait of  Ginevra de' Benci, and La belle ferronnière. The painting was  purchased in 2016 from the Czartoryski Foundation by the Polish  Ministry of Culture and National Heritage for the National Museum in Kraków and has been on display in the museum's main building  since 2017.` 

**`The National Museum in Kraków`** 

22 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Dataset** 

Answer vs Short Answer 

*So, basically…* 

● **Answer** → **chunk containing** the **information** needed to reply to the query ● **Short answer** → What the **LLM should actually respond** to the query

23 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Dataset** 

Dataset Splits

As in HW1, the dataset has the following **three splits:** 

1\. **Train/Dev split** (8,000 examples) 

Used to **fine-tune your models** for RAG-style prompts (*if* you choose to do it / mandatory if you have CINECA access\!) 

2\. **Test split** (2,000 examples) 

Used for **testing your implementation** and comparing your results across  models. Must **not** be used for training. 

3\. **Blind split** (1,322 examples) 

Used for **our final evaluation**. Correct answers/short answers **not** provided 

24 Multilingual Natural Language Processing \- prof. Roberto Navigli   
Implementation Guidelines  
**HW 2 \- Implementation Guidelines** 

Overview 

As in HW1, there are two types of requirement for HW2: **Additional Requirements**   
**Base requirements** 

All base requirements must be  implemented by *everybody.* 

**Attending students** *must* implement *at least* one additional requirement. 

**Non-attending students** *must* implement *at least* two additional requirements.

26 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Base Requirements** 

Overview 

The following base requirements must be implemented by all students: 

● **\[B1\] Small LM implementation** → Implement *at least* two small LMs (\<= 3B  parameters) *zero-shot* in (a) baseline, (b) RAG and (c) Oracle settings 

● **\[B2\] Base evaluation** → Evaluate the responses and analyze failure modes 

**● \[B3\] Written report** → Illustrate your implementation and discuss results on the  **test split**. Focus on comparison between models, trade offs, etc. **Everything you do must be justified and discussed/commented\!** 

**● \[B4\] Output files** → Submit your output files for the **test** and **blind splits** in the  requested format 

*Details about* **\[B1\]** *and* **\[B2\]** *in the next slides. For* **\[B3\]** and **\[B4\]**, refer to the “Submission Files” section.  
27 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Base Requirements \[B1\]** 

Small LM Implementation \- Overview 

Implement *at least* two **small LMs** (zero-shot) in the following settings: 

**Baseline**   
Rely on the **LLM’s internal  (parametric) knowledge**. 

Just use the queries as  prompts and see what  happens\!   
**RAG**   
Augment the prompt **with  the retrieved chunks** from  your chosen retriever. 

This is your *real-world  scenario*. 

**Oracle**   
Augment the prompt **by  also including the correct  chunk**. 

This is your *best-case  scenario*. 

For RAG and Oracle, test with ***at least*** top\_k=3

28 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Base Requirements \[B1\]** Small LM Implementation \- Overview **Baseline RAG** 

`Given the following`  

`information:` 

`1. <1st retrieved chunk>` 

**Oracle** 

`Given the following  information:` 

`1. <correct chunk>` 

`Where is the lady with  an ermine located?`   
`2. <2nd retrieved chunk> 3. <3rd retrieved chunk>` 

`Reply to this question:` 

`Where is the lady with an  ermine located?`   
`2. <2nd retrieved chunk> 3. <3rd retrieved chunk>` 

`Reply to this question:` 

`Where is the lady with an  ermine located?`

29 Multilingual Natural Language Processing \- prof. Roberto Navigli 

**HW 2 \- Base Requirements \[B1\]** Small LM Implementation \- Oracle 

In the **Oracle implementation**, the **correct chunk always** needs to be **present** in the **augmented** 

*If* correct chunk in top-k 1st retrieved chunk   
correct chunk   
**prompt.** 

Additionally, it should be positioned **first in the**    
correct chunk 

3rd retrieved chunk   
1st retrieved chunk 3rd retrieved chunk 

**ranking** (in the augmented prompt)**:** 

*If* correct chunk not in top-k

● *If* the **correct chunk** is already **in the retrieved  top-k**, just **move it to the top** 

● If the **correct chunk** is **not retrieved in the top-k**,  discard the k-th lowest ranking and **add the  correct chunk to the top** 

1st retrieved chunk 2nd retrieved chunk 3rd retrieved chunk   
correct chunk 

1st retrieved chunk 2nd retrieved chunk 

correct chunk 3rd retrieved chunk 

30 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Base Requirements \[B1\]** 

Retrievers and Small LMs 

To extract the top-k chunks: 

● It is **preferred** that you use a **retriever (+ reranker, if you have it) you trained  from HW1**, alternatively 

● You can use `all-MiniLM-L6-v2` 

To test the small LMs, ONLY use **zero-shot prompting** → do not include examples in  the prompt beyond the top-k chunks (for RAG and Oracle). 

Examples of **Colab-friendly** small LMs (you can use others\!): 

● `Qwen3-0.6B` \[link\] 

● `SmolLM2-360M / 1.7B` \[link\] 

If you’re having trouble with Colab  GPUs, you can run most small LMs  in the CPU, it will just be slower.

31 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Base Requirements \[B1\]** Small LM Implementation Recap 

To recap, for your **first base requirement \[B1\]**: 

Extract chunk ordering from HW1 output: 

● your best performing retriever, *or* ● `all-MiniLM-L6-v2` 

Mandatory *top-k* value: 3 

Select small LMs: 

● a small LM of your choice 

● another small LM of your choice 

**Baseline** 

Just pass the query to the small LM. Extract  the responses. 

**RAG** 

Augment the prompt with the *top-k* chunks  and pass it through the small LM. Extract the  responses. 

**Oracle** 

Same as RAG, but *always* include the correct  chunk in the first position.

32 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Base Requirements \[B2\]** 

Evaluation Framework 

Your goals for the base evaluation are: 

1\. **Automatic evaluation** of the **quality of generated answers** across different  settings (baseline, RAG, oracle)  

○ **Standard metrics** across all dataset  

○ **LLM-as-a-Judge** across a subset of *at least 200 samples* 

2\. **Manual validation** of the **LLM-based evaluation methods on the same subset** of  selected samples from the test set 

3\. **Qualitative analysis** of **limitations and weaknesses** of models, based on the  manually annotated subset 

33 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Base Requirements \[B2\]** 

1 \- Automatic Evaluation (1/3) \- Standard Metrics   
**Standard Metrics** 

Implement standard evaluation metrics on all generated answers: 

**● Exact Match (EM)** → percentage of answers that *exactly* match the  ground-truth  

**● (sub)EM** → percentage of answers that *partially* match the ground-truth 

**● METEOR Score** → similarity with the ground-truth based on *n-gram overlap*,  stemming, and synonym matching

34 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Base Requirements \[B2\]** 

1 \- Automatic Evaluation (2/3) \- LLM-as-a-Judge 

Once you have identified *at least one best performing RAG system*:   
**LLM-as-a-Judge** 

Use an LLM to evaluate a subset of generated answers from the **test set** (*≥*200 samples). 

Use a **binary score** (0, 1): 

● 1 → correct/acceptable answer 

● 0 → incorrect/unacceptable answer

35 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Base Requirements \[B2\]** 

1 \- Automatic Evaluation (3/3) \- LLM-as-a-Judge

LLM judge should follow this **evaluation criterion**: 

● **1** → if the correct **(short) answer is present in *any* valid form** (e.g., “twenty-four”  instead of “24”, or “Rome was founded in 753 BCE” instead of “753 BCE”) 

● **0** → if the correct **(short) answer is not present in any valid form** (e.g, “It was  located in Rome”, instead of the correct answer “Milan”) 

36 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Base Requirements \[B2\]** 

2 \- Manual Validation 

For **manual validation**: 

○ Each member of the group need to annotate the **same 200+ samples** used  for the LLM-based evaluation, applying the **same evaluation criterion** 

**○** You have to compute **agreement** between the human annotators (*members  of the group*) 

○ You have to compute **agreement** between each human annotator and LLM  judge  

To compute the agreement use *Cohen’s Kappa* metric:

37 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Base Requirements \[B2\]** 

2 \- Example of Manual Validation 

LLM Response Real Short Answer Annotator 1 Annotator 2 Fifteenth century 1488 1 0 The colosseum Colosseum 1 1 Francesco Totti Newton 0 0

38 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Base Requirements \[B2\]** 

3 \- Qualitative Analysis  

After manually annotating the responses, examine the following **failure modes** of the  implemented model(s): 

**● Context Quality:** *How do noisy or irrelevant contexts affect answer generation?*  

**● Context Ordering:** *Does context ordering affect model’s answers, and does it show  positional bias (e.g., a preference for earlier information)?* 

● **Dataset Ambiguity:** *Are there ambiguous questions in the annotated dataset? How does the  model handle them?* 

**● Additional failure modes** (optional)

39 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Base Requirements \[B2\]** 

Base Evaluation Recap 

To recap, for your **second base requirement \[B2\]**: 

Compute **standard metrics** on all outputs  

(baseline, RAG, oracle) 

**Present all relevant metrics in your report**  

Select **best performing RAG system**, create a  subset of **200+ test set examples**, and set-up  **LLM-as-a-Judge** evaluation 

**Manually validate** the same **200+ responses**  that the LLM judge scored.  
**and comment on them, focusing on  comparisons.** 

**Discussion of the strength / weaknesses of  your model(s) according to the subset you  manually inspected.** 

40 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Additional Requirements** 

Overview

Concerning **additional requirements**, you have the following options: ● **\[A1\]** (Easy): Use different prompting strategies (e.g., *few shot*) ● **\[A2\]** (Medium): Implement alternative evaluation methods  ● **\[A3\]** (Medium): Exploit Wikidata to get answers / enrich context ● **\[A4\]** (Hard): Fine-tune a small LM for RAG 

41 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Additional Requirements** 

Overview 

Concerning **additional requirements**, you have the following options: ● **\[A1\]** (Easy): Use different prompting strategies (e.g., *few shot*) ● **\[A2\]** (Medium): Implement alternative evaluation methods  ● **\[A3\]** (Medium): Exploit Wikidata to get answers / enrich context ● **\[A4\]** (Hard): Fine-tune a small LM for RAG 

For **groups** having **access to CINECA**, **\[A4\] is mandatory**\! 

*However*, it **counts as their additional requirement** → they don’t need to  implement any other additional requirement (if they don’t want to).

42 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Additional Requirements \[A1\]** 

Different Prompting Strategies 

You can use several **prompting techniques beyond zero-shot** to get better answers. A much better answer\!

Chain of  Thought   
Context  

Compression   
Corrective    
RAG Few-shot Your own  ideas\! 

43 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Additional Requirements \[A2\]** 

Alternative Evaluation Techniques (1/2) 

Evaluating generative models is not simple… but you can experiment with **several different evaluation techniques** to obtain a more reliable and comprehensive assessment\!

44 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Additional Requirements \[A2\]** 

Alternative Evaluation Techniques (2/2) 

For example, you can: 

**Experiment with Alternative  Standard Metrics** 

Understand how sensitive your  results are to the choice of  evaluation metric.  

For instance, you can compare  METEOR vs **embedding-based  neural metrics** like BERTScore.  

**Experiment with Alternative  LLM judges**  

Compare different LLMs to  approximate human judgment  at scale on the **same subset** selected in the **base**  

**requirements**. 

**Faithfulness Detection** 

*Q: Do models rely more on  provided context or internal  knowledge? Do they ignore  useful context or over-rely on it?*

45 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Additional Requirements \[A2\]** 

Faithfulness Detection 

● A response is **not faithful** if, even if it’s correct, it cannot be inferred from the  augmented prompt alone 

● A response is **hallucinated** if it is factually incorrect 

● A response can be **hallucinated *but* faithful** (wrong provided context), or **not  hallucinated *but* not faithful** (correct but info was not in the provided context). 

● How can you test this? 

○ NLI → Does retrieved context entail answer? 

○ LLM-as-a-Judge → Ask another LLM if response is faithful

46 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Additional Requirements \[A3\]** Exploit Wikidata (1/2) 

First of all… What is Wikidata?   
● Open **knowledge base** 

● Stores **factual information** in a **structured format** 

Roman Empire   
(Wikidata ID: Q2277)start time: 

From this, we can infer things such as: 

instance of: **Empire**   
**27 BCE** 

end time: **1453** 

● The Roman Empire begun in 27 BCE ● The Roman empire ended in 1453

47 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Additional Requirements \[A3\]** Exploit Wikidata (2/2) 

You can use the **provided Wikidata ID** to: 

● Get the answer directly and use it to validate the LLM’s answers ● Enrich the context with relevant info from Wikidata

48 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Additional Requirements \[A4\]** 

Fine-tune Small LMs with LoRA / QLoRA

Small LMs **might not perform well** with RAG-style inputs (context \+ query)... 

You can f**ine-tune them exploiting the correct passage** in a RAG format using  techniques such as: 

● Low-Rank Adaptation (LoRA) 

● Quantized LoRA → even lighter\! 

You will need to **compare** the fine-tuned model to its non-fine-tuned version. 

49 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Additional Requirements \[A4\]** 

Efficient Fine-tuning in Colab 

The free version of **Colab** might make it **difficult to fine-tune small LMs**, but s**ome  frameworks make it much lighter on the GPU**\! 

Take a look at Unsloth’s documentation

50 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Additional Requirements \[A4\]** 

Challenges with RAG Fine-tuning 

Fine-tuning a Language Model for RAG is not straightforward. 

The model should learn to: 

● Handle cases in which the **correct chunk** is **not retrieved** 

● Still reply correctly when the **correct chunk** is **retrieved** but **not in top positions** ● … and other *edge cases*\! 

A **RAG fine-tuning format** might look like this: 

`<context>` Chunks `</context>` 

`<user>` Actual query `</user>` 

`<assistant>` Model answer `</assistant>`   
But it depends on the model  you’re trying to fine-tune\! Is it a  instruction-tuned model? What  tags does it use already?

51 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Additional Requirements \[A4\]** 

Fine-tuning and CINECA Access 

This requirement is **mandatory for groups that have access to CINECA**: 

● If you have access to CINECA and **dot not want to fine-tune a small LM**, you can  **exchange your CINECA access** with **another group**

52 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Recap** 

Base and Additional Requirements (1/3)

Everything in the **base requirements** must be implemented by all groups. *In addition*: 

● **Attending students** need to choose *at least one* **additional requirement** to  implement 

**● Non-attending students** need to choose *at least two* **additional requirements** to  implement 

Attending students: Non-attending students:   
Base Requirements ≥ 1 Additional Requirements \+ Base Requirements ≥ 2 Additional Requirements \+   
53 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Recap** 

Base and Additional Requirements (2/3) For example, an **attending** student might choose: Base Requirements

● \[B1\] Small LM Implementation 

● \[B2\] Base Evaluation 

● \[B3\] Report (compare and discuss) 

● \[B4\] Output on test and blind splits 

Additional Requirements ● \[A3\] Exploit Wikidata 

54 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 2 \- Recap** 

Base and Additional Requirements (3/3) For example, a **non attending** student might choose: Base Requirements

● \[B1\] Small LM Implementation 

Additional Requirements 

● \[B2\] Base Evaluation 

● \[B3\] Report (compare and discuss) ● \[B4\] Output on test and blind splits 

● \[A1\] Different prompting strategies ● \[A4\] Fine-tune small LMs for RAG 

55 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**Submission Files**  
**HW 2 \- Recap** Deadlines 

**If you take the exam in June** the deadline for HW2 is **May 31st**\!

57 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**HW 1 \- Submission Files** 1\. **Report**: follow the specific guidelines provided in the slides below 

2\. **Code**: Colab notebook with runnable code 

a. Well-formatted and well-commented 

b. Everything needs to be reproducible and ready to run 

3\. **Output files**: 

a. Submit the **JSONL files** for your implementation output(s) on **test** and **blind** sets b. Include `README.txt` explaining the contents of each JSONL file

58 Multilingual Natural Language Processing \- prof. Roberto Navigli 

**Report (1/3) MAX 2 PAGES** for  main part of the report 

*\+*   
● The report must be written in **ACL format** and properly structured ● We suggest using Overleaf for report creation 

● The report should include the following clearly separated sections: ○ **Introduction** (***VERY VERY VERY*** brief) 

No limit Appendix with  Images and Table

○ **Methodology**: justify and explain the methods you used to carry out the homework ○ **Experimental Setup:** explain your experimental setup (*how* you implemented what you  described before) 

■ **Only** here you give technical details on personalized data/organization/additions,  models, baselines, etc. \[do not provide setup information that is given by us, but  your own choices\] 

○ **Results**: present the results referencing tables and **commenting** them 

■ Highlight the experimental findings with comparison across systems/baselines ■ How you explain the (most notable/unexpected) results 

Use the Appendix **only** for figures, tables, pseudo code and additional, specific explanations.   
59 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**Report (2/3)** 

**MAX 2 PAGES** for  main part of the report *\+* 

No limit Appendix with  Images and Table

● Mixing content between sections or presenting information in an unclear or disorganized manner will result in a lower grade (Low-Pass) 

● All **images, tables, and results** must be clearly referenced and discussed in the  “Results” section. 

○ Tables and figures **should not be screenshots** (import images in `.pdf` for better rendering) 

60 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**Report (3/3)**  

● The **Methodology** should be detailed and clear enough to be understood by a reader with your knowledge of the topic 

○ Do not waste space by explaining to us the course core concepts (e.g., Tokenizers, Transformers, …) 

**MAX 2 PAGES** for  main part of the report *\+* 

No limit Appendix with  Images and Table

○ Write a concise description if what you’re using is not covered in the course and is something relatively new/not commonly used 

● **Appendix:** 

○ Use the Appendix to further elaborate on your choices, additional details and/or all the combinations you tried / everything worth mentioning that is not in the main body 

○ **Note:** the main body of the report shall contain ***ONLY*** the final work you’re presenting (i.e., *what worked, not all your trials*) 

■ Be **merciless** with what to include, what to put in the appendix, and what to NOT include   
61 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**Code** 

○ The code must be in **Colab notebooks,** runnable, and well formatted ■ If your code does not run, depending on severity you will get a Low-Pass or a Fail **at our own discretion** 

○ The code should be **commented** and **clear**

62 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**Output Files**

**●** All output files must be placed in the designated **shared folder** 

● Ensure that **access permissions** are properly set so that we can view and  download all necessary files 

● The output files must exactly match the **specified format** (see next slides) ● You need to provide outputs on both the **test set** and **blind set** 

● We **only need** your **RAG output files** from base requirement **\[B1\]** (no baseline or  Oracle outputs, but we **need to see them in the code**). 

63 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**Output Files** The **generated responses** must be stored in **JSONL format,** following this structure: 

`{` 

`"query_id": "4HZKjht3X13n",` 

`"retrieved_chunks": [11, 3, 8, 2, 17],` 

`"augmented_prompt": "Context: 1. France is a country in Western Europe. Its  capital is Paris...\nQuestion: What is the capital of  France?\nAnswer:",` 

`"generated_answer": "The capital of France is Paris.",` 

`}`

64 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**Output Files** The **generated responses** must be stored in **JSONL format,** following this structure: 

`{` 

`"query_id" →` The query ID from the dataset 

`"retrieved_chunks" →` The top-k retrieved chunks 

`"augmented_prompt" →` The full augmented prompt fed to the small LM 

`"generated_answer" →` The answer generated by the small LM 

`}`

65 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**Output Files** 

For the **LLM judge/manual annotation subset**, submit a **separate** JSONL file: 

`{` 

`"query_id": "4HZKjht3X13n",` 

`"retrieved_chunks": [11, 3, 8, 2, 17],` 

`"augmented_prompt": "Context: 1. France is a country in Western Europe. Its  capital is Paris...\nQuestion: What is the capital of  France?\nAnswer:",` 

`"generated_answer": "The capital of France is Paris.",` 

`"llm_judge_a": 0,` 

`"annotator_1": 1,` 

`"annotator_2": 1,` 

`}`

66 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**Output Files** 

For the **LLM judge/manual annotation subset**, submit a **separate** JSONL file: 

`{` 

`"query_id" →` The query ID from the dataset 

`"retrieved_chunks" →` The top-k retrieved chunks 

`"augmented_prompt" →` The full augmented prompt fed to the small LM 

`"generated_answer" →` The answer generated by the small LM 

`"llm_judge_a" →` Score from LLM judge A (remember, you can implement more judges\!) `"annotator_1" →` Score from first human annotator 

`"annotator_2" →` Score from second human annotator 

`}`

67 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**Output Files** 

If you have **multiple outputs** (e.g., from multiple models, different prompting strategies, …), provide a separate **JSONL file for each implementation**.

68 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**Output Files** 

Follow this **naming convention**: 

**● Test set results:** 

○ \[group\_name\]-all-test-\[model\_name\]-\[variant\].jsonl 

○ \[group\_name\]-judge-subset-\[model\_name\]-\[variant\].jsonl 

**● Blind set results:** 

○ \[group\_name\]-blind-\[model\_name\]-\[variant\].jsonl 

**Please**, use reasonable names for your `variant` suffix. 

In any case, submit also a `README.txt` file that tells us **exactly what each JSONL file represents**.

69 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**Submission guidelines**  
**Submission procedure \- VERY IMPORTANT\!\!** ⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠⚠

**1\.** Submit using the **submission form** 

**a.** You have to submit a Google Drive folder. **The folder must be shared with us (email specified on slide  10).** 

**ONLY ASSIGNMENTS SUBMITTED THROUGH THE SUBMISSION FORM WILL BE  ACCEPTED\!\!\!\!\!\!\!\!**\! 

If you share your homework with us in any other way, **we will not accept it**. 

71 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**Submission instructions** 

When submitting using the form: 

● Use your institutional email (**only one email \- and always** 

**the same email \- represents the group**) 

● Please write your group members with the same spelling 

● *Do not abuse* the additional notes field (one short line if 

needed, otherwise send us an email) 

● **Double check** that the files you are sharing are accessible 

from us\!

72 Multilingual Natural Language Processing \- prof. Roberto Navigli   
**Double check** that the files you are sharing are 

accessible from us\!  
**Plagiarism** 

**We will check for plagiarism both manually and automatically.** 

It is **not allowed** to: 

● Copy code or reports from other students/groups ● Share your code with other students outside your group ● Use LLMs to write code and the report 

Projects violating any of the above conditions will be **desk-rejected**

74 Multilingual Natural Language Processing \- prof. Roberto Navigli 

[image1]: <data:image/png;base64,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>

[image2]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADwAAAA8CAYAAAA6/NlyAAAGlUlEQVR4Xu2afWwTZRzHO2DoWCfoBmyLDoYIo2onsq5b1/XabmR/oExdjIwQI4kLiYnESCQm/jdeoxAUGAQ3oNuMiQEdTGRsMNc5E2cCJIghGDYhICagYsiG7d1VHp/f8/R6z13fkYZbet/ls3vernffu+ft7h6DQZcuXbomkjIYpP+ypDibzqbJe0ph+jcpmKZBpZ3hcx770FifyweM97kVjDHbWKjK/HNsm7Uj/OJpRIFB110MkhC9zhBCcBvwumIQLAf7wm/g8JXD1SNaNhwyCwbEXjsS258mCMcqkNhjw2FTbDqfReKAkzChDItg+FsOCd1WgniyGgn9DiQetUTniAXxcGFCtUE3rC2pq7QwwCERDCQDVHuNGK4y5y22LMo1Aeo8IvUdFk5UIfGAiRBIACgnQJvXgOG86VnGP45zN651OUYAY9bUTHUZA5iEkwRITwth6HySRBwMAoYP2UfUx0mN2LnAJEPzmwveI81ygPJu47zVYRc+7Qz/3eP+na2O0SA/xFycaECZs3gyE3agFGiptdC6ftX8t4C290t33Opx/Cl5AW587fht33rztnWNT64BuOcLnjMUzX4k11KSZ47F6yvqmn64+BMCli9dXFcWoYxMrnnWo9k5qTY8c3pWlm/AzbMGoYaxkyK21gF3+l231L8TUZZqd83Jy2MImDu/ZI46/8Eow7BuxfwmwesKEMAsO+IEgXT/gIsHml6c26D+lYhKU8PjCLi/htlOJ3kyMiYb1jUuWA2IXk7xTCAPtU4RG60HDBkJPsWlwnBh+ctux87RXwCu5doo13KVQYqz6WwaZvfVUcv2q5crmk9fB/hBZ0TDgtcdKMidlgOozyGqUmF44cqtze4OPwJqglt1nE1n06SwuYVHK/cMEcikCXdMfmwSmydARwVpteX5VoAceEb21IeLC7MLgHkFxojUL1/66neXriCgusJsKY5QRgLysrMyp6j8hQkb3iCdfE0Hjw1gOv0hajqVcYpPcWFMnwjonbYjBDD2fffbqH7XMHqtZYhw+tganM6hVXVPNADkwGln+PoR5wgkAuJgZGhVcRNIuZhlOTTcWtlLO5boUhr2I87jQ+X7/ATbATDEo4o2HP9UgidYcBio2u9D1lY/Ktp8m1D78XlUsMmHntnFo0U7KQWbxlFdbVkDnlNPAciB6cAcfDQk7UAOy7MrJep8JTC1jP/wwBqm7dGH8jbyhDkf+ZGznUf5m/xo5kaBMGujiLeYDQKh6EM/cuG7bttPKdvrQ9xBZbuHeNZjc5R9jrILx4ZP2pH4mZkgfFOJRHh66qRxIMBsJcTPS0NvPBKdSy9s3LqBrZ6uDnzCHrjT2Gww7mzHaSH8BIeHwsF+pIqzSM1BgkfT8op0w7JhAN5wfFlGEPrs5K2HFAcCzFYKi13lxCjFhf7qf+nOVk9XD8sWz1dMuKunqePCCFRJAE60DLfH4u38vbMNt+9W2gGCUYqADceo0qR94rsELwHIi4CeRLDRC6M0PIaNHWLBhplw1yFs+AJruKKVR0/toCwg+JktG5bylXHYz9pK73JShoUTNhTYv5Dwr2qrTpPCwkHT/6zSPK7GPmTHnQ/hwL0BTQF+SzfMKmz4GcD0cyoctG1jAqc4ipQXDId+A5u+fDgBw6pxuHS3Hw9JAoEMP0kjIPPuBKr06OHqn+NPPGoQ760l0K8R4WVCZQe5u0N7qrqTGoc7YdzF42mbBH9PQK8e9w5Peyhz8rzCnBwZIwONL6+ve8E7eh0BdlupSc5j96Hh4kKjMXPKpLjPYYo7rJ5Chqp6khCTce5w2hlORKl4PCxZuSX0eAgnmgpgTMYTjyL1seMqFYbzlyyzV24+c5py9tz95QzB8kHf0clTs8NfxsdTKgw/QMXuTUFg+NSv4wjQDU80lRTNKFxWmW+jzI7I2qa6tT9eHEbAGw1LXllWEV5GJt/2+Exjrvo4mtHtPtdNmEzQZQtRIHluAv0GFR14D3y+s3pYfRzNCMzInyboG4vQBzKSJ8djIV8cLji1jN9UHojSznDYG49e+YM4WfpwvJLG4YkoClr5IJ6Qwh4P2SUPpxxIgDUf6iUODJAnaGjJQ1yp7zAsahG7yxPnaDk2XakbnhCGSceF23DAY0oKsjAtzLBGFYix9FC9nCESofKwb/CiYcOX1MfRjIZbq46P4ckHMN7nJowliWKfXvfNL5rL9mq2SksLfuEv/CSlOJvOprH7qOMaVdoZ1qVLl66JpP8Alvg6VKh+6twAAAAASUVORK5CYII=>

[image3]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFUAAAAlCAYAAAAz16WbAAAJtElEQVR4Xu2aCVBV1xnHn2laaTPTNGk73dJ2OkmbtE070yVNOjV2Om3iZIS4a6JJqolVUJEdRFEQFFkMCDxkl01W2WVHUfZFHu/x4MHzsQsKCihhCbv2+z84cDnvIUp0pkyfM7/Be+853znf/37nnO+c+0T6hmYiS7czfwHlMnlCwTVJZH75tXNA0dR8pa6x+erGg1Z6QN/ITKRjcUTmrp5/br7RKQGfHnH8qb6hqWit0TQG+8yfqZQrUrdb2n0X8JV1aEcn6lNAVCyRxZ7wCzEA+iQkX+CEX7DBNvPDzwP+2YeWR14MSUi1MHQ49SvAPzdz8fiTV0TMzpP+IQbAJShsk0dY1Ed2Z87+A7y/z+IZlNtjf/Jl4BYSsc05MHSDW3D4FrCWXvDZ6At76P9bgXNA6LpTgaEb3c9FfuB9PnYXQCAYHXd5LehC8kFwhtrbYXX0e3xfzF083wB+sQmGXpGxu477Br0Hjnr7/ZNsboDthfjY5tgPhLasT3v/1YfaBnw7QNTYfqPSQRywBvAP1Qgil3+27oDFs2Pj48OYhwFEED7fbGrzXFjyRav79x88AB5h57d7R8Z+WtfYdAWgbbyYLVQOZBQU+0xNTU1auXu9CWDvMzunn3d0ddeBakVDtp2X37vHfPzXJOfluwHPiOiPab5f6RUZsxPcp4YkioYMvq+bTWy+BUKT0ixzissCPrQ48gKIuphlJ46K+4ynWqHMAOTfl4YOzvMChgJjB9oBth7it/m2RKXSmgud3bfrwQEnt9/wwjwMvOGunl4VNTwCdljZaUSIE0U6E/UDi8Mv4N66/RbPgq6ensaUS1fd0SbwjY7fPTo2NsKumQ1FY/MVQGIEsXsfWR/9Pjg04xSNijfA7d6+FjhLUXsA8P6gP/SiD7Fr/jnAixweGfkCUFlLBJawfHlNbVLP3butoLCqOoq3oRNVi79fWVSaH95iomDooYKDOHANMDAyW8E3yAyDWlXjZXMXjz/2DwzeBqFcBwCceECCAiYqo6RaFlchr0sViop+PIqoa2dASohrJmpCziU3CpR4DFtAgfJbvj9CUXngc41SladsaS0G79NiLXwOwZvaOyppjt8MxscnRvByhWWo82Yi01MefwDSemX2/el/6vmi/WaX3OZzn7/xThqfcH8d1Kqa8nGfou00uHWnR6XPvQhtojJ7Dc2tRbGZOQ5LEZVHKCq18507fXfbQGvnLdkGY6uVwv5oE5W16R+baESjZZgW3l8CvlxSXr4rrQu71htbfgP0Dw7eCUtOtxKWmTbIIKNmJG5BJS08xMTk5Nj4xMQoLRpvAXVkEOScP6DVfCMic7+j668B3gYtIu8IGxCKeszb/1/o6Pm0TFvQ0nGzWphVLCZqR/fthtySsiBwNiZhL2DlhKLimqaFVWByanIiLb/Ag9lcSNT/HD3xC/Dl6OhASEKKiXrECfqwycT6m4ACR7nxoLUeghGkXL56mqbAJgMj8xUAZXWizvDERdVgxiAaae28KaU5KgGgUxhafff6O0GlvC6poqY2gdHX/0VnqVSuLsecFYqKPDUmI8eB8tGtYAMNH3SMtbuYqBCTFrgVgOY6EWCpHi8qc5qmF3taK6bsfQLeAY5aRKVNzgqW5imaWgqw6eE1YakWpXa15QKfacpMn6JgshcHvAtQVlPQeZiKMBlfb2svA3D0XGKaeXR69jEw7fycA8hDKbrH/23r8CMAG9rm1IVYTNRHnVOF90n4r9U3tRT29fffBJgP+dWfsgTjkdHRQYBNCG8biyEFVzXYa+/8Msvb1VB9sl+ABR5AB43O8cYC4pL2ZxWV+gGshBT+13cePv4TwJenYbFyYGioNyo92w4g2p+2qBg5cGQhUQHtun42ODx8F9wbGOgSikoivUJiDgXGJ+0HwnYZtp7it2UNqlyg7Tk2AwgmAF00CsxDJ6qaxxb1XGKqySeH7H8IWAXmlPFJ99+1dnRKdh0+/hLA+QDNoym800KwKPTcvdcOMPSepKh5JeXB08/m+ni5rDIEfx8mKoKD5ZVYTCEq5k3Q0NxSNDA4dMcrIuYT4BocvsXpbPBaW0/f1eDgydO/p7kz2TUofBPQsG2EYLLSGxga7gW0ZtiLHHwD3yuqksaAMmlN3KXSimDax0eAzMIS8U5bhx8zB5Jy851tPXxXqxNuwQIjZB9lAaq2GxUAO7TDnuK/I58FtPd+ji8vhHZo66vrlVm8qNSnIECbjbzsolJxFvWrXCa/AKoU9Wkou9/J9XXgfT52N28XMJu0Wru7BIVvpeh9CeBswjf6giG90L2AotU4PCXdJj477yTIKirxK5JIY9cdsPg64O2qIS3isvIcATYe8xpkjswtPjOO4e9MhPA7Jp65SJpvVyjSQixUbva+gDm7ZprXWmzP2RL49QQR+qlxY/paJ+rjIvRT46GOr47GjeUAPwK0nfXOLzM3+lhUa4v4haJYWF6z3ow9QXkNA//rwAFaVCO7e3pVoKn9RuV2K22feuCoqUiiaEjFATdlMVUgLjP32EHKalRt7aUAR54dXbfrqurqUwF2V7wtHB5hFwWULW0lcqUqV9qgzAS0IZCVyeSJhz73WQXQP41OLwfQ8UtllBEQlKw9QJrHRNRWtlgiixdHx+8BLGvZbGqjB3AaRxlHzmwka2kP4EgQ0I53/GJ+oReLUEoTn6cX5TA5OTkBnAPOrdOovBzQifqUIEEDQf/AQDeE8Y9LNAL8/AaKqqrjfKLidgN2bz3lnAB1pfXKzIfl3mpglyBRx9LyC88In6HN661tpaDt5i2ZZuVlAhM1LDnNGidpY2PjwwAn/XzEPYKo6doWnHk8RNSZ/gQD2gr3aVZeJjBRaQdkYnTc5VV2ykSRUsP/mmYxUStq6tS7sqWKipdIU1AqqFM1XdGsvEzQifoUEIqKa5/zcbsADkwyCoq9hSI9gqgpszmolrbU8KLOXKMNWw+fVfRCB4Cth3i1ZuVlAi8qc7JIIo2GsE5+wWsBokibqJtMrFeCpYh6rVaBqEwE8uuNeZV0PfvJyXCZ5qlAQ9QZtpnbfru7t7eZfTbHkaY2UbeYHtIDSxEVkcpGgrYpQ+PGckEn6lNgIVGBpbvXm+wkXtZwPadYIo1fqqiz5wqcqHw5IRo3lgsPExXRE5GaYQMg2ujY2NDjioofYAAcnKvv/b+LCnAwAmqUqlz8kGsRUWd/esTY5+jyGki/WuStrqMTVSfqkrh4pfA0oOGp9WMcAwsVjv4c/YL1Abu/ycRGD9CzBhzfVdbWJYOKGnmiRFF/sbO7WwFoClF/eWVi3+nrawxJTDXj2xHyX69Wv7K54KDEAAAAAElFTkSuQmCC>

[image4]: <data:image/png;base64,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>

[image5]: <data:image/png;base64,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>

[image6]: <data:image/png;base64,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>

[image7]: <data:image/png;base64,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>

[image8]: <data:image/png;base64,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>

[image9]: <data:image/png;base64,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>

[image10]: <data:image/png;base64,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>

[image11]: <data:image/png;base64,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>

[image12]: <data:image/png;base64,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>