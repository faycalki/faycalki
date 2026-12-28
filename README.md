# Welcome to Faycal Kilali's Profile!

May you find what you seek here.

**Computer Scientist and Mathematician** in Montréal, Canada

- **M.Sc. Computer Science (with Co-op)**, Université de Montréal, 2026 – 2028. Co-op: 6+ month internship. Focus: Artificial Intelligence (Machine Learning)
- **B.Sc. (Honours) Computer Science and Mathematics**, Mount Allison University, 2022 – 2026

**Seeking AI/ML and data science roles.** Also seeking software development roles.

**Skills:** Python, Java, SQL (PostgreSQL), PyTorch, scikit-learn, pandas, NumPy, Flask, OpenCV<br>
My full skill lists are on page 2 of my [AI/ML résumé](https://www.faycalkilali.com/docs/faycal_kilali_resume_2pager.pdf#page=2) and my [software résumé](https://www.faycalkilali.com/docs/faycal_kilali_resume_2pager_software.pdf#page=2).

**Languages:** English (Native), French, Standard Arabic (Professional), Saudi Arabic (Professional), Darija (Native)

[Website](https://www.faycalkilali.com/) · [Demos](https://www.faycalkilali.com/demos/) · [AI/ML&nbsp;résumé](https://www.faycalkilali.com/docs/faycal_kilali_resume_2pager.pdf) · [Software&nbsp;résumé](https://www.faycalkilali.com/docs/faycal_kilali_resume_2pager_software.pdf) · [LinkedIn](https://www.linkedin.com/in/faycalkilali/) · [root@faycalkilali.com](mailto:root@faycalkilali.com)

[![Move the puck to try my machine learning models. The picture shows a hockey rink with a puck 21 feet from the net and a 13% chance of a goal.](rink.svg)](https://www.faycalkilali.com/#puck)

Three models that I trained on 389,328 NHL shots. [Try them on my website](https://www.faycalkilali.com/#puck).

## Selected projects

### NHL Expected-Goals Prediction & Model Serving

I made the shot charts, features, baseline models and prediction API for a team project that estimates how likely an NHL shot is to become a goal. My best baseline reached 0.714 ROC AUC on a season it had never seen, against 0.767 for the team's best model.

Team of 4, 2026. Python, scikit-learn, pandas, Flask, Weights & Biases<br>
[Case study](https://www.faycalkilali.com/work/nhl-expected-goals/) · [Code](https://github.com/faycalki/IFT-6758) · [Try it](https://www.faycalkilali.com/#puck)

### LLM Refusal Prediction (Kaggle)

Will a language model refuse a request? I predicted it from nine numbers per request, without ever seeing the text. Comparing single-feature, feature-pair, polynomial and MLP classifiers under stratified 5-fold cross-validation raised macro F1 from 0.61 to 0.80.

Solo, 2026. Python, scikit-learn, pandas, Seaborn<br>
[Case study](https://www.faycalkilali.com/work/llm-refusal-prediction/) (the notebook and the data are course material, so they are not public)

### AI Object Detection Framework & Educational Tool

Upload a photo and get back what is in it, named in the language you are learning. I built the API around pretrained YOLOv10 detectors, came up with the guessing game and wrote its backend. An AI coding agent wrote the web and desktop interfaces and the README.

Solo, funded by a $4,000 TD Ignite Grant, 2024. Python, Flask, OpenCV, YOLOv10<br>
[Case study](https://www.faycalkilali.com/work/object-detection/) · [Code](https://github.com/faycalki/object-detection-educator) · [Play its language game](https://www.faycalkilali.com/demos/guess-the-object/)

### Multi-Paradigm Wordle Puzzle Solver AI Agent

I built an agent that always guesses the word expected to rule out the most alternatives. Over all 3,264 words in its list it averages 3.81 guesses, against 4.35 for random guesses that fit the clues. Some helper functions are by Dr. Michael Cormier. An AI coding agent wrote the web app and the README.

Coursework, 2024. Python, information theory<br>
[Case study](https://www.faycalkilali.com/work/word-solver/) · [Code](https://github.com/faycalki/ai-vs-words) · [Try it](https://www.faycalkilali.com/#word-agent)

## More machine learning projects

- **[Multivariate Regression Framework](https://github.com/faycalki/MultivariateRegression)**: gradient descent, L2 regularization (Ridge) and closed-form solutions, with five experiments. PyTorch, NumPy. Contributions from Dr. Michael Cormier. [Try it](https://www.faycalkilali.com/demos/regression/)
- **[Variable Elimination for Bayesian Networks](https://github.com/faycalki/VariableEliminationAlgorithm)**: computes the probability of a variable given evidence. It agreed with brute-force enumeration on all 1,000 random networks tested. NumPy. [Try it](https://www.faycalkilali.com/demos/bayesian-network/)
- **[Room Scanner & Voice Guidance System](https://github.com/faycalki/room-scanner-rpi)**: a Raspberry Pi device that photographs a room and speaks the names of the objects it finds. YOLOv10. Hardware built with Ryan Budd and Yuezun Shan. An AI coding agent wrote the README. [Try it](https://www.faycalkilali.com/demos/room-scanner/)

## Software projects

- **[Content-Aware Enterprise Document Search & Management System](https://github.com/faycalki/Document-Search-and-Management-System)**: keeps documents in a database and finds them by name or by the text inside them. I was Technical Lead in a team of 3, and wrote the storage layer and the search inside PDFs. Java, PostgreSQL, JDBC, PDFBox
- **Open Source Video Games**: three complete overhauls of the game Mount & Blade: Warband, with more than 549,000 lifetime subscriptions on Steam. They are [Floris Evolved](https://steamcommunity.com/sharedfiles/filedetails/?id=582428582), [Medieval Conquests](https://steamcommunity.com/sharedfiles/filedetails/?id=770266833) ([code](https://github.com/faycalki/medieval-conquests)) and [Tainted Paths](https://steamcommunity.com/sharedfiles/filedetails/?id=1302156823) ([code](https://github.com/faycalki/tainted-paths)). I architected & developed approximately 100,000 lines of MBScript & Python code, including rule-based AI for in-game agents/NPCs, and managed volunteer teams. Medieval Conquests started from the source code of an earlier overhaul, 1257 AD.
- **[Dreamy Pastures](https://github.com/faycalki/Dreamy-Pastures)**: a turn-based board game for up to 4 local players, made with Peter Jack MacAulay and based on Sheepy Time. Java, UML

[More projects](https://www.faycalkilali.com/projects/) and [the math I worked through in LaTeX](https://www.faycalkilali.com/math/) are on my website. An AI coding agent moved my programs to JavaScript for [the demos](https://www.faycalkilali.com/demos/) there, and tests compare them with my original code.
