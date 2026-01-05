# COVID-19 QA Chatbot - Fine-tuned Pythia Model

A fine-tuned language model based on EleutherAI's Pythia-410M for answering COVID-19 related medical questions. This project demonstrates supervised fine-tuning techniques to specialize a general-purpose LLM for domain-specific medical Q&A.

## Overview

This project showcases **fine-tuning a small language model** (Pythia-410M) on COVID-19 related question-answer pairs to create an accessible medical information chatbot. Through supervised fine-tuning (SFT), the model learns to provide brief, factual responses to common questions about COVID-19 symptoms, prevention, and general information.

## Key Highlights

- **Fine-Tuning Approach**: Supervised fine-tuning (SFT) on domain-specific data
- **Base Model**: EleutherAI/pythia-410m (410M parameters)
- **Training Method**: Full parameter fine-tuning with custom prompt formatting
- **Specialized Medical Knowledge**: Fine-tuned specifically on COVID-19 Q&A data
- **Dual Data Sources**: Combines community questions and news articles
- **Efficient Inference**: Lightweight model suitable for CPU or GPU deployment