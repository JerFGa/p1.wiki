## Product Vision

# FinSight AI. Intelligent Financial Analysis Platform

## Product Vision Statement

The goal of **FinSight AI** is to develop a platform that enables users to query financial market information and facilitates its interpretation through the use of artificial intelligence.

The system provides access to data from publicly traded companies and will allow users to make natural-language queries about these companies using information obtained from external sources.

The platform also aims to provide an intuitive interface that facilitates access to financial information and interaction with an intelligent assistant capable of answering questions related to market behavior and the companies being queried.

---

## Problem Statement

Currently, information related to the financial market is distributed across multiple sources and, in many cases, requires technical or financial knowledge to be interpreted correctly. Users interested in analyzing publicly traded companies must consult different platforms to obtain information about prices, historical performance, financial indicators, and market behavior.

Additionally, although there are tools that present large amounts of financial data, not all of them allow users to make natural-language queries or provide a simple interpretation of the information.

FinSight AI aims to solve this problem through a web platform that centralizes financial information about publicly traded companies and allows users to interact with it using natural language.

---

## Target Users

The product is aimed at anyone interested in **learning about, exploring, or querying information related to financial markets**, regardless of their level of knowledge or experience.

However, different users will have different needs and may use the system's functionalities in different ways. Therefore, the target audience is divided into two main user profiles:

- **Beginner User:** A person with little or no previous knowledge of finance or investing. Their main use of the system is to **learn, explore financial concepts, and understand market behavior**. For this profile, the system should prioritize simple explanations, context, definitions of financial terms, and clear disclaimers about the limitations of the information provided. More advanced features, such as predictions and rankings, should primarily be presented as **exploration and learning tools**, rather than as direct investment recommendations.

- **Basic/Intermediate Financial Knowledge User:** A person who already has a basic or intermediate understanding of financial markets and wants to **centralize information, analyze companies, and save time** when researching financial data. This user can take advantage of more advanced features, such as rankings, company comparisons, financial analysis, and predictions, while understanding that these tools provide supporting information and do not guarantee future results.

This segmentation resolves the apparent contradiction between targeting **“any level of financial knowledge”** and offering advanced functionalities. The product is accessible to users regardless of their experience, but **not every feature requires the same level of knowledge to interpret correctly**. The system should therefore adapt the depth of explanations and level of guidance to each user's needs, allowing beginners to learn progressively while enabling more experienced users to access financial information and analysis quickly and intuitively.

---

## Value Proposition

The product offers a platform that centralizes financial market information and makes it easier to understand through an artificial intelligence-powered assistant.

Users will be able to access relevant data about companies, query market information in one place, and receive clear answers in natural language, reducing the complexity of financial analysis.

In this way, the platform aims to make stock market information more accessible, understandable, and useful both for people who are just getting started in the world of investing and for users who want to make queries quickly and easily.

---

## Main Features

The main product functionalities include:

- On-demand financial and quantitative analysis.
- Market-specific agentic queries.
- Visualization of corporate and stock market information.
- Local market predictions.

---

> ## Goals for Sprint 1
>
> During the first iteration of the project, the goals are to:
>
> - Define the product vision.
> - Define the framework.
> - Establish a clear conceptualization of the pipeline.
> - Build a complete and clean dataset for training the models.
> - Design interface mockups.
> - Implement a prototype of the ML model related to predictions.
> - Preliminarily integrate the AI-based assistant.

---

## Constraints

The project considers the following constraints:

- High computational requirements for execution.
- Use of a mixed architecture: data-centric for RAG and microservices for the rest.
- Dependence on external financial information sources, APIs, and other framework dependencies.
- Predictions only for companies included in the available data universe.

---

## References

The idea for the project came from [a broker training website](https://stockstotrade.com/) that one of the team members' dads used to learn and obtain information from trained experts.

Of course, this would not be possible without the thorough documentation of [Microsoft's Qlib framework](https://qlib.readthedocs.io/en/latest/).

Other notable sources are [Yahoo Finance](https://finance.yahoo.com/), [Kaggle](https://www.kaggle.com/), [Hugging Face](https://huggingface.co/), and [Stack Overflow](https://stackoverflow.com/questions).
