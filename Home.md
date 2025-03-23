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

**This will:**

* Fetch articles from RSS feeds.

* Preprocess and categorize the articles.

* Generate personalized newsletters for each user.


## User Guide
This guide will walk you through how to use the AI-Powered Personalized Newsletter Generator.

Setting Up User Profiles
User profiles are defined in data/user_profiles.json. Each user has a set of interests that determine the type of articles they receive.

Example User Profile
 ```bash
  {
      "Alex Parker": ["Tech", "AI", "Cybersecurity"],
      "Priya Sharma": ["Finance", "Startups", "Cryptocurrency"]
  } ```

To add or modify user profiles, edit the data/user_profiles.json file.

**Viewing the Newsletters**
The generated newsletters are saved in the newsletters/ folder. Each newsletter is a Markdown file named after the user (e.g., Alex_Parker.md).

**Customizing RSS Feeds**

You can customize the RSS feeds by editing the RSS_FEEDS dictionary in scripts/fetch_articles.py. Add or remove feeds based on your preferences.

 ```bash

  RSS_FEEDS = {
      "Tech": ["https://techcrunch.com/feed/", "https://www.wired.com/feed/rss"],
      "Finance": ["https://www.bloomberg.com/feed/", "https://www.ft.com/rss"]
  }


**Adding New Features**

* Email Integration: Use an email API (e.g., SendGrid) to send newsletters via email.

* Scheduling: Implement a scheduler (e.g., cron jobs) to send newsletters daily or weekly.

* Advanced Personalization: Incorporate user feedback and behavior to refine personalization.

