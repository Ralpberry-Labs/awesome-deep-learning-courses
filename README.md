# Awesome Deep Learning Courses: The Best Free and Paid Deep Learning Courses (2027)

> A hand-checked list of the best deep learning courses online, free and paid: university lecture series, hands-on coder courses, LLM and generative AI courses, with prerequisites, time, cost and who each one is for.

**Last reviewed: December 2026**

Looking for the best deep learning course? This list compares the top free deep learning courses (fast.ai, MIT 6.S191, Stanford CS231n, CS224n and CS336, the "Zero to Hero" series, Hugging Face courses) with the main paid options (the Coursera Deep Learning Specialization, the PyTorch professional certificate and others). Every course link was checked in December 2026, and each entry says which edition is current, whether lecture videos are public, and what you need to know first.

## Table of Contents

- [Quick Picks](#quick-picks)
- [How to Choose](#how-to-choose)
- [Prerequisites and Where to Get Them](#prerequisites-and-where-to-get-them)
- [Foundation Courses (Free)](#foundation-courses-free)
- [University Lecture Series (Free)](#university-lecture-series-free)
- [Computer Vision Courses](#computer-vision-courses)
- [NLP and Large Language Model Courses](#nlp-and-large-language-model-courses)
- [Generative Models and Diffusion](#generative-models-and-diffusion)
- [Deep Reinforcement Learning](#deep-reinforcement-learning)
- [Hands-On Framework Courses (PyTorch, JAX)](#hands-on-framework-courses-pytorch-jax)
- [Hugging Face Courses](#hugging-face-courses)
- [Paid Courses and Certificates](#paid-courses-and-certificates)
- [Free Textbooks to Pair With Courses](#free-textbooks-to-pair-with-courses)
- [Practical Guides for After the Course](#practical-guides-for-after-the-course)
- [Side-by-Side Comparison](#side-by-side-comparison)
- [Study Plans](#study-plans)
- [Projects to Build While Learning](#projects-to-build-while-learning)
- [Free GPUs for Coursework](#free-gpus-for-coursework)
- [FAQ](#faq)
- [Where to Go Next](#where-to-go-next)
- [Contributing](#contributing)

---

## Quick Picks

| Best for | Course | Cost | Why |
|---|---|---|---|
| **Overall best free course for coders** | [Practical Deep Learning for Coders (fast.ai)](https://course.fast.ai/) | Free | Top-down: you train real models in lesson 1, theory follows |
| **Best for understanding from scratch** | [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) | Free | Builds backprop, then a GPT, line by line in Python |
| **Best short university intro** | [MIT 6.S191 Introduction to Deep Learning](https://introtodeeplearning.com/) | Free | Compact, updated every year (2026 edition), Colab labs |
| **Best structured paid course** | [Deep Learning Specialization (Coursera)](https://www.coursera.org/specializations/deep-learning) | Paid subscription (audit available) | Clear, gradual, graded assignments, certificate |
| **Best for computer vision** | [Stanford CS231n](https://cs231n.stanford.edu/) | Free | Classic notes, 2025 lectures on YouTube |
| **Best for NLP** | [Stanford CS224N](https://web.stanford.edu/class/cs224n/) | Free | Full 2024 lectures on YouTube |
| **Best for building LLMs** | [Stanford CS336 Language Modeling from Scratch](https://cs336.stanford.edu/) | Free | Spring 2026 lectures public; implementation-heavy assignments |
| **Best rigorous university course** | [MIT 6.7960 Deep Learning (OCW)](https://ocw.mit.edu/courses/6-7960-deep-learning-fall-2024/) | Free | Graduate-level, videos + notes + problem sets |
| **Best for applied LLM/agent work** | [Hugging Face Learn](https://huggingface.co/learn) | Free | LLM, agents, diffusion, RL, audio and vision courses |

## How to Choose

Answer three questions:

1. **Do you prefer code-first or math-first?**
   Code-first: fast.ai, Zero to Hero, learnpytorch.io. Math-first: Coursera Deep Learning Specialization, MIT 6.7960, CS231n.
2. **Do you want a certificate?**
   Only paid platforms (Coursera, edX, Udacity and similar) give graded certificates. University lecture series are free but have no credential. Hugging Face's agents and smol courses offer free certificates of completion.
3. **What is your goal?**
   - A job applying models: fast.ai, then Hugging Face courses, then one specialty course.
   - Research or graduate school: Zero to Hero, then CS231n/CS224N, MIT 6.7960, CS336.
   - LLM engineering: Zero to Hero, Hugging Face LLM course, CS336.

**Rule of thumb:** finish one complete course before starting another. The most common failure is collecting courses instead of completing them.

## Prerequisites and Where to Get Them

| Skill | Level needed | Free resource |
|---|---|---|
| Python | Comfortable with functions, classes, NumPy | [CS50P](https://cs50.harvard.edu/python/) or [Kaggle Python](https://www.kaggle.com/learn) |
| Linear algebra | Vectors, matrices, matrix multiplication | [3Blue1Brown: Essence of Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra), [MIT 18.06](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) |
| Calculus | Derivatives, chain rule, partial derivatives | [Khan Academy](https://www.khanacademy.org/math/multivariable-calculus) |
| Probability | Distributions, expectation, Bayes' rule | [Seeing Theory](https://seeing-theory.brown.edu/) |
| ML basics | Train/test split, overfitting, loss functions | [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) |
| Math for ML (all of the above) | One book | [Mathematics for Machine Learning](https://mml-book.github.io/) (free PDF) |

You do **not** need all the math before starting. fast.ai and Zero to Hero ask for only high-school math and teach the rest as you go.

---

## Foundation Courses (Free)

### Practical Deep Learning for Coders (fast.ai)
- **Link:** [course.fast.ai](https://course.fast.ai/), [Part 2](https://course.fast.ai/Lessons/part2.html), [free book (fastbook)](https://github.com/fastai/fastbook)
- **Edition:** Part 1 is the 2022 edition (9 lessons of about 90 minutes). Part 2 is a 30+ hour course from foundations to Stable Diffusion. No newer edition of this course has been released; fast.ai's newer offering, "How To Solve It With Code", is a separate paid course.
- **Prerequisites:** about a year of coding, preferably Python; high-school math.
- **Time:** 8-12 weeks for Part 1 at 8-10 hours/week.
- **Best for:** developers who learn by doing.
- **Watch out for:** the fastai library hides details; pair it with Zero to Hero to see the internals.

### Neural Networks: Zero to Hero
- **Link:** [course page](https://karpathy.ai/zero-to-hero.html), [code](https://github.com/karpathy/nn-zero-to-hero)
- **Content:** 8 lectures (micrograd autograd engine, makemore character-level models, MLPs, BatchNorm, manual backprop, WaveNet, building GPT, building the GPT tokenizer), about 15 hours total.
- **Prerequisites:** solid Python, derivatives, basic probability.
- **Time:** 4-8 weeks if you code along (you should).
- **Best for:** anyone who wants to truly understand backpropagation and transformers.
- **Follow-ups from the same author:** the [Let's build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY) lecture, [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) (general audience), and the [nanoGPT](https://github.com/karpathy/nanoGPT) / [nanochat](https://github.com/karpathy/nanochat) repos.

### MIT 6.S191 Introduction to Deep Learning
- **Link:** [introtodeeplearning.com](https://introtodeeplearning.com/), [labs](https://github.com/MITDeepLearning/introtodeeplearning)
- **Edition:** 2026 (lectures on deep sequence models, computer vision, generative models, RL, new frontiers, AI for science, large-scale training) with three software labs ending in LLM fine-tuning.
- **Prerequisites:** calculus, linear algebra, Python.
- **Time:** 2-4 weeks.
- **Best for:** a fast, current overview before committing to a long course.

### Google Machine Learning Crash Course
- **Link:** [developers.google.com/machine-learning/crash-course](https://developers.google.com/machine-learning/crash-course)
- **Content:** regression, classification, data, neural networks, embeddings, an intro to LLMs, production ML and fairness.
- **Best for:** absolute beginners who need ML basics before deep learning.

### Kaggle Learn: Intro to Deep Learning
- **Link:** [kaggle.com/learn/intro-to-deep-learning](https://www.kaggle.com/learn/intro-to-deep-learning)
- **Content:** a few hours of Keras exercises in browser notebooks.
- **Best for:** a quick hands-on taste.

### Deep Learning Fundamentals (Lightning AI)
- **Link:** [video course](https://www.youtube.com/playlist?list=PLaMu-SDt_RB4Ly0xb0qsQVpLwRQcjtOb-)
- **Content:** a free, unit-based PyTorch course from ML basics through transformers, taught by the author of several ML books.
- **Best for:** learners who want PyTorch plus classical ML context.

---

## University Lecture Series (Free)

| Course | Institution | Latest public videos | Level | Link |
|---|---|---|---|---|
| 6.7960 Deep Learning | MIT (OCW) | Fall 2024, full videos, notes, problem sets | Graduate | [OCW](https://ocw.mit.edu/courses/6-7960-deep-learning-fall-2024/) |
| 6.S191 Intro to Deep Learning | MIT | 2026 | Intro | [Site](https://introtodeeplearning.com/) |
| CS231n Deep Learning for Computer Vision | Stanford | Spring 2025 on YouTube | Upper undergrad/grad | [Site](https://cs231n.stanford.edu/), [2025 videos](https://www.youtube.com/playlist?list=PLoROMvodv4rOmsNzYBMe0gJY2XS8AQg16) |
| CS224N NLP with Deep Learning | Stanford | Spring 2024 on YouTube | Upper undergrad/grad | [Site](https://web.stanford.edu/class/cs224n/), [2024 videos](https://www.youtube.com/playlist?list=PLoROMvodv4rOaMFbaqxPDoLWjDaRAdP9D) |
| CS336 Language Modeling from Scratch | Stanford | Spring 2026 on YouTube | Graduate, very implementation-heavy | [Site](https://cs336.stanford.edu/), [2026 videos](https://www.youtube.com/playlist?list=PLoROMvodv4rMqXOcazWaTUHhq-yembLCV) |
| CS229 Machine Learning | Stanford | Spring 2022 on YouTube | Upper undergrad | [Site](https://cs229.stanford.edu/), [videos](https://www.youtube.com/playlist?list=PLoROMvodv4rNyWOpJg_Yh4NSqI4Z4vOYy) |
| CS230 Deep Learning | Stanford | Older lectures on YouTube | Intro grad | [Site](https://cs230.stanford.edu/) |
| CS25 Transformers United | Stanford | Seminar talks | Advanced | [Site](https://web.stanford.edu/class/cs25/) |
| 11-785 Introduction to Deep Learning | Carnegie Mellon | Recorded lectures linked from course site | Graduate, heavy homework | [Site](https://deeplearning.cs.cmu.edu/) |
| DS-GA 1008 Deep Learning | NYU | Spring 2021 | Graduate, energy-based view | [Site](https://atcold.github.io/NYU-DLSP21/) |
| Deep Learning 1 and 2 | University of Amsterdam | Tutorial videos | Graduate | [Notebooks](https://uvadlc-notebooks.readthedocs.io/en/latest/), [course](https://uvadlc.github.io/) |
| CS294-158 Deep Unsupervised Learning | UC Berkeley | Spring 2024 | Advanced | [Site](https://sites.google.com/view/berkeley-cs294-158-sp24/home) |
| CS285 Deep Reinforcement Learning | UC Berkeley | Recent offering | Advanced | [Site](https://rail.eecs.berkeley.edu/deeprlcourse/) |
| CS236 Deep Generative Models | Stanford | Course notes | Advanced | [Notes](https://deepgenerativemodels.github.io/) |
| Introduction to Machine Learning (6.390) | MIT | Open notes and exercises | Intro | [Site](https://introml.mit.edu/) |

**Best pick:** MIT 6.7960 on OCW if you want one rigorous, complete, free university course with all materials in one place. Note that current-term Stanford videos are usually for enrolled students only; the public versions are from the years listed above.

---

## Computer Vision Courses

| Course | Cost | Notes |
|---|---|---|
| [Stanford CS231n](https://cs231n.stanford.edu/) + [notes](https://cs231n.github.io/) | Free | **Best pick**. The notes alone are a classic |
| [Hugging Face Computer Vision Course](https://huggingface.co/learn/computer-vision-course) | Free | Community-built, transformer-era CV |
| [fast.ai Part 1](https://course.fast.ai/) | Free | Image classification from lesson one |
| [UvA Deep Learning tutorials](https://uvadlc-notebooks.readthedocs.io/en/latest/) | Free | ResNets, ViTs, self-supervised learning in notebooks |

## NLP and Large Language Model Courses

| Course | Cost | Notes |
|---|---|---|
| [Stanford CS224N](https://web.stanford.edu/class/cs224n/) | Free | **Best pick** for NLP foundations |
| [Stanford CS336](https://cs336.stanford.edu/) | Free | **Best pick** for building LLMs: tokenizer, transformer, Triton kernels, scaling laws, data filtering, RL alignment |
| [Hugging Face LLM Course](https://huggingface.co/learn/llm-course) | Free | Using and fine-tuning open models with the HF stack |
| [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) | Free | The gentlest path to building a GPT |
| [LLMs-from-scratch code](https://github.com/rasbt/LLMs-from-scratch) | Code free, book paid | Companion to the book *Build a Large Language Model (From Scratch)* by Sebastian Raschka ([Manning](https://www.manning.com/books/build-a-large-language-model-from-scratch), paid) |
| [mlabonne/llm-course](https://github.com/mlabonne/llm-course) | Free | Roadmap with notebooks for fine-tuning, quantization, merging |
| [Generative AI with Large Language Models (Coursera)](https://www.coursera.org/learn/generative-ai-with-llms) | Paid (audit available) | Short course from DeepLearning.AI and AWS |
| [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/) | Free (at review time) | 1-2 hour courses on RAG, agents, evaluation, fine-tuning |
| [Speech and Language Processing (3rd ed. draft)](https://web.stanford.edu/~jurafsky/slp3/) | Free | Textbook by Dan Jurafsky and James H. Martin |

## Generative Models and Diffusion

| Course | Cost | Notes |
|---|---|---|
| [MIT 6.S184 Flow Matching and Diffusion Models](https://diffusion.csail.mit.edu/) | Free | Self-contained notes, lectures and labs; you build a toy image diffusion model from scratch |
| [Hugging Face Diffusion Course](https://huggingface.co/learn/diffusion-course) | Free | Practical diffusion with the diffusers library |
| [fast.ai Part 2](https://course.fast.ai/Lessons/part2.html) | Free | Implements Stable Diffusion components from scratch |
| [Berkeley CS294-158](https://sites.google.com/view/berkeley-cs294-158-sp24/home) | Free | Autoregressive models, flows, VAEs, GANs, diffusion |
| [Stanford CS236 notes](https://deepgenerativemodels.github.io/) | Free | Concise theory notes |

## Deep Reinforcement Learning

| Course | Cost | Notes |
|---|---|---|
| [Hugging Face Deep RL Course](https://huggingface.co/learn/deep-rl-course) | Free | **Best pick** for beginners; hands-on with leaderboards |
| [Berkeley CS285](https://rail.eecs.berkeley.edu/deeprlcourse/) | Free | **Best pick** for depth |
| [Spinning Up in Deep RL](https://spinningup.openai.com/) | Free | Concise intro and key-paper list (older, still useful) |
| [Stanford CS224R](https://cs224r.stanford.edu/) | Free slides and homework (recordings restricted) | Modern deep RL incl. offline RL, RL for LLMs and robotics |

## Hands-On Framework Courses (PyTorch, JAX)

| Course | Cost | Notes |
|---|---|---|
| [Learn PyTorch for Deep Learning (learnpytorch.io)](https://www.learnpytorch.io/) | Free book and code; video course on Zero To Mastery is paid | **Best pick** for learning PyTorch; first sections also free on [YouTube](https://www.youtube.com/@mrdbourke) |
| [PyTorch official tutorials](https://docs.pytorch.org/tutorials/) | Free | Authoritative and current |
| [UvA Deep Learning tutorials](https://uvadlc-notebooks.readthedocs.io/en/latest/) | Free | PyTorch and JAX/Flax versions, plus scaling guides |
| [Dive into Deep Learning](https://d2l.ai/) | Free | Interactive book with PyTorch, JAX and other implementations |
| [PyTorch for Deep Learning Professional Certificate](https://www.coursera.org/professional-certificates/pytorch-for-deep-learning) | Paid | DeepLearning.AI certificate on Coursera |

## Hugging Face Courses

All free at [huggingface.co/learn](https://huggingface.co/learn):

| Course | Focus |
|---|---|
| [LLM Course](https://huggingface.co/learn/llm-course) | Transformers, datasets, tokenizers, fine-tuning, LLM basics |
| [Agents Course](https://huggingface.co/learn/agents-course) | Building and deploying AI agents (certificate available) |
| [smol course](https://huggingface.co/learn/smol-course) | Post-training small models |
| [Deep RL Course](https://huggingface.co/learn/deep-rl-course) | Reinforcement learning from basics to PPO |
| [Diffusion Course](https://huggingface.co/learn/diffusion-course) | Diffusion models with diffusers |
| [Computer Vision Course](https://huggingface.co/learn/computer-vision-course) | Modern CV |
| [Audio Course](https://huggingface.co/learn/audio-course) | Speech recognition, TTS, audio classification |
| [Robotics Course](https://huggingface.co/learn/robotics-course) | Learning-based robotics with LeRobot |

## Paid Courses and Certificates

| Course | Platform | Cost model | Worth it if... |
|---|---|---|---|
| [Deep Learning Specialization](https://www.coursera.org/specializations/deep-learning) | Coursera / DeepLearning.AI | Subscription; audit individual courses free | You want structure, quizzes and a certificate |
| [Machine Learning Specialization](https://www.coursera.org/specializations/machine-learning-introduction) | Coursera / DeepLearning.AI + Stanford Online | Subscription; audit available | You need ML basics first |
| [PyTorch for Deep Learning Professional Certificate](https://www.coursera.org/professional-certificates/pytorch-for-deep-learning) | Coursera / DeepLearning.AI | Subscription | You want a PyTorch-specific credential |
| [Mathematics for Machine Learning](https://www.coursera.org/specializations/mathematics-machine-learning) | Coursera / Imperial College London | Subscription; audit available | You want guided math refreshers |
| [Deep Learning Nanodegree](https://www.udacity.com/course/deep-learning-nanodegree--nd101) | Udacity | Subscription | You want project reviews from mentors |
| [NVIDIA Deep Learning Institute](https://www.nvidia.com/en-us/training/) | NVIDIA | Mix of free and paid | You need GPU/CUDA-specific skills |
| [How To Solve It With Code](https://www.fast.ai/posts/2025-10-15-solveit2.html) | fast.ai / Answer.AI | Paid | You want a problem-solving course with AI tools (not a DL course) |

Prices change often; check the platform before buying. Coursera usually allows auditing course videos for free without a certificate. Financial aid is available on Coursera for many courses.

## Free Textbooks to Pair With Courses

All of these are legally free online from the authors or publishers:

| Book | Authors | Pairs well with |
|---|---|---|
| [Understanding Deep Learning](https://udlbook.github.io/udlbook/) | Simon J. D. Prince | Any course; the clearest modern textbook, with notebooks |
| [Dive into Deep Learning](https://d2l.ai/) | Aston Zhang, Zachary C. Lipton, Mu Li, Alexander J. Smola | Hands-on courses |
| [Deep Learning](https://www.deeplearningbook.org/) | Ian Goodfellow, Yoshua Bengio, Aaron Courville | Math-first courses (pre-transformer, still foundational) |
| [Deep Learning: Foundations and Concepts](https://www.bishopbook.com/) | Christopher M. Bishop, Hugh Bishop | Graduate courses (free online version) |
| [Neural Networks and Deep Learning](http://neuralnetworksanddeeplearning.com/) | Michael Nielsen | Beginners; excellent intuition for backprop |
| [Mathematics for Machine Learning](https://mml-book.github.io/) | Deisenroth, Faisal, Ong | Prerequisites |
| [Probabilistic Machine Learning](https://probml.github.io/pml-book/) | Kevin P. Murphy | Reference for theory |
| [An Introduction to Statistical Learning](https://www.statlearning.com/) | James, Witten, Hastie, Tibshirani, Taylor | ML foundations |
| [Deep Learning for Coders (fastbook)](https://github.com/fastai/fastbook) | Jeremy Howard, Sylvain Gugger | fast.ai course (notebooks free; print book paid) |

## Practical Guides for After the Course

| Guide | What it covers |
|---|---|
| [A Recipe for Training Neural Networks](https://karpathy.github.io/2019/04/25/recipe/) | A step-by-step debugging mindset for training |
| [Deep Learning Tuning Playbook](https://github.com/google-research/tuning_playbook) | Systematic hyperparameter tuning |
| [The Ultra-Scale Playbook](https://huggingface.co/spaces/nanotron/ultrascale-playbook) | Training LLMs on GPU clusters |
| [How to Scale Your Model](https://jax-ml.github.io/scaling-book/) | Scaling transformers on TPUs, with clear math |
| [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) | Visual explanation of attention |
| [Lil'Log](https://lilianweng.github.io/) | In-depth survey posts on many DL topics |
| [Distill](https://distill.pub/) | Interactive research articles (archive; no longer publishing) |

## Side-by-Side Comparison

| Course | Style | Math level | Framework | Hours (approx.) | Certificate | Cost |
|---|---|---|---|---|---|---|
| fast.ai Part 1 | Code-first | Low | PyTorch + fastai | 15 video + 60-100 practice | No | Free |
| Zero to Hero | Build from scratch | Medium | Python, PyTorch | 15 video + 40-80 practice | No | Free |
| MIT 6.S191 | Lecture survey + labs | Medium | TensorFlow/PyTorch labs | 10-20 | No | Free |
| Coursera DL Specialization | Structured, gradual | Medium | NumPy, TensorFlow | 80-120 | Yes | Paid (audit free) |
| CS231n | University | High | PyTorch, NumPy | 100+ | No | Free |
| CS224N | University | High | PyTorch | 100+ | No | Free |
| CS336 | University, build an LLM | High | PyTorch, Triton | 150+ | No | Free (you need GPU access) |
| MIT 6.7960 | University | High | PyTorch | 100+ | No | Free |
| learnpytorch.io | Code-first | Low | PyTorch | 25+ video, 60+ practice | Paid video version | Free book |
| HF LLM Course | Applied | Low-medium | Transformers | 20-40 | No | Free |

Hour estimates are rough and include exercises.

## Study Plans

### Plan 1: Coder to practitioner (about 4 months, 8-10 h/week)
1. Weeks 1-2: [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course).
2. Weeks 3-10: [fast.ai Part 1](https://course.fast.ai/) with a project after each lesson.
3. Weeks 11-14: [Hugging Face LLM Course](https://huggingface.co/learn/llm-course).
4. Weeks 15-16: one portfolio project with a clear evaluation.

### Plan 2: Deep understanding (about 6 months, 10 h/week)
1. Math refresh with [Mathematics for Machine Learning](https://mml-book.github.io/) (as needed).
2. [Zero to Hero](https://karpathy.ai/zero-to-hero.html), coding every lecture yourself.
3. [Understanding Deep Learning](https://udlbook.github.io/udlbook/) alongside.
4. [CS231n](https://cs231n.stanford.edu/) or [CS224N](https://web.stanford.edu/class/cs224n/) assignments.

### Plan 3: LLM builder (about 6-9 months)
1. [Zero to Hero](https://karpathy.ai/zero-to-hero.html).
2. [CS224N](https://web.stanford.edu/class/cs224n/) lectures 1-10.
3. [CS336](https://cs336.stanford.edu/) assignments 1-2 (and more if you have GPU access).
4. [The Ultra-Scale Playbook](https://huggingface.co/spaces/nanotron/ultrascale-playbook) for distributed training.

### Plan 4: Certificate route (about 5 months)
1. [Machine Learning Specialization](https://www.coursera.org/specializations/machine-learning-introduction).
2. [Deep Learning Specialization](https://www.coursera.org/specializations/deep-learning).
3. Supplement with free [fast.ai](https://course.fast.ai/) projects for practical depth.

## Projects to Build While Learning

| After... | Build |
|---|---|
| First 2 lessons of any course | An image classifier for your own photo categories, deployed as a web demo |
| Backprop/autograd | Your own tiny autograd engine with tests against PyTorch gradients |
| CNNs | A model that beats a simple baseline on a Kaggle "Getting Started" dataset |
| Transformers | A character-level GPT trained on a text corpus you choose |
| Fine-tuning | A LoRA fine-tune of a small open model on a narrow task, compared against prompting |
| Diffusion | A small DDPM on MNIST or a tiny image dataset |
| RL | A PPO agent for a Gymnasium environment with learning curves |

## Free GPUs for Coursework

| Option | Notes |
|---|---|
| [Google Colab](https://colab.research.google.com/) | Free tier with limited GPU time; paid tiers available |
| [Kaggle Notebooks](https://www.kaggle.com/code) | Free weekly GPU quota |
| [Lightning AI Studios](https://lightning.ai/) | Free monthly credits at review time |
| [Modal](https://modal.com/) | Pay-per-second GPUs with free monthly credits at review time |
| Your own laptop | Fine for Zero to Hero and early fast.ai lessons; Apple Silicon works with PyTorch's MPS backend |

## FAQ

**What is the best deep learning course for beginners?**
For coders, fast.ai's Practical Deep Learning for Coders. For people who want a guided, quiz-based path, the Coursera Deep Learning Specialization. Both assume some Python.

**What is the best free deep learning course?**
fast.ai for practical skills, Zero to Hero for understanding, MIT 6.7960 on OCW for a complete university course.

**Is the Coursera Deep Learning Specialization still worth it?**
It is still a clear introduction to the fundamentals, but its framework code uses TensorFlow/Keras and newer topics get less depth. Pair it with a PyTorch course and an LLM course.

**Do I need a GPU to learn deep learning?**
No. Colab and Kaggle give free GPU time, and many early exercises run on a laptop CPU.

**How long does it take to learn deep learning?**
A few months of consistent part-time study to apply models; a year or more to be comfortable reading and implementing research.

**Should I learn TensorFlow or PyTorch?**
PyTorch for most new learners in 2027, since most courses, papers and open models use it. Keras 3 can run on PyTorch or JAX too.

**Are Stanford lectures free to watch?**
Recordings from past years are public on the Stanford Online YouTube channel; current-term videos are usually limited to enrolled students.

**Is there a free deep learning certificate?**
Some Hugging Face courses issue free certificates of completion. Most graded certificates (Coursera, Udacity) require payment, though Coursera offers financial aid.

## Where to Go Next

- Pick a library stack from [awesome-machine-learning-2027](https://github.com/Ralpberry-Labs/awesome-machine-learning-2027).
- See all learning resources (books, channels, communities) in [best-places-to-learn-ai-ml](https://github.com/Ralpberry-Labs/best-places-to-learn-ai-ml).
- Read papers daily on [Hugging Face Papers](https://huggingface.co/papers) and reproduce one small result per month.

## Contributing

Pull requests are welcome. For a new course include: link, institution or platform, latest edition with public material, prerequisites, approximate hours, cost (free/paid/audit) and one line on who it is for. Only add courses that are legally accessible, and keep descriptions in your own words.

If this helped you, a star helps others find it.

## License

Content is licensed under [CC BY 4.0](LICENSE).

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
