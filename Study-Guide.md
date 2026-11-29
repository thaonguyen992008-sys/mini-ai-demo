<h1 align="center">AI Overview – Study Guide</h1>

<p align="center"><em>From basic concepts to future applications</em><br><b>Team 旺仔牛奶 (Wangzai Niunai)</b></p>

<p align="center"><img src="images/study-guide/p01-cover-ai-ml-dl.png" alt="AI, Machine Learning and Deep Learning as nested circles" width="300"></p>

<p align="center"><em>Cover figure – AI, Machine Learning and Deep Learning: the three ideas this guide is built around.</em></p>

| | |
|---|---|
| **Module** | AI Overview (9 topics) |
| **Target learners** | Beginners and non-computer-science students |
| **Study time** | About 14–18 hours in total (1.5–2 hours per topic) |
| **Inside** | 9 topics · diagrams and illustrations · "In plain words" boxes · worked examples and case studies · self-checks after every topic · glossary · practice exam with answers · study checklist |
| **Companion resources** | [Test Bank](Test-Bank.md) · [Topic notes (docs/)](docs/) · Slides: `旺仔牛奶_Stage3_FinalPPT.pptx` · Video tutorial |
| **Prepared by** | Team 旺仔牛奶 |
| **Version** | Stage 3 final – this Markdown file is the source of `pdf/AI-Overview-Study-Guide.pdf` |

> **Note on section numbers.** Section numbers in this guide (for example **4.7**) are the ones cited in the Test Bank answer key.

## Contents

