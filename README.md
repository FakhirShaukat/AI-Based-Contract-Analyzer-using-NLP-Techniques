# AI-Based Contract Analyzer

## Pipeline Overview

The AI-Based Contract Analyzer is an NLP-based system designed to analyze legal contracts and generate meaningful insights. The system follows a structured pipeline that transforms raw legal documents into summarized and interpretable outputs.

### Step 1: Input

The user uploads a plain-text legal document (`.txt`). The original text is preserved for entity extraction before preprocessing begins.

### Step 2: Preprocessing

The document is cleaned and normalized through several preprocessing operations:

* Removal of legal boilerplate terms
* Elimination of unnecessary special characters
* Whitespace normalization
* Removal of irrelevant lines
* Sentence segmentation

This stage prepares the document for downstream NLP tasks while preserving important legal information.

### Step 3: Named Entity Recognition (NER)

Named entities are extracted using spaCy to identify important legal elements within the contract, including:

* Persons
* Organizations
* Monetary values
* Dates
* Locations
* Laws and regulations
* Percentages

These entities provide structured information about key contract components.

### Step 4: Sentence Embedding and Similarity Analysis

The system generates contextual sentence embeddings using MPNet. Cosine similarity is then calculated between sentence embeddings to determine semantic relationships.

A similarity graph is constructed where sentences are represented as nodes and semantic similarities as edges.

### Step 5: Extractive Summarization

TextRank is applied to the similarity graph to rank sentences according to their importance.

The highest-ranked sentences are selected and reordered according to their original position in the document to produce an extractive summary that retains the most significant information.

### Step 6: Abstractive Summarization

The extractive summary is further refined using the BART transformer model.

This stage generates a concise and human-readable summary that captures the overall meaning of the contract while improving readability and coherence.

### Step 7: Risk Detection

The system performs rule-based risk analysis by identifying predefined legal risk keywords and clauses.

Risk indicators are categorized into three levels:

* High Risk
* Medium Risk
* Low Risk

An overall risk level is assigned based on the frequency and severity of detected terms.

### Step 8: Sentiment Analysis

DistilBERT is used to analyze the sentiment of the summarized contract.

The output classifies the document as:

* Positive
* Neutral
* Negative

A confidence score is also generated to indicate prediction reliability.

### Step 9: Final Report Generation

The system compiles all analysis results into a comprehensive report containing:

* Extractive Summary
* Abstractive Summary
* Named Entities
* Risk Assessment
* Sentiment Analysis Results

This report provides users with a concise overview of the contract and highlights important legal information.

## Technologies Used

* Python
* spaCy
* Sentence Transformers (MPNet)
* NetworkX
* Scikit-learn
* BART (Facebook BART Large CNN)
* DistilBERT
* NumPy

## Key Features

* Automated legal document preprocessing
* Named Entity Recognition for legal contracts
* Semantic similarity analysis using sentence embeddings
* Extractive summarization with TextRank
* Abstractive summarization with BART
* Risk clause detection and classification
* Sentiment analysis using DistilBERT
* Comprehensive contract analysis report generation

## Workflow

Input Document → Preprocessing → Named Entity Recognition → Sentence Embeddings & Similarity Analysis → Extractive Summarization → Abstractive Summarization → Risk Detection → Sentiment Analysis → Final Report Generation

## Output

The system produces:

1. Named Entities extracted from the contract
2. Extractive Summary
3. Abstractive Summary
4. Risk Analysis Report
5. Sentiment Analysis Results
6. Final Contract Analysis Report

This enables users to quickly understand lengthy legal contracts and identify important clauses, risks, and overall document sentiment.
