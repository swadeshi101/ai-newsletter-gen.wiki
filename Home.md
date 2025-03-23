# AI-Powered Personalized Newsletter Generator

Welcome to the **AI-Powered Personalized Newsletter Generator** project! This project uses AI to curate and deliver personalized newsletters based on user preferences. It fetches articles from various RSS feeds, categorizes them using NLP, and generates customized newsletters for each user.

## Key Features
- **Personalized Newsletters**: Tailored to individual user interests.
- **AI-Powered Summarization**: Uses the `google/flan-t5-large` model to generate detailed summaries.
- **Structured Format**: Newsletters are organized into sections with clear headings and hyperlinks.
- **Scalable Architecture**: Designed for easy maintenance and future enhancements.

## Getting Started
To get started with the project, follow these steps:

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/your-username/AI-Newsletter-Generator.git

2. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt

3. **Run the Pipeline**:
   ```bash
   python app.py

*** This will:**

* Fetch articles from RSS feeds.

* Preprocess and categorize the articles.

* Generate personalized newsletters for each user.


# API Reference

This section documents the key functions and modules in the **AI-Powered Personalized Newsletter Generator**.

## `fetch_articles.py`
### `fetch_articles()`
Fetches articles from RSS feeds and saves them to `data/articles.json`.

## `preprocess_articles.py`
### `clean_text(text)`
Cleans and preprocesses the given text.

### `preprocess_articles()`
Preprocesses all articles and saves them to `data/articles.json`.

## `categorize_articles.py`
### `categorize_articles()`
Categorizes articles using NLP and saves them to `data/articles.json`.

## `personalize_newsletter.py`
### `generate_newsletter()`
Generates personalized newsletters for each user and saves them to the `newsletters/` folder.

## `utils/llm_helper.py`
### `generate_summary(text, max_length=200)`
Generates a detailed summary of the given text using the `google/flan-t5-large` model.

### `personalize_content(user, articles)`
Generates personalized newsletter content for a user.


## User Guide
This guide will walk you through how to use the AI-Powered Personalized Newsletter Generator.

Setting Up User Profiles
User profiles are defined in data/user_profiles.json. Each user has a set of interests that determine the type of articles they receive.

Example User Profile
 ```bash
{
    "Alex Parker": ["Tech", "AI", "Cybersecurity"],
    "Priya Sharma": ["Finance", "Startups", "Cryptocurrency"]
}

To add or modify user profiles, edit the data/user_profiles.json file.