- [Project Overview](#project-overview)
- [Learning Roadmap](#learning-roadmap)
- [Topic 1 · Introduction to AI](#topic-1--introduction-to-ai)
  - [1.1 What Is Artificial Intelligence?](#11-what-is-artificial-intelligence)
  - [1.2 What Can AI Systems Do?](#12-what-can-ai-systems-do)
  - [1.3 AI, Automation and Robotics](#13-ai-automation-and-robotics)
  - [1.4 Main Subfields of AI](#14-main-subfields-of-ai)
  - [1.5 The Life Cycle of an AI System](#15-the-life-cycle-of-an-ai-system)
  - [1.6 Why Context Matters](#16-why-context-matters)
- [Topic 2 · History and Development of AI](#topic-2--history-and-development-of-ai)
  - [2.1 Early Ideas and Foundations](#21-early-ideas-and-foundations)
  - [2.2 Alan Turing and the Imitation Game (1950)](#22-alan-turing-and-the-imitation-game-1950)
  - [2.3 The Dartmouth Workshop (1956): AI Gets Its Name](#23-the-dartmouth-workshop-1956-ai-gets-its-name)
  - [2.4 Early Successes: Symbolic AI and Expert Systems](#24-early-successes-symbolic-ai-and-expert-systems)
  - [2.5 The AI Winters](#25-the-ai-winters)
  - [2.6 The Rise of Machine Learning and Deep Learning](#26-the-rise-of-machine-learning-and-deep-learning)
  - [2.7 Transformers and Generative AI](#27-transformers-and-generative-ai)
- [Topic 3 · Types and Capabilities of AI](#topic-3--types-and-capabilities-of-ai)
  - [3.1 Two Ways to Classify AI](#31-two-ways-to-classify-ai)
  - [3.2 Artificial Narrow Intelligence (ANI)](#32-artificial-narrow-intelligence-ani)
  - [3.3 Artificial General Intelligence (AGI)](#33-artificial-general-intelligence-agi)
  - [3.4 Artificial Superintelligence (ASI)](#34-artificial-superintelligence-asi)
  - [3.5 Capability Is Not Consciousness](#35-capability-is-not-consciousness)
  - [3.6 A Framework for Evaluating Capability Claims](#36-a-framework-for-evaluating-capability-claims)
- [Topic 4 · Machine Learning](#topic-4--machine-learning)
  - [4.1 What Is Machine Learning?](#41-what-is-machine-learning)
  - [4.2 Data, Features and Labels](#42-data-features-and-labels)
  - [4.3 The Machine Learning Workflow](#43-the-machine-learning-workflow)
  - [4.4 Supervised Learning](#44-supervised-learning)
  - [4.5 Unsupervised Learning](#45-unsupervised-learning)
  - [4.6 Reinforcement Learning](#46-reinforcement-learning)
  - [4.7 Overfitting, Underfitting and Generalization](#47-overfitting-underfitting-and-generalization)
  - [4.8 Measuring Performance: Accuracy, Precision and Recall](#48-measuring-performance-accuracy-precision-and-recall)
  - [4.9 Machine Learning in Everyday Life](#49-machine-learning-in-everyday-life)
- [Topic 5 · Deep Learning and Neural Networks](#topic-5--deep-learning-and-neural-networks)
  - [5.1 What Is Deep Learning?](#51-what-is-deep-learning)
  - [5.2 The Artificial Neuron](#52-the-artificial-neuron)
  - [5.3 Layers and Activation Functions](#53-layers-and-activation-functions)
  - [5.4 How Neural Networks Learn](#54-how-neural-networks-learn)
  - [5.5 Learning Features Layer by Layer](#55-learning-features-layer-by-layer)
  - [5.6 Common Network Architectures](#56-common-network-architectures)
  - [5.7 Applications and Limitations](#57-applications-and-limitations)
- [Topic 6 · Generative AI and Large Language Models](#topic-6--generative-ai-and-large-language-models)
  - [6.1 What Is Generative AI?](#61-what-is-generative-ai)
  - [6.2 Tokens: How LLMs See Text](#62-tokens-how-llms-see-text)
  - [6.3 How LLMs Are Built](#63-how-llms-are-built)
  - [6.4 Next-Token Prediction – and Why Fluent Is Not the Same as True](#64-next-token-prediction--and-why-fluent-is-not-the-same-as-true)
  - [6.5 Common Generative AI Tools and Uses](#65-common-generative-ai-tools-and-uses)
  - [6.6 Writing Effective Prompts](#66-writing-effective-prompts)
  - [6.7 Hallucinations and How to Verify Output](#67-hallucinations-and-how-to-verify-output)
  - [6.8 Using Generative AI Safely and Responsibly](#68-using-generative-ai-safely-and-responsibly)
- [Topic 7 · Real-World Applications of AI](#topic-7--real-world-applications-of-ai)
  - [7.1 The Application Canvas: Six Fields](#71-the-application-canvas-six-fields)
  - [7.2 Education](#72-education)
  - [7.3 Healthcare](#73-healthcare)
  - [7.4 Business, Finance and Customer Service](#74-business-finance-and-customer-service)
  - [7.5 Transportation and Manufacturing](#75-transportation-and-manufacturing)
  - [7.6 Agriculture and Environment](#76-agriculture-and-environment)
  - [7.7 Entertainment and Everyday Life](#77-entertainment-and-everyday-life)
  - [7.8 AI as a Sociotechnical System](#78-ai-as-a-sociotechnical-system)
- [Topic 8 · Benefits, Risks and AI Ethics](#topic-8--benefits-risks-and-ai-ethics)
  - [8.1 Benefits and Opportunities](#81-benefits-and-opportunities)
  - [8.2 Limitations and Risks](#82-limitations-and-risks)
  - [8.3 Algorithmic Bias and Fairness](#83-algorithmic-bias-and-fairness)
  - [8.4 Privacy and Security](#84-privacy-and-security)
  - [8.5 Transparency and Explainability](#85-transparency-and-explainability)
  - [8.6 Accountability](#86-accountability)
  - [8.7 Meaningful Human Oversight](#87-meaningful-human-oversight)
  - [8.8 The Ethical Review Checklist](#88-the-ethical-review-checklist)
  - [8.9 Rules and Governance](#89-rules-and-governance)
- [Topic 9 · The Future of AI](#topic-9--the-future-of-ai)
  - [9.1 Emerging Trends](#91-emerging-trends)
  - [9.2 AI Agents](#92-ai-agents)
  - [9.3 AI and the Future of Work](#93-ai-and-the-future-of-work)
  - [9.4 Education and Creativity](#94-education-and-creativity)
  - [9.5 The AGI Debate](#95-the-agi-debate)
  - [9.6 Human–AI Collaboration and AI Literacy](#96-humanai-collaboration-and-ai-literacy)
  - [9.7 A Framework for Evaluating Predictions](#97-a-framework-for-evaluating-predictions)
- [Learning Materials and Activities](#learning-materials-and-activities)
- [Further Learning and Study Tips](#further-learning-and-study-tips)
- [Glossary of Key Terms](#glossary-of-key-terms)
- [Comprehensive Practice Exam](#comprehensive-practice-exam)
- [Final Study Checklist](#final-study-checklist)
- [References and Further Reading](#references-and-further-reading)

---

## Project Overview

### Project Purpose

This guide makes Artificial Intelligence accessible to beginners through plain-language explanations, diagrams, worked examples, case studies, self-check questions and ethical reflection. It is written for self-study and for use alongside the AI Overview slides and the Balanced Test Bank.

### Target Learners

- **Who:** students and beginners interested in AI, including learners with no background in programming or computer science.
- **Starting point:** learners have used familiar AI tools (such as ChatGPT or Gemini) but do not yet understand how AI works, why it sometimes fails, or how to judge it.
- **Goal:** master the core ideas well enough to use AI effectively and responsibly in study, work and daily life.

### Learning Objectives

By completing this study guide, learners will be able to:

- **Define** Artificial Intelligence (AI) and explain its core subfields.
- **Distinguish** between AI, Machine Learning (ML) and Deep Learning (DL).
- **Trace** key historical milestones and explain periods of growth and setback (AI winters).
- **Differentiate** capability-based concepts: Narrow AI, AGI and ASI.
- **Explain** how ML models learn from data, features, labels and training, and how they are evaluated.
- **Describe** the structure of artificial neural networks and how Deep Learning processes complex data.
- **Describe** Generative AI and Large Language Models (LLMs), including tokens, next-token prediction and effective prompting.
- **Evaluate** real-world AI applications in education, healthcare, business, transport, agriculture and everyday services using a structured framework.
- **Analyze** ethical issues such as bias, privacy, hallucinations and accountability using a seven-item ethical review checklist.
- **Critically assess** emerging trends and predictions using evidence-based reasoning.

### How to Use This Guide

| Box | What it gives you |
|---|---|
| IN PLAIN WORDS | An everyday comparison that explains the topic before the details. |
| KEY IDEA | The one sentence to remember from a section. |
| EXAMPLE | A worked example or case study that applies the idea. |
| WATCH OUT | A common misconception or mistake. |
| CHECK YOUR UNDERSTANDING | Short questions at the end of each topic. Answers are in the topic text; try them before moving on. |
| LEARNING OUTCOME | What you should be able to do after the topic. |

Section numbers (for example **4.7**) are used throughout the Test Bank answer key, so you can jump straight to the part of the guide that explains each answer.

## Learning Roadmap

The nine topics are arranged in three stages. **Foundations** explain what AI is and where it came from; **How AI learns** opens the "black box"; **AI in society** looks at uses, risks and the future. Each topic builds on the ones before it.

![Figure](images/study-guide/p05-01.png)

*Figure 0.1 – The nine topics of the AI Overview module, in study order.*

| Topic | Core question | Suggeste d time | Key figures |
|---|---|---|---|
| 1. Introduction to AI | What is AI, and how is it different from ordinary software? | 1.5 h | 1.1 – 1.3 |
| 2. History & Development | How did AI get here, and why did progress stall twice? | 1.5 h | 2.1 |
| 3. Types & Capabilities | What can today's AI do, and what is still theoretical? | 1.5 h | 3.1 |
| 4. Machine Learning | How do machines learn from data, and how do we test them? | 2.5 h | 4.1 – 4.5 |
| 5. Deep Learning | How do neural networks work and learn? | 2 h | 5.1 – 5.6 |
| 6. Generative AI & LLMs | How do chatbots produce text, and how do we use them well? | 2 h | 6.1 – 6.4 |
| 7. Real-World Applications | Where is AI used, and how do we analyze a use case? | 1.5 h | 7.1 |
| 8. Benefits, Risks & Ethics | What can go wrong, and how do we use AI responsibly? | 2 h | 8.1 – 8.3 |
| 9. The Future of AI | What is coming next, and how do we judge predictions? | 1.5 h | 9.1 – 9.2 |

## Topic 1 · Introduction to AI

*What AI is, what it can do, and how it differs from ordinary automation.*

> **IN PLAIN WORDS**
>
> Think of two kitchen helpers. A **timer** rings when you tell it to: it follows one fixed rule. A helper who **watches what you cook** for weeks and then suggests dishes you will probably like is learning from examples. That second helper is much closer to what we call AI.

**Overview.** This topic introduces what Artificial Intelligence means, what AI systems can do, how they differ from traditional rule-based software, and why the same technology can be harmless in one setting and high-stakes in another.

### 1.1 What Is Artificial Intelligence?

**Artificial Intelligence (AI)** is the field of computer science that builds systems able to perform tasks that normally require human intelligence, such as recognizing images, understanding language, making predictions, recommending options and supporting decisions.

Most AI is **software**. It runs inside phones, websites, cars and hospital equipment. A robot may use AI, but AI does not need a body: the spam filter in your email and the subtitles on a video are AI too.

> **KEY IDEA**
>
> AI is a set of techniques for building systems that perform intelligent tasks. It is not the same thing as a human-like robot, and it does not imply feelings or consciousness.

### 1.2 What Can AI Systems Do?

| Capability | What it means | Everyday example |
|---|---|---|
| Perception | Recognize objects, faces, sounds or text from sensor data | Face unlock on a phone; reading a car number plate |
| Language processing | Understand, translate or produce human language | Machine translation; chatbots; voice assistants |
| Prediction | Estimate an unknown or future value from patterns in data | Arrival-time estimate in a map app; weather forecasts |
| Recommendation | Rank options a person is likely to want | Suggested videos, songs or products |
| Planning & decision support | Choose a sequence of actions or advise a human decision | Route planning; flagging a suspicious bank payment |

### 1.3 AI, Automation and Robotics

These three terms overlap but are not the same:

- **Rule-based automation** follows fixed instructions written by people ("IF time = 7:00 THEN ring"). It does not learn, and it behaves the same way every time.
- **Data-driven AI** learns patterns from examples, so it can handle new cases that nobody wrote a rule for (for example, a new spam email it has never seen).
- **Robotics** is about machines that sense and act in the physical world. A factory arm repeating one movement is a robot without AI; a warehouse robot that recognizes parcels with a camera uses AI.

![Figure](images/study-guide/p07-02.png)

![Figure](images/study-guide/p07-03.png)

*Left: factory robot arms repeat pre-programmed movements – robotics without AI. Right: a warehouse robot that uses a camera to recognize boxes – robotics that may use AI.*

![Figure](images/study-guide/p07-04.png)

*Figure 1.1 – In traditional programming people write the rules; in machine learning the computer derives the rules (the model) from examples and answers.*

|  | Rule-based automation | Data-driven AI |
|---|---|---|
| How it works | Follows hand-written IF–THEN rules | Learns patterns from data |
| Handles new situations? | Only those the rules anticipated | Often, if they resemble the training data |
| Explainability | Easy: read the rules | Harder: patterns are spread across many parameters |
| Typical failure | Breaks when a case falls outside the rules | Makes confident mistakes on unfamiliar data |
| Examples | Alarm clock, calculator, kitchen timer | Spam filter, face unlock, recommendations |

![Figure](images/study-guide/p08-05.png)

*AI development (learning from data) compared with traditional software development (writing instructions).*

### 1.4 Main Subfields of AI

![Figure](images/study-guide/p08-06.png)

*Figure 1.2 – Major subfields of AI. Real systems usually combine several of them.*

- **Machine Learning** – learning patterns from data (Topic 4). Most modern AI is built this way.
- **Natural Language Processing (NLP)** – working with human language: translation, summarizing, chatbots.
- **Computer Vision** – understanding images and video: medical scans, self-driving perception.
- **Speech** – turning speech into text and text into natural-sounding speech.
- **Robotics** – combining perception, planning and movement in the physical world.
- **Planning & reasoning** – searching for good sequences of actions, scheduling and logical inference.

### 1.5 The Life Cycle of an AI System

![Figure](images/study-guide/p09-07.png)

*Figure 1.3 – An AI system is never "finished": it is monitored and updated after deployment.*

1. **Identify the task or problem** – what should the system do, for whom, and is AI the right tool?
2. **Choose an approach and gather data or define rules** – collect representative data, or write rules for simple cases.
3. **Build, test and evaluate** – train the model and measure it on data it has never seen.
4. **Deploy in a real context** – connect it to the people, workflows and interfaces that will use it.
5. **Monitor, handle failures and update** – the world changes, so performance must be checked and the system improved.

### 1.6 Why Context Matters

An AI system cannot be judged in isolation. Evaluate it against its **purpose**, its **input data**, its **operating environment**, its **users** and the **consequences of errors**. The same accuracy can be excellent for one task and unacceptable for another.

|  | Movie recommender | Hospital triage support |
|---|---|---|
| Purpose | Suggest something enjoyable to watch | Help decide which patients are seen first |
| Cost of an error | A boring evening | Delayed treatment; possible harm to health |
| Who is affected | One viewer | Patients, families, clinicians |
| Oversight needed | Low: the user simply skips | High: clinicians must review and can override |
| Evaluation | Do people watch and enjoy the suggestions? | Safety, fairness across patient groups, clinical evidence |

> **EXAMPLE · Case study A streaming recommendation engine vs. a digital countdown timer.** The timer follows one fixed rule (ring when the count reaches zero): it is rule-based automation. The recommender learns from millions of viewing histories which films similar viewers enjoyed and updates its suggestions as you watch: it is data-driven AI. Only the second one can surprise you with a good suggestion – or a strange one – because its behaviour comes from data rather than from a rule a person wrote.

> **CHECK YOUR UNDERSTANDING**
>
> - Give one example of AI that has no physical body.
> - Is a calculator AI? Explain using the idea of rules vs. learning.
> - Why should a medical AI be evaluated more strictly than a music recommender?

> **LEARNING OUTCOME**
>
> Learners can define AI, describe its main capabilities and subfields, distinguish it from rule-based automation, and explain why context determines how an AI system should be judged.

## Topic 2 · History and Development of AI

*From Turing’s question in 1950 to today’s chatbots.*

> **IN PLAIN WORDS**
>
> AI history is like a **rollercoaster**: big excitement, disappointing drops (the “AI winters”), and then a steep climb when three things arrived together – lots of data, powerful computers and better learning methods.

**Overview.** AI did not appear suddenly with chatbots. It has a 70-year history of big ideas, bold promises, disappointments and breakthroughs. Knowing this history helps you judge today's claims more calmly.

![Figure](images/study-guide/p11-08.png)

*Figure 2.1 – Key milestones in AI history. Shaded bands show the two "AI winters".*

### 2.1 Early Ideas and Foundations

- People imagined thinking machines long before computers, from myths of mechanical servants to clockwork automata.
- In 1843, **Ada Lovelace** wrote about Charles Babbage's Analytical Engine and noted that it could only do what it was ordered to do – an early statement of the "can machines be original?" debate.
- In 1943, **Warren McCulloch and Walter Pitts** described a simple mathematical model of a neuron – the distant ancestor of today's neural networks.

### 2.2 Alan Turing and the Imitation Game (1950)

In his 1950 paper *Computing Machinery and Intelligence*, **Alan Turing** replaced the vague question "Can machines think?" with a practical test, the **Imitation Game**, now called the **Turing Test**: a human judge chats in text with a hidden machine and a hidden person. If the judge cannot reliably tell which is which, the machine has shown human-like conversational behaviour.

![Figure](images/study-guide/p12-09.png)

*Alan Turing and the question that opened his 1950 paper: “Can machines think?”*

> **WATCH OUT**
>
> Passing a conversation test shows that a system can *imitate* human answers. It does not prove that the system understands, has feelings or is conscious.

### 2.3 The Dartmouth Workshop (1956): AI Gets Its Name

The term "artificial intelligence" was introduced in a 1955 proposal by **John McCarthy, Marvin Minsky, Nathaniel Rochester and Claude Shannon** for a summer research project at Dartmouth College in 1956. The workshop is regarded as the birth of AI as an academic field. Its organizers were very optimistic: they expected major progress within a single summer.

![Figure](images/study-guide/p12-10.png)

*Researchers associated with the 1956 Dartmouth Summer Research Project, including John McCarthy, Marvin Minsky and Claude Shannon.*

### 2.4 Early Successes: Symbolic AI and Expert Systems

- **Symbolic AI** (1950s–1980s) represented knowledge as symbols and logical rules and solved problems by search: proving theorems, playing checkers, solving puzzles.
- **1958 – the Perceptron:** Frank Rosenblatt built an early learning machine that adjusted its own weights.
- **1966 – ELIZA:** Joseph Weizenbaum's chatbot imitated a therapist using simple pattern-matching. Many users felt it understood them, although it did not.
- **1980s – expert systems:** programs that encoded the rules of human experts (for example, configuring computer orders or suggesting diagnoses) became a commercial boom.

### 2.5 The AI Winters

An **AI winter** is a period when funding and enthusiasm for AI fall sharply because results did not match the hype. There were two major winters:

| Period | What happened | Why |
|---|---|---|
| About 1974–1980 | Governments cut research funding (for example after the 1973 Lighthill report in the UK). | Early programs worked only on toy problems; computers were slow and memory was tiny. |
| About 1987–1993 | The expert-system market collapsed; specialised AI hardware stopped selling. | Expert systems were expensive to build and maintain and broke on cases outside their rules. |

> **KEY IDEA**
>
> AI history moves in cycles of hype and correction. Ask what a system can do today, with evidence, rather than what it is promised to do.

### 2.6 The Rise of Machine Learning and Deep Learning

- **1986:** the **backpropagation** method for training multi-layer neural networks was popularized by Rumelhart, Hinton and Williams.
- **1997:** IBM's **Deep Blue** defeated world chess champion Garry Kasparov – using massive search, not learning.
- **2000s:** the internet produced huge datasets, and graphics processors (GPUs) made training much faster.
- **2012: AlexNet**, a deep neural network, won the ImageNet image-recognition competition by a large margin, starting the deep learning boom.
- **2016:** DeepMind's **AlphaGo** beat Go champion Lee Sedol, combining deep learning with reinforcement learning.

### 2.7 Transformers and Generative AI

In 2017, the paper *Attention Is All You Need* introduced the **Transformer** architecture, which processes all words in a passage in parallel and learns which words should "attend" to each other. Transformers made it practical to train very large language models. When **ChatGPT** was released in November 2022, generative AI reached hundreds of millions of everyday users within months, followed by many other assistants and image, audio and video generators.

| Driver of progress | Then (1950s–1980s) | Now (2010s–today) |
|---|---|---|
| Data | Small, hand-entered | Huge digital collections of text, images and records |
| Computing power | Slow machines with little memory | GPUs and data centres |
| Algorithms | Hand-written rules and search | Deep neural networks, Transformers, reinforcement learning |

> **CHECK YOUR UNDERSTANDING**
>
> - What did the Turing Test measure, and what did it not measure?
> - Why is the 1956 Dartmouth Workshop important?
> - Name two causes of the AI winters.
> - Which three factors made the deep learning boom possible after 2010?

> **LEARNING OUTCOME**
>
> Learners can describe the major stages of AI development, place key milestones on a timeline and explain why AI went through periods of growth and setback.

## Topic 3 · Types and Capabilities of AI

*What today’s AI can really do, and what is still theory.*

> **IN PLAIN WORDS**
>
> Today’s AI is like a brilliant **specialist**: a chess grandmaster who cannot cook dinner. AGI would be an **all-rounder** as flexible as a person; ASI would be an all-rounder better than everyone. Only the specialist exists today.

**Overview.** Headlines often mix up what AI can do today with what it might do one day. This topic gives you the vocabulary to separate the two and a framework to test capability claims.

### 3.1 Two Ways to Classify AI

- **Capability-based** (how broad is the intelligence?): Narrow AI, General AI, Superintelligence.
- **Technique-based** (how is it built?): rule-based systems, machine learning, deep learning, reinforcement learning, and so on.

The two are independent. "Narrow AI" says what *scope* of tasks a system handles; it does not tell you what code or algorithm is inside. A narrow chess program could be rule-based or a deep neural network.

Some textbooks also use a **functionality-based** classification:

| Type | Description | Status |
|---|---|---|
| Reactive machines | Respond to the current input only; no memory of the past | Exist (e.g. Deep Blue) |
| Limited memory | Use recent data or training data to decide | Exist (most modern AI) |
| Theory of mind | Would model other agents' beliefs and emotions | Research idea |
| Self-aware | Would have its own consciousness | Hypothetical |

### 3.2 Artificial Narrow Intelligence (ANI)

**Narrow AI** (also called *weak AI*) is designed for one task or a bounded domain: spam filtering, face recognition, translation, playing Go. **Every AI system in real-world use today is Narrow AI**, including impressive chatbots, because each is trained for particular kinds of tasks and fails in predictable ways outside them.

### 3.3 Artificial General Intelligence (AGI)

**AGI** is a theoretical AI that could learn and perform most intellectual tasks a human can, and transfer skills flexibly to unfamiliar problems. There is no agreed definition or test for AGI, and experts disagree strongly about whether and when it might be built.

### 3.4 Artificial Superintelligence (ASI)

**ASI** is a hypothetical AI that would exceed the best human abilities in virtually every field. It is discussed mainly in long-term safety and policy debates: if such systems were ever possible, how could humans keep them aligned with human values?

![Figure](images/study-guide/p16-11.png)

*The three stages of AI capability: narrow, general and super.*

![Figure](images/study-guide/p16-12.png)

*Figure 3.1 – Capability levels. Only Narrow AI exists today; AGI is theoretical and ASI hypothetical.*

### 3.5 Capability Is Not Consciousness

A system can produce fluent, emotional-sounding language without having experiences or feelings. People tend to attribute understanding to anything that talks like a person – the so-called **ELIZA effect**. Capability (what a system does) and consciousness (whether anything is experienced) are separate questions.

### 3.6 A Framework for Evaluating Capability Claims

1. **Specify the task:** what exactly can the system do?
2. **Check the conditions:** does it work only with prepared inputs, or in varied real-world settings?
3. **Check reliability:** does it succeed consistently, or only on selected examples?
4. **Check transfer:** can it apply its skills to new tasks and unfamiliar contexts?
5. **Check autonomy and oversight:** what can it decide alone, and where do humans stay involved?
>
> **EXAMPLE · Applying the framework Claim:** "Our AI reads chest X-rays as well as a doctor." **Task:** detecting specific findings on chest X-rays – not diagnosing patients overall. **Conditions:** tested on images from which hospitals and machines? **Reliability:** measured on how many cases, and for which patient groups? **Transfer:** it cannot read other scan types. **Oversight:** a radiologist should confirm results. Verdict: a useful Narrow AI tool, not a replacement for a doctor.

> **CHECK YOUR UNDERSTANDING**
>
> - Why is a powerful chatbot still classified as Narrow AI?
> - Does the label "Narrow AI" tell you whether a system uses deep learning? Why or why not?
> - Use the five-step framework on the claim "This app can translate any language perfectly".

> **LEARNING OUTCOME**
>
> Learners can distinguish ANI, AGI and ASI, separate capability from consciousness and evaluate capability claims with a structured framework.

## Topic 4 · Machine Learning

*How computers learn patterns from data, and how we check them.*

> **IN PLAIN WORDS**
>
> Machine learning is like **teaching a dog a trick**. You do not write down rules for the dog; you show it many examples and reward the right behaviour, and it gradually learns the pattern. A model learns from labelled examples in the same way – and, like the dog, it must be tested in new places to prove it really learned.

**Overview.** Machine Learning (ML) is the engine behind most modern AI. This topic explains the vocabulary (data, features, labels, model), the three main types of learning, how models are trained and tested, and how to tell whether a model is actually good.

### 4.1 What Is Machine Learning?

**Machine Learning** is a branch of AI in which computers learn patterns from data instead of following only hand-written rules. A classic description, often attributed to Arthur Samuel (1959), is the field that gives computers the ability to learn without being explicitly programmed. Technically, learning means adjusting a model's internal **parameters** so that its outputs become more accurate on the training examples.

### 4.2 Data, Features and Labels

A **dataset** is a collection of examples. Each example is described by **features** (input properties) and, in supervised learning, a **label** (the correct answer, or "ground truth"). The trained result is the **model**, which maps features to predictions.

| Email | Feature: number of links | Feature: contains "free" | Feature: known sender | Label |
|---|---|---|---|---|
| #1 | 7 | yes | no | Spam |
| #2 | 0 | no | yes | Not spam |
| #3 | 3 | yes | no | Spam |
| #4 (new) | 1 | no | yes | ? – the model predicts |

### 4.3 The Machine Learning Workflow

![Figure](images/study-guide/p19-13.png)

*Overview of a machine learning pipeline: data → training → model → predictions, with feedback.*

![Figure](images/study-guide/p19-14.png)

*Figure 4.1 – A typical ML workflow. Data is split so that the model is tested on examples it has never seen.*

- **Training set** (often about 70–80% of the data): used to adjust the model's parameters.
- **Validation set**: used while building the model to compare settings and decide when to stop training.
- **Test set**: kept aside until the end to estimate how the model will perform on new, real-world data.

> **KEY IDEA**
>
> A model is only useful if it **generalizes**: it must work on new data, not just on the examples it learned from.

### 4.4 Supervised Learning

The model learns from **labeled** examples: inputs paired with correct answers. Two common tasks are **classification** (predict a category, such as spam / not spam, or cat / dog) and **regression** (predict a number, such as a house price or tomorrow's temperature).

### 4.5 Unsupervised Learning

The model receives **unlabeled** data and discovers structure by itself. Typical tasks: **clustering** (grouping similar customers or news articles), **anomaly detection** (spotting unusual bank transactions) and **dimensionality reduction** (compressing many features into a few for visualization).

### 4.6 Reinforcement Learning

An **agent** learns by **trial and error**: it takes an **action** in an **environment**, receives a **reward** or penalty, and gradually learns a strategy (a *policy*) that earns the most reward over time. It is used in game-playing AI (such as AlphaGo), robot control and some recommendation systems.

![Figure](images/study-guide/p20-15.png)

*Figure 4.2 – The three main types of machine learning.*

|  | Supervised | Unsupervised | Reinforcement |
|---|---|---|---|
| Data | Labeled examples | Unlabeled examples | Experience from interaction |
| Goal | Predict the correct label | Find hidden structure | Maximize long-term reward |
| Feedback | The correct answer for every example | None | Reward or penalty after actions |
| Examples | Spam filter; price prediction | Customer groups; fraud alerts | Game AI; robot walking |

### 4.7 Overfitting, Underfitting and Generalization

![Figure](images/study-guide/p20-16.png)

*Figure 4.3 – The same data fitted by a model that is too simple, about right, and too complex.*

- **Underfitting:** the model is too simple to capture the pattern; it performs poorly on both training and test data.
- **Overfitting:** the model memorizes the training data, including its noise. It scores very well on training data but poorly on new test data – like a student who memorizes past exam answers without understanding.
- **Ways to reduce overfitting:** more (and more varied) data, a simpler model, stopping training early, and always checking performance on held-out test data.

### 4.8 Measuring Performance: Accuracy, Precision and Recall

A **confusion matrix** counts the four possible outcomes of a yes/no prediction. From it we compute:

- **Accuracy** = correct predictions ÷ all predictions.
- **Precision** = TP ÷ (TP + FP): of the items the model flagged, how many were really positive?
- **Recall** = TP ÷ (TP + FN): of the real positives, how many did the model find?

![Figure](images/study-guide/p21-17.png)

*Figure 4.4 – Confusion matrix for a spam filter tested on 100 emails, with the three metrics.*

> **WATCH OUT**
>
> Accuracy can be misleading when one class is rare. If only 1 in 100 emails is spam, a "model" that labels everything "not spam" is 99% accurate but catches no spam at all. Precision and recall reveal this.
>
> **EXAMPLE · Worked calculation** A filter flags **5** emails as spam; **4** really are spam (TP = 4) and **1** is a normal email (FP = 1). Precision = 4 ÷ (4 + 1) = **0.80 = 80%**. If the inbox actually contained 8 spam emails, recall = 4 ÷ 8 = **50%**: the filter is fairly trustworthy when it flags something, but it misses half the spam.

### 4.9 Machine Learning in Everyday Life

| Application | Type of learning | What is learned |
|---|---|---|
| Email spam filter | Supervised (classification) | Which word and link patterns signal spam |
| House-price estimate | Supervised (regression) | How size, location and age relate to price |
| Customer segments for marketing | Unsupervised (clustering) | Groups of shoppers with similar habits |
| Credit-card fraud alert | Unsupervised (anomaly detection) or supervised | What unusual spending looks like |
| Game-playing agent | Reinforcement | Which moves lead to winning |

> **CHECK YOUR UNDERSTANDING**
>
> - What is the difference between a feature and a label?
> - Why must a model be tested on data that was not used for training?
> - A model scores 99% on training data and 62% on test data. What is the problem, and how could you fix it?
> - A model predicts 10 emails as spam and 8 are truly spam. What is its precision?

> **LEARNING OUTCOME**
>
> Learners can explain how ML learns from data, distinguish supervised, unsupervised and reinforcement learning, recognize overfitting and calculate accuracy, precision and recall.

## Topic 5 · Deep Learning and Neural Networks

*Inside a neural network: neurons, layers and learning from mistakes.*

> **IN PLAIN WORDS**
>
> A neural network is like a **team passing notes**. Each member (neuron) reads the notes it receives, decides how much to trust each one (weights) and passes a summary forward. When the team’s final answer is wrong, everyone adjusts how much they trust each note. After thousands of rounds, the team becomes good at the task.

**Overview.** Deep Learning powers image recognition, speech assistants and chatbots. This topic opens the neural network: what a single artificial neuron computes, how layers are organized and how the network learns from its mistakes.

### 5.1 What Is Deep Learning?

**Deep Learning (DL)** is a specialized subfield of Machine Learning that uses **artificial neural networks with many layers** ("deep" refers to the number of layers). Deep networks can learn directly from raw data such as pixels, audio waves or text, discovering useful features automatically instead of relying on people to design them.

> **KEY IDEA**
>
> AI ⊃ Machine Learning ⊃ Deep Learning. Every deep learning system is a machine learning system, and every machine learning system is an AI system – but not the other way round (see the cover figure).

### 5.2 The Artificial Neuron

![Figure](images/study-guide/p22-18.png)

*Figure 5.1 – An artificial neuron multiplies each input by a weight, adds a bias, then applies an activation function.*

Each neuron takes several inputs (x₁, x₂, x₃…), multiplies each by a **weight** that expresses its importance, adds a **bias**, and passes the total through an **activation function**. Learning means finding good values for all the weights and biases.

Neural networks are **loosely inspired** by the brain's neurons and connections, but they are mathematical models running on computers – not biological copies of the brain.

### 5.3 Layers and Activation Functions

![Figure](images/study-guide/p23-19.png)

*Figure 5.2 – A small neural network. Each line is a connection with its own weight.*

- **Input layer** – receives the raw data (for example, one value per pixel).
- **Hidden layers** – the intermediate layers that transform the data and learn patterns. Deep networks have many.
- **Output layer** – produces the final result, such as the probability of "cat" and of "dog".

An **activation function** adds **non-linearity**, which lets networks represent complex, curved relationships instead of only straight lines. Without it, stacking many layers would be no more powerful than one layer.

![Figure](images/study-guide/p23-20.png)

*Figure 5.3 – Two common activation functions: sigmoid and ReLU (rectified linear unit).*

### 5.4 How Neural Networks Learn

![Figure](images/study-guide/p23-21.png)

*Figure 5.4 – Left: one training step. Right: loss falls during training; when test loss rises again, the network has begun to overfit.*

1. **Forward pass:** an example flows through the network and produces a prediction.
2. **Loss:** a **loss function** measures how wrong the prediction is compared with the correct label.
3. **Backpropagation:** the error is sent backward through the network to calculate how much each weight contributed to it (the gradient).
4. **Gradient descent:** every weight is nudged a small step in the direction that reduces the loss. The step size is the **learning rate**.
5. **Repeat** over many examples and many passes through the data ( **epochs**).
>
> **EXAMPLE · Analogy** Imagine walking down a foggy hill to reach the valley. You cannot see the bottom, but you can feel which way the ground slopes under your feet and take a small step downhill. Gradient descent does the same with the loss: backpropagation tells it the slope, and the learning rate is the size of each step.

### 5.5 Learning Features Layer by Layer

![Figure](images/study-guide/p24-22.png)

*Figure 5.5 – In an image network, early layers detect simple features and deeper layers combine them into whole objects.*

In image recognition, early hidden layers respond to edges, lines and colour contrasts; middle layers combine them into shapes such as ears, eyes and whiskers; deep layers combine those into whole objects ("cat"). This **feature hierarchy** is why depth matters.

### 5.6 Common Network Architectures

| Architecture | Best for | Key idea | Example use |
|---|---|---|---|
| Convolutional Neural Network (CNN) | Images and video | Small filters slide across the image to detect local patterns | Face unlock; medical-image analysis |
| Recurrent Neural Network (RNN / LSTM) | Sequences | Keeps a memory of earlier items in the sequence | Older speech recognition and translation |
| Transformer | Language and many other data types | "Attention" lets every token look at every other token | Large Language Models; modern translation |
| Generative models (GANs, diffusion) | Creating new images, audio, video | Learn the data distribution and sample new examples from it | AI image generators |

### 5.7 Applications and Limitations

- **Applications:** image recognition, speech-to-text, translation, medical-image support, self-driving perception, chatbots.
- **Needs:** large amounts of data and computing power, which cost money and energy.
- **"Black box":** millions or billions of weights make it hard to explain *why* a network made a decision.

- **Brittleness:** networks can fail on inputs unlike their training data, sometimes in surprising ways.

> **CHECK YOUR UNDERSTANDING**
>
> - Name the three types of layer in a neural network and what each does.
> - Why do neural networks need activation functions?
> - Describe backpropagation in one sentence.
> - What do early vs. deep layers detect when a network looks at a photo of a cat?

> **LEARNING OUTCOME**
>
> Learners can describe the structure of a neural network, explain how it learns through forward passes, loss, backpropagation and gradient descent, and recognize where deep learning is used and where it struggles.

## Topic 6 · Generative AI and Large Language Models

*How chatbots write text, and how to use them well and safely.*

> **IN PLAIN WORDS**
>
> A Large Language Model is like a **super-powered autocomplete**. It keeps guessing the next piece of a word that fits best, again and again. Good guesses sound fluent and smart – but a fluent guess is not the same as a checked fact.

**Overview.** Generative AI tools can write, draw, compose and code. This topic explains how Large Language Models produce text, why they sometimes "hallucinate", how to write effective prompts and how to use these tools safely.

### 6.1 What Is Generative AI?

**Generative AI** creates **new content** – text, images, audio, video or code – that resembles the data it was trained on. Most earlier AI was *discriminative*: it classified or predicted (is this spam?). Generative AI produces something new (write an email for me).

| Modality | What it produces | Example uses |
|---|---|---|
| Text | Answers, summaries, essays, translations | Chat assistants such as ChatGPT, Gemini or Claude |
| Images | Pictures from a text description | Illustration drafts, design mock-ups |
| Audio | Speech and music | Voice-overs, text-to-speech, music sketches |
| Video | Short clips from text or images | Storyboards, animation drafts |
| Code | Program code and explanations | Programming assistants, debugging help |

![Figure](images/study-guide/p26-23.png)

*What Generative AI can create: text, images, audio, video and code.*

### 6.2 Tokens: How LLMs See Text

A **Large Language Model (LLM)** does not read whole words. Text is first split into **tokens** – words, parts of words or punctuation – and each token is converted into a number the model can compute with. The number of tokens a model can consider at once is its **context window**.

![Figure](images/study-guide/p27-24.png)

*Figure 6.1 – Tokenization: text is split into tokens, and each token becomes a numeric ID.*

### 6.3 How LLMs Are Built

![Figure](images/study-guide/p27-25.png)

*Figure 6.2 – The main stages in building a modern chat assistant.*

- **Pre-training:** the model reads a huge collection of text and repeatedly practises predicting the next token. Along the way it adjusts billions of **parameters** (weights) and absorbs grammar, facts and patterns of reasoning.
- **Fine-tuning:** it is trained further on curated examples of helpful question–answer pairs.
- **Learning from human feedback:** people compare or rate answers, and the model is adjusted toward the preferred, safer behaviour (often called RLHF – reinforcement learning from human feedback).
- **Deployment:** safety testing, usage policies, monitoring and regular updates.

### 6.4 Next-Token Prediction – and Why Fluent Is Not the Same as True

![Figure](images/study-guide/p27-26.png)

*Figure 6.3 – At each step the model estimates a probability for every possible next token, picks one, appends it and repeats.*

An LLM generates a reply **one token at a time**: it estimates how likely each possible next token is, given everything so far, chooses one, adds it to the text and repeats. A setting called **temperature** controls how adventurous the choice is: low temperature picks the most likely tokens; higher temperature gives more varied, creative – and riskier – output.

> **KEY IDEA**
>
> LLMs are trained to produce text that is **statistically likely**, not to check facts against a trusted source. That is why an answer can be perfectly fluent and still be wrong.

### 6.5 Common Generative AI Tools and Uses

- **Learning:** explaining concepts at different levels, generating practice questions, giving feedback on drafts.
- **Writing:** brainstorming, outlining, summarizing, rewriting for a different audience.
- **Work:** drafting emails and reports, analyzing data, writing and debugging code.
- **Creativity:** image, music and video drafts that a person then refines.

### 6.6 Writing Effective Prompts

A **prompt** is the instruction you give a generative AI. Clear prompts give much better results. A strong prompt usually contains six components:

![Figure](images/study-guide/p28-27.png)

*Figure 6.4 – The six components of a clear prompt: Task, Context, Audience, Constraints, Output format, Verification.*

- **Task** – what the AI should do (explain, compare, summarize, draft).
- **Context** – background and how you will use the answer.
- **Audience** – who the answer is for.
- **Constraints** – limits such as length, tone, sources or things to avoid.
- **Output format** – table, bullet points, steps or a short paragraph.
- **Verification** – ask the AI to mark what it is unsure about, then check important claims yourself.

|  | Prompt | Likely result |
|---|---|---|
| Weak | "Explain AI." | A long, generic answer pitched at no one in particular |
| Strong | "Explain AI in simple English for first-year students who have never programmed. Use three everyday examples, organize the answer as bullet points, keep it under 150 words and tell me if anything is uncertain." | A short, targeted answer that matches the reader and the format you need |

- **Iterate:** treat the first answer as a draft and ask for changes.

- **Show an example** of the style or format you want ("few-shot" prompting).
- **Ask the model to state its assumptions** or say when it is unsure – then verify the important points yourself.

### 6.7 Hallucinations and How to Verify Output

A **hallucination** is content that sounds fluent and confident but is false or invented – a made-up statistic, quotation or reference. It happens because the model predicts plausible text rather than looking facts up. To check output:

- Verify names, dates, numbers and quotations against reliable sources.
- Open any references the model gives – invented references are a common hallucination.
- Cross-check important answers with a second source, a textbook or an expert.
- Be extra careful in high-stakes areas: health, law, finance and assessed schoolwork.

### 6.8 Using Generative AI Safely and Responsibly

- **Protect privacy:** never paste passwords, ID numbers, medical records or other people's personal data into public AI tools.
- **Academic integrity:** follow your school's rules and declare how you used AI.
- **Respect intellectual property:** generated content may resemble existing work; check before publishing.
- **Stay in charge:** you are responsible for anything you submit or share, even if an AI drafted it.

> **CHECK YOUR UNDERSTANDING**
>
> - What is a token, and why does an LLM need tokens?
> - Explain in your own words why a fluent LLM answer can still be false.
> - Rewrite the prompt "Write about climate change" using all six prompt components (6.6).
> - List three kinds of information you should never paste into a public AI tool.

> **LEARNING OUTCOME**
>
> Learners can explain how LLMs generate text, recognize hallucinations, write structured prompts and use generative AI safely and responsibly.

## Topic 7 · Real-World Applications of AI

*Where AI is used, and how to analyze a use case step by step.*

> **IN PLAIN WORDS**
>
> Looking at an AI app is like **reading a recipe**: what dish is it for (problem), what ingredients does it use (data), what method (AI capability), what comes out (output), who enjoys it (benefit), and what could go wrong (risk). The Application Canvas in 7.1 asks exactly these questions.

**Overview.** AI is already part of classrooms, hospitals, banks, roads, farms and living rooms. This topic surveys these uses and gives you a six-field Application Canvas to analyze any AI application critically.

### 7.1 The Application Canvas: Six Fields

| Field | Guiding question |
|---|---|
| 1. Problem | What problem does the system solve, and why use AI rather than simpler software? |
| 2. Data | What data does it learn from and use? Is the data representative and lawfully collected? |
| 3. AI capability | Which capability does it use (perception, prediction, recommendation, generation…)? |
| 4. Output | What does the system produce, and who acts on it? |
| 5. Expected benefit | What improvement is expected, and for whom? |
| 6. Risk / safeguard | What could go wrong, who would be harmed, and what checks are in place? |

### 7.2 Education

- **Personalized learning:** adaptive platforms adjust exercises to each learner's level.
- **AI tutors and writing assistants:** explain concepts and give instant feedback on drafts.
- **Teacher support:** drafting lesson materials, quizzes and summaries.
- **Watch:** over-reliance, unequal access, data privacy of minors, academic integrity.

### 7.3 Healthcare

- **Medical-image analysis:** AI highlights possible findings on X-rays, CT scans or retinal photos for doctors to review.
- **Triage and risk prediction:** flagging patients who may deteriorate.
- **Drug and protein research:** DeepMind's AlphaFold predicts 3-D protein structures; its developers shared the 2024 Nobel Prize in Chemistry.
- **Watch:** errors carry high stakes, bias across patient groups, privacy of health data, need for clinical oversight.

![Figure](images/study-guide/p31-28.png)

*Use cases of AI in healthcare: early detection, personalized treatment, drug discovery, administration and virtual assistants.*
>
> **EXAMPLE · Case study: AI-assisted X-ray triage The problem.** A busy hospital receives hundreds of chest X-rays a day. Radiologists read them in the order they arrive, so an urgent case taken at 9 a.m. may wait until the afternoon. **What the AI does.** A deep learning model (Topic 5), trained on thousands of X-rays labelled by specialists, looks at each new image within seconds and flags those that may show a serious finding. Flagged images move to the top of the reading list, with the suspicious area highlighted. **What the people do.** The radiologist still reads every image and makes the diagnosis. The AI only changes the *order* of work and points to where to look first. **What can go wrong.** The model may miss a finding (false negative) or flag a healthy patient (false positive); it may work less well on images from a different machine or for patient groups that were rare in its training data. So the hospital tests it on its own images first, checks results for different groups, and monitors errors every month. **Lesson.** A good AI application solves a clear problem, keeps a qualified human in charge of the decision, and is tested in the place where it is used (1.6, 8.7).

### 7.4 Business, Finance and Customer Service

- **Fraud detection:** spotting unusual card transactions in real time.
- **Customer service:** chatbots answer routine questions and pass complex cases to staff.
- **Forecasting:** predicting demand, stock levels and sales.
- **Watch:** unfair credit or hiring decisions, opaque automated decisions, customer frustration.

### 7.5 Transportation and Manufacturing

- **Navigation:** map apps predict traffic and travel times.
- **Driver assistance:** lane keeping, emergency braking; experimental self-driving taxis in some cities.
- **Smart factories:** computer vision inspects product quality; predictive maintenance warns before machines break.
- **Watch:** physical safety, liability after accidents, effects on jobs.

![Figure](images/study-guide/p32-29.png)

*Smart-city transport: connected traffic lights, cameras and vehicles provide the data for traffic prediction.*

### 7.6 Agriculture and Environment

- **Crop monitoring:** drone or phone images detect plant disease and pests early.
- **Precision farming:** water and fertilizer applied only where needed.
- **Weather and climate:** AI models support forecasting and track deforestation from satellite images.
- **Watch:** cost for small farmers, data ownership, energy use of large AI models.

### 7.7 Entertainment and Everyday Life

- Recommendations on streaming, music and shopping platforms; smart assistants; photo enhancement; game characters; real-time translation and captions.
- **Watch:** filter bubbles, addictive design, deepfakes and the collection of personal data.

| Sector | Example use | Main AI task | Key risk |
|---|---|---|---|
| Education | Adaptive practice platform | Prediction / recommendation | Privacy of student data |
| Healthcare | X-ray finding detection | Image classification | Missed or false findings |
| Finance | Fraud alerts | Anomaly detection | Blocking legitimate customers |
| Transport | Traffic-time prediction | Regression / forecasting | Wrong routing in emergencies |
| Agriculture | Leaf-disease detection | Image classification | Errors on unfamiliar crops |
| Entertainment | Video recommendations | Recommendation | Filter bubbles |

> **EXAMPLE · Applying the Application Canvas to an AI homework tutor**

| Field | Analysis |
|---|---|
| Problem | Students need help with homework outside class hours. |
| Data | Course materials; students' questions – which contain personal data of minors. |
| AI capability | Generation: question answering and explanation with an LLM. |
| Output | Step-by-step explanations; the student decides what to write. |
| Expected benefit | 24/7 support, explanations at each student's level. |
| Risk / safeguard | Hallucinated answers, cheating, privacy → restrict to course content, show sources, teacher review, no storage of personal data. |

### 7.8 AI as a Sociotechnical System

An AI model never works alone. It sits inside a **sociotechnical system**: the data it learns from, the people who use it and are affected by it, the workflows that turn its outputs into actions, the interface, and the rules and laws around it. Many AI failures come from this surrounding system – for example, staff who trust outputs without checking, or data collected in one place being used somewhere very different.

![Figure](images/study-guide/p33-30.png)

*The technical core (data → model → decision) sits inside layers of human use and governance.*

![Figure](images/study-guide/p33-31.png)

*Figure 7.1 – The model is only one part of a working AI system.*

> **CHECK YOUR UNDERSTANDING**
>
> - Choose one sector and describe two AI applications in it.
> - Complete the Application Canvas for an AI system you use every day.
> - Why is a technical AI model alone not a complete system?

> **LEARNING OUTCOME**
>
> Learners can identify AI applications across sectors, analyze a use case with the Application Canvas and explain why AI must be evaluated as part of a sociotechnical system.

## Topic 8 · Benefits, Risks and AI Ethics

*What can go wrong with AI, and how to use it responsibly.*

> **IN PLAIN WORDS**
>
> AI is like a **powerful car**: it gets you places faster, but it needs brakes (safeguards), a licensed driver (human oversight) and road rules (laws). Without them, the same power that helps people can also hurt them.

**Overview.** AI can save time, improve services and support discovery, but it can also be unfair, invade privacy, spread false information and make mistakes at scale. This topic gives you the concepts and a checklist to weigh both sides.

### 8.1 Benefits and Opportunities

| Benefit | Explanation | Example |
|---|---|---|
| Efficiency | Does repetitive work quickly and consistently | Sorting thousands of documents in minutes |
| Data analysis | Finds patterns in volumes of data no person could read | Spotting fraud among millions of payments |
| Personalization | Adapts services to individual needs | Exercises matched to a learner's level |
| Accessibility | Removes barriers for people with disabilities | Live captions; image descriptions for blind users |
| Discovery | Accelerates science and medicine | Protein-structure prediction |

### 8.2 Limitations and Risks

| Risk | What it means |
|---|---|
| Bias & unfairness | Systematically worse outcomes for some groups (8.3) |
| Privacy & security | Exposure or misuse of personal data; AI systems being attacked or misused (8.4) |
| Hallucination & misinformation | Confident false content; realistic fake images, audio and video ("deepfakes") |
| Opacity | Decisions that cannot be explained or challenged (8.5) |
| Over-reliance | People accepting AI output without checking it ("automation bias") |
| Job disruption | Changes to tasks and skills that some workers find hard to adapt to |
| Environmental cost | Training and running large models uses significant energy and water |

### 8.3 Algorithmic Bias and Fairness

**Algorithmic bias** is systematic, unfair difference in an AI system's outputs for different groups of people. It usually comes from data and design choices, not from the computer "having opinions".

![Figure](images/study-guide/p35-32.png)

*Figure 8.1 – How bias enters an AI system – and how biased decisions can feed back into future data.*

- **Historical bias:** the data records past unfair decisions (for example, who was hired in the past).
- **Representation bias:** some groups appear rarely in the data, so the model works worse for them (for example, face-recognition systems that were less accurate for darker-skinned women).
- **Measurement and label bias:** what is measured or how examples are labeled reflects human judgement.
>
> **EXAMPLE · Bias in hiring** A widely reported case involved a company that tested an AI tool to rank job applicants. Because it learned from ten years of mostly male hires, it learned to downgrade CVs that mentioned women's organizations. The project was abandoned. The lesson: an AI trained on biased history repeats that history.

### 8.4 Privacy and Security

- **Data minimization:** collect only the data that is really needed, and keep it only as long as necessary.
- **Consent and purpose:** people should know what their data is used for.
- **Security threats:** AI can be used for convincing phishing, voice cloning and deepfakes; AI systems themselves can be tricked by manipulated inputs.
- **Personal habit:** do not share sensitive data with AI tools you do not control (see 6.8).

### 8.5 Transparency and Explainability

**Transparency** means being open about when AI is used, what data it uses and what its limits are. **Explainability** means being able to give understandable reasons for a particular output – essential when the output affects someone's grades, health, money or freedom, so that they can question or appeal it.

### 8.6 Accountability

**Accountability** means a clearly identified person or organization is responsible for an AI system's outcomes, can be asked to explain them and must put things right when they go wrong. "The computer decided" is never an acceptable answer.

### 8.7 Meaningful Human Oversight

![Figure](images/study-guide/p36-33.png)

*Figure 8.2 – Three levels of human involvement. Higher-stakes decisions need humans closer to the loop.*

Putting a human "in the loop" helps only if the oversight is **meaningful**. The reviewer needs:

- **Information** – enough detail to understand the AI's output and its uncertainty;
- **Time** – a realistic workload, not hundreds of cases per hour;
- **Expertise** – the knowledge to spot errors in the domain;
- **Authority** – real power to reject or change the AI's decision without penalty.

> **WATCH OUT**
>
> A reviewer who simply clicks "Approve" on every AI output is **rubber-stamping**. Errors and biased decisions pass straight through, while the presence of a human creates a false sense of safety.

### 8.8 The Ethical Review Checklist

Seven questions turn the ideas of this topic into a practical review:

| Item | Question to ask |
|---|---|
| 1. Purpose | Is the system used for a legitimate and clearly defined purpose? |
| 2. People | Who may benefit, and who may be harmed or excluded? (fairness, 8.3) |
| 3. Data | Is the data relevant, appropriate, secure and representative? (privacy, 8.4) |
| 4. Performance | Has the system been tested in the context where it will be used? |
| 5. Transparency | Do affected people understand the system’s role and limitations? (8.5) |
| 6. Human control | Can a qualified person review, challenge or correct important outcomes? (8.7) |
| 7. Accountability | Who is responsible when the system causes harm or makes an error? (8.6) |

### 8.9 Rules and Governance

Governments and international bodies are creating rules for AI. The **EU AI Act** (which entered into force in August 2024) takes a **risk-based approach**: the higher the risk to people's safety and rights, the stricter the requirements. Other important frameworks include the **UNESCO Recommendation on the Ethics of AI** (2021) and the US **NIST AI Risk Management Framework** (2023).

![Figure](images/study-guide/p37-34.png)

*Figure 8.3 – The four risk levels used in the EU AI Act, with examples.*

> **CHECK YOUR UNDERSTANDING**
>
> - Explain how training on historical data can make an AI system biased.
> - What four things does a reviewer need for oversight to be meaningful?
> - Apply three items of the ethical review checklist to an AI system that grades essays.
> - Why does the EU AI Act treat AI in hiring differently from AI in video games?

> **LEARNING OUTCOME**
>
> Learners can weigh the benefits and risks of AI, explain bias, privacy, transparency and accountability, judge whether human oversight is meaningful and carry out an ethical review with the seven-item checklist.

## Topic 9 · The Future of AI

*Trends to watch, and how to judge predictions about AI.*

> **IN PLAIN WORDS**
>
> Predictions about AI are like **weather forecasts**. Some are based on careful measurements; others are guesses far into the future. Before you believe a forecast, ask what evidence is behind it and who benefits if you believe it.

**Overview.** AI is changing fast, and predictions about it range from careful to wildly speculative. This topic surveys the main trends and gives you a framework for judging any claim about the future.

### 9.1 Emerging Trends

| Trend | What it means | Why it matters |
|---|---|---|
| Multimodal AI | One model works with text, images, audio and video together | More natural interaction; e.g. ask a question about a photo |
| AI agents & tool use | AI that plans multi-step tasks and uses tools such as search, code or apps | From answering questions to completing tasks |
| Smaller, efficient models | Compact models that run on phones and laptops | Lower cost, better privacy, offline use |
| AI in science & engineering | Models that predict proteins, materials and weather | Faster discovery |
| Robotics & embodied AI | AI controlling physical robots | Help in warehouses, homes and care |
| Evaluation & governance | Better testing, standards and laws | Trustworthy, accountable deployment |

### 9.2 AI Agents

An **AI agent** receives a goal ("book a study room for Friday and invite my group"), breaks it into steps, uses tools to carry them out, checks the results and reports back. Agents could save a great deal of time, but they raise new questions: what happens if an agent takes a wrong action, who is responsible, and how much freedom should it have without asking a person?

### 9.3 AI and the Future of Work

![Figure](images/study-guide/p38-35.png)

*Figure 9.1 – AI tends to change tasks within jobs: some are automated, many are augmented, and some remain human-led.*

Most jobs are bundles of tasks. AI is more likely to **transform tasks** than to replace whole jobs overnight: routine tasks may be automated, many tasks are augmented (AI drafts, a person decides), and tasks that need judgement, empathy, physical dexterity or responsibility remain human-led. New jobs also appear, such as AI trainers, auditors and product specialists.

### 9.4 Education and Creativity

- Personal AI tutors could give every learner individual support – if access is fair and privacy is protected.
- Assessment is shifting toward process, oral explanation and projects that show genuine understanding.
- In creative work, AI is becoming a tool for drafting and exploring ideas, raising questions about authorship and copyright.

### 9.5 The AGI Debate

Some researchers and company leaders believe AGI could arrive within years; others think it is decades away or question whether current methods can reach it at all. Because experts disagree so much, it is wise to treat specific AGI dates as **forecasts or hypotheses**, not facts, while still taking long-term safety research seriously.

### 9.6 Human–AI Collaboration and AI Literacy

- **Know how AI works** – enough to understand its strengths and failure modes.
- **Ask well** – write clear prompts and give useful context.
- **Check** – verify facts and look for bias.
- **Decide** – keep human judgement and responsibility for important choices.
- **Keep learning** – tools change quickly; principles last longer.

### 9.7 A Framework for Evaluating Predictions

![Figure](images/study-guide/p39-36.png)

*Figure 9.2 – Statements about AI range from testable facts to speculation.*

1. **Nature of the statement:** is it an existing capability, a measured trend, a forecast or a hypothetical scenario?
2. **Evidence:** what supports it? Is the source reliable, independent and recent?
3. **Assumptions:** what must be true for the prediction to happen?
4. **Stakeholders:** who benefits from people believing it, and who bears the costs or risks?
5. **Alternatives:** what other outcomes are plausible?

> **EXAMPLE · Applying the framework Claim:** "AI will replace all teachers by 2030." **Nature:** a forecast, not an existing capability. **Evidence:** AI tutors can explain topics, but there is no evidence that they can manage classrooms, motivate students or provide care. **Assumptions:** that teaching is only information delivery. **Stakeholders:** companies selling AI tutors gain from the claim; students and teachers bear the risks. **Alternatives:** AI supports teachers with marking and personalized practice. **Verdict:** weakly supported; "teachers who use AI well" is a far more likely outcome.

> **CHECK YOUR UNDERSTANDING**
>
> - Give two examples of emerging AI trends and explain why each matters.
> - Why do experts talk about AI changing tasks rather than replacing whole jobs?
> - Use the five-step framework on the claim "AGI will arrive next year".

> **LEARNING OUTCOME**
>
> Learners can identify emerging AI trends, discuss opportunities and challenges for work, education and society, and evaluate predictions about AI using evidence-based reasoning.

## Learning Materials and Activities

| No. | Topic | Description | Suggested activity |
|---|---|---|---|
| 01 | Introduction to AI | Basic concepts, capabilities and subfields of AI | Card sort: rule-based automation vs. AI (10 everyday devices) |
| 02 | History & Development | How AI evolved, including the AI winters | Build a timeline of 8 milestones; mark hype vs. reality |
| 03 | Types & Capabilities | ANI, AGI, ASI; evaluating capability claims | Test a product advertisement with the 5-step framework |
| 04 | Machine Learning | Data, features, labels; learning types; metrics | Compute precision and recall from a confusion matrix |
| 05 | Deep Learning | Neurons, layers, backpropagation, architectures | Draw and label a neural network for recognizing digits |
| 06 | Generative AI & LLMs | Tokens, next-token prediction, prompting, hallucinations | Improve a weak prompt; fact-check an AI answer |
| 07 | Real-World Applications | AI in six sectors; sociotechnical systems | Complete the Application Canvas for one app |
| 08 | Benefits, Risks & Ethics | Bias, privacy, transparency, oversight, regulation | Ethical review of an AI grader with the 7-item checklist |
| 09 | The Future of AI | Trends, agents, work, AGI debate | Evaluate a news headline about AI's future |

## Further Learning and Study Tips

These free resources explain the same ideas with videos and interactive exercises. Use them after reading a topic, not instead of it.

| Resource | Type | Best with topics |
|---|---|---|
| Elements of AI – University of Helsinki & MinnaLearn (elementsofai.com) | Free online course with exercises | 1, 3, 4, 8 |
| Machine Learning Crash Course – Google for Developers | Online course with interactive visuals | 4, 5 |
| Neural networks video series – 3Blue1Brown (YouTube) | Animated videos | 5, 6 |
| Crash Course Artificial Intelligence – PBS Digital Studios (YouTube) | Short videos for beginners | 1–9 |
| IBM Think – topic pages on AI, machine learning, deep learning and generative AI | Short articles | 1–6 |
| Stanford HAI – AI Index Report | Annual report with charts | 7, 9 |

### How to study this guide

1. **One topic per study session.** Read the “In plain words” box first, then the sections and figures.
2. **Test yourself before checking.** Answer “Check your understanding” on paper, then look back at the section.
3. **Explain it to someone else.** If you can explain a figure to a friend in one minute, you understand it.
4. **Make flashcards** from the glossary and review them for five minutes a day.
5. **Practise every three topics.** Use the Test Bank questions for Topics 1–3, 4–6 and 7–9, then take the practice exam at the end.

## Glossary of Key Terms

| Term | Definition (section) |
|---|---|
| Activation function | Function applied inside a neuron that adds non-linearity (e.g. ReLU, sigmoid). (5.3) |
| AI agent | AI system that plans and carries out multi-step tasks, often using tools. (9.2) |
| AI winter | Period of reduced funding and interest after AI failed to meet expectations. (2.5) |
| Algorithmic bias | Systematic, unfair differences in outputs for different groups, usually from data or design. (8.3) |
| Artificial Intelligence (AI) | Systems that perform tasks normally requiring human intelligence. (1.1) |
| AGI | Artificial General Intelligence: theoretical AI with human-level flexibility across tasks. (3.3) |
| ASI | Artificial Superintelligence: hypothetical AI exceeding human ability in nearly every field. (3.4) |
| Backpropagation | Method that sends the error backward through a network to compute each weight's gradient. (5.4) |
| Bias (neuron) | Extra adjustable number added to a neuron's weighted sum. (5.2) |
| Classification | Supervised task that predicts a category. (4.4) |
| Clustering | Unsupervised task that groups similar examples. (4.5) |
| Confusion matrix | Table of true/false positives and negatives used to evaluate a classifier. (4.8) |
| Context window | Maximum number of tokens an LLM can consider at once. (6.2) |
| Deep Learning (DL) | Machine learning with neural networks that have many layers. (5.1) |
| Epoch | One complete pass through the training data. (5.4) |
| Explainability | Ability to give understandable reasons for an AI output. (8.5) |
| Feature | Input property used by a model (e.g. number of links in an email). (4.2) |
| Fine-tuning | Further training of a pre-trained model on a smaller, focused dataset. (6.3) |
| Generative AI | AI that creates new text, images, audio, video or code. (6.1) |
| Gradient descent | Optimization method that adjusts weights step by step to reduce the loss. (5.4) |
| Hallucination | Fluent, confident AI output that is false or invented. (6.7) |
| Hidden layer | Intermediate layer between a network's input and output layers. (5.3) |
| Label | Correct answer (ground truth) attached to a training example. (4.2) |
| Large Language Model (LLM) | Very large neural network trained on text to predict the next token. (6.2) |
| Loss function | Measure of how wrong a model's prediction is. (5.4) |
| Machine Learning (ML) | AI that learns patterns from data instead of only hand-written rules. (4.1) |
| Multimodal AI | AI that handles several data types (text, image, audio, video) together. (9.1) |
| Narrow AI (ANI) | AI designed for a specific task or bounded domain; all AI in use today. (3.2) |
| Neural network | Layers of connected artificial neurons, loosely inspired by the brain. (5.2) |
| Overfitting | Model memorizes training data and performs poorly on new data. (4.7) |
| Parameter / weight | Adjustable number inside a model that is learned during training. (4.1, 5.2) |
| Precision | TP ÷ (TP + FP): share of positive predictions that are correct. (4.8) |
| Prompt | Instruction given to a generative AI model. (6.6) |
| Recall | TP ÷ (TP + FN): share of real positives the model finds. (4.8) |
| Regression | Supervised task that predicts a number. (4.4) |
| Reinforcement Learning | Learning by trial and error from rewards and penalties. (4.6) |
| Rule-based automation | Software that follows fixed, human-written instructions without learning. (1.3) |
| Sociotechnical system | An AI model together with its data, people, workflows, interface and rules. (7.8) |
| Supervised Learning | Learning from examples paired with correct labels. (4.4) |
| Test set | Held-out data used only to estimate performance on unseen examples. (4.3) |
| Token | Unit of text (word, part of a word or symbol) processed by an LLM. (6.2) |
| Transformer | Neural-network architecture based on attention; the basis of modern LLMs. (2.7, 5.6) |
| Turing Test | Turing's 1950 "Imitation Game" for judging human-like conversational behaviour. (2.2) |
| Underfitting | Model too simple to capture the pattern in the data. (4.7) |
| Unsupervised Learning | Finding structure in unlabeled data. (4.5) |

## Comprehensive Practice Exam

Fifteen multiple-choice questions (covering all nine topics) and three short-answer questions. Answers and explanations follow the exam. Allow about 30 minutes.

### Section A: Multiple-Choice Questions

**1.** Which event marked the formal naming and academic establishment of "Artificial Intelligence"?

- **(A)** Alan Turing's 1950 paper
- **(B)** The Dartmouth Summer Research Project in 1956
- **(C)** AlexNet winning ImageNet in 2012
- **(D)** The public launch of ChatGPT in 2022

**2.** Which of these is rule-based automation rather than AI?

- **(A)** A spam filter trained on labeled emails
- **(B)** A thermostat that switches heating on below 20 °C
- **(C)** Face unlock on a phone
- **(D)** A video recommendation feed

**3.** What is the defining characteristic of Narrow AI?

- **(A)** It is self-aware
- **(B)** It is specialized for a specific task or bounded domain
- **(C)** It adapts to any intellectual task without retraining
- **(D)** It exceeds human intelligence in every field

**4.** An "AI winter" refers to…

- **(A)** the slow performance of AI on cold hardware
- **(B)** a period of reduced funding and interest after unmet hype
- **(C)** the training phase of a neural network
- **(D)** a type of unsupervised learning

**5.** In supervised learning, a "label" is…

- **(A)** an input property fed into the model
- **(B)** the correct target output for a training example
- **(C)** the algorithm that updates weights
- **(D)** the size of the dataset

**6.** A store groups its customers by shopping habits without any predefined categories. This is…

- **(A)** supervised classification
- **(B)** unsupervised clustering
- **(C)** reinforcement learning
- **(D)** regression

**7.** A model scores 99% on training data but 60% on new test data. This is most likely…

- **(A)** underfitting
- **(B)** overfitting
- **(C)** good generalization
- **(D)** a tokenization error

**8.** A filter flags 20 emails as spam; 15 really are spam. What is its precision?

- **(A)** 15%
- **(B)** 25%
- **(C)** 75%
- **(D)** 133%

**9.** Which part of a neural network adds non-linearity?

- **(A)** The input layer
- **(B)** The activation function
- **(C)** The test set
- **(D)** The label

**10.** Which process sends the error backward through a network to compute how each weight should change?

- **(A)** Forward pass
- **(B)** Tokenization
- **(C)** Backpropagation
- **(D)** Clustering

**11.** What mechanism drives text generation in a Large Language Model?

- **(A)** Real-time querying of a fact database
- **(B)** Hand-coded IF–THEN rules
- **(C)** Repeated prediction of a likely next token
- **(D)** Copying whole documents from its training data

**12.** Which prompt component tells the AI to answer "as a table with three columns"?

- **(A)** Task
- **(B)** Audience
- **(C)** Output format
- **(D)** Context

**13.** On the Application Canvas for a route planner, which field records "a suggested route – a recommendation, not a guarantee"?

- **(A)** Problem
- **(B)** Output
- **(C)** Data
- **(D)** Expected benefit

**14.** For human oversight to be meaningful, the reviewer must have…

- **(A)** the ability to click "Approve" quickly
- **(B)** information, time, expertise and authority to override
- **(C)** written the model's code
- **(D)** no knowledge of the domain, to stay neutral

**15.** "AI will cure all diseases by 2035" is best classified as…

- **(A)** an existing capability
- **(B)** a measured trend
- **(C)** a forecast or hypothetical scenario
- **(D)** a definition

### Section B: Short-Answer Questions

1. Explain the difference between AI, Machine Learning and Deep Learning, and draw their relationship. (3 marks)
2. A school wants an AI system to predict which students may fail a course. Identify two ethical risks and one safeguard for each. (4 marks)
3. Write a prompt using all six components, asking an AI to create a revision plan for this module. (3 marks)

### Answer Key and Explanations

| Q | Answer | Explanation (section) |
|---|---|---|
| 1 | B | Turing proposed the Imitation Game in 1950, but the term "Artificial Intelligence" was established with the 1956 Dartmouth project. (2.3) |
| 2 | B | The thermostat follows one fixed rule and does not learn from data. (1.3) |
| 3 | B | Narrow AI excels in a bounded domain and lacks general adaptability. (3.2) |
| 4 | B | AI winters followed periods of over-promising (about 1974–80 and 1987–93). (2.5) |
| 5 | B | Features are inputs; labels are the ground-truth outputs the model learns to predict. (4.2) |
| 6 | B | No labels are provided and the system discovers groups itself. (4.5) |
| 7 | B | High training but low test performance means the model memorized the training data. (4.7) |
| 8 | C | Precision = TP ÷ (TP + FP) = 15 ÷ 20 = 75%. (4.8) |
| 9 | B | Activation functions such as ReLU let networks model curved relationships. (5.3) |
| 10 | C | Backpropagation computes gradients backward; gradient descent then updates weights. (5.4) |
| 11 | C | LLMs generate text token by token from probability estimates. (6.4) |
| 12 | C | Format specifies the structure of the output. (6.6) |
| 13 | B | The output is what the system produces – here, a suggested route. (7.1) |
| 14 | B | Without these four conditions oversight becomes rubber-stamping. (8.7) |
| 15 | C | It extrapolates far beyond current evidence: a forecast at best. (9.7) |

> **NOTE**
>
> **Short answers – marking guide.**
>
> **B1.** AI is the broad field of machines doing intelligent tasks; ML is the part of AI that learns from data; DL is the part of ML that uses multi-layer neural networks. Diagram: three nested circles (cover figure).
>
> **B2.** Any two of: bias against certain groups (safeguard: test performance across groups); privacy of student data (data minimization, consent); self-fulfilling labelling of students (use only to offer support, teacher review); lack of explanation (show reasons and allow appeal). See 8.3–8.8.
>
> **B3.** Must contain all six components, e.g. “Create a 2-week revision plan (task) for the 9-topic AI Overview module, which I study after class (context), for a beginner student (audience), with no more than 1 hour per day (constraints), as a day-by-day table (output format). Point out anything you are unsure about (verification).” See 6.6.

## Final Study Checklist

- [ ] I can define AI, ML and DL and draw their nested relationship. (1.1, 5.1)
- [ ] I can explain the difference between rule-based automation and data-driven AI. (1.3)
- [ ] I can explain the Turing Test and the significance of the 1956 Dartmouth Workshop. (2.2–2.3)
- [ ] I can explain why AI went through two "winters" and what ended them. (2.5–2.6)
- [ ] I understand why all real-world AI today is Narrow AI, and how ANI, AGI and ASI differ. (3.2–3.4)
- [ ] I can explain supervised, unsupervised and reinforcement learning with examples. (4.4–4.6)
- [ ] I can recognize overfitting and calculate accuracy, precision and recall. (4.7–4.8)
- [ ] I can trace a forward pass and backpropagation through a neural network. (5.4)
- [ ] I can explain tokens, next-token prediction and why LLMs hallucinate. (6.2–6.7)
- [ ] I can write a prompt with all 6 components: Task, Context, Audience, Constraints, Output format, Verification. (6.6)
- [ ] I can complete the six-field Application Canvas for a real-world AI use case. (7.1)
- [ ] I can perform an ethical review using the seven-item Ethical Review Checklist. (8.8)
- [ ] I can explain what makes human oversight meaningful. (8.7)
- [ ] I can evaluate a prediction about AI using the 5-step evidence framework. (9.7)

## References and Further Reading

- Russell, S. & Norvig, P. (2020). *Artificial Intelligence: A Modern Approach* (4th ed.). Pearson.
- Turing, A. M. (1950). Computing Machinery and Intelligence. *Mind*, 59(236), 433–460.
- McCarthy, J., Minsky, M., Rochester, N. & Shannon, C. (1955). *A Proposal for the Dartmouth Summer Research Project on Artificial Intelligence*.
- Krizhevsky, A., Sutskever, I. & Hinton, G. (2012). ImageNet Classification with Deep Convolutional Neural Networks. *NeurIPS*.
- Vaswani, A. et al. (2017). Attention Is All You Need. *NeurIPS*.
- UNESCO (2021). *Recommendation on the Ethics of Artificial Intelligence*.
- NIST (2023). *AI Risk Management Framework (AI RMF 1.0)*.
- European Union (2024). Regulation (EU) 2024/1689 – the *Artificial Intelligence Act*.
- University of Helsinki & MinnaLearn. *Elements of AI* – free online course (elementsofai.com).
- Google. *Machine Learning Crash Course* (developers.google.com/machine-learning/crash-course).
