AI Customer Feedback Automation (n8n Workflow)
Overview:

This project is an automated workflow for processing and analyzing customer feedback using AI.

The system collects feedback through a form, classifies the sentiment using an AI model, and automatically routes the feedback to different processing pipelines depending on whether the feedback is positive, neutral, negative or mixed.

The goal of the workflow is to help businesses quickly understand customer experience and identify areas for improvement.

Features:

- Customer feedback form (n8n basic formular or tally question form)
- AI sentiment classification
- Automatic routing of feedback based on sentiment
- Extraction of positive and negative feedback points
- Storage of structured feedback data
- Logging of negative feedback for follow-up
- Documentation of customer experiences

Workflow:

1. A customer submits feedback through a form
2. The feedback text is processed by an AI model which classifies the sentiment into one of four categories:
  - positive
  - negative
  - neutral
  - mixed
3. A routing system (switch node) directs the feedback into different processing flows

Positive feedback:

Positive experiences are extracted and documented.

Neutral feedback:

Neutral feedback is analyzed and documented for review.

Negative feedback

Negative experiences are extracted into bullet points and stored in a spreadsheet for follow up and tracking.

Mixed feedback

Both positive and negative aspects are extracted seperately to help identify improvement opportunities.

Technology Stack

- n8n - workflow automation platform
- Ollama (gemma3:4b)- local LLM for sentiment analysis
- Groq API- additional LLM processing
- Google Sheets - structured logging of feedback data
- Google Docs- documentation of feedback analysis

Use case:

This workflow demonstrates how AI can be integrated into bussiness processes to_
- reduce manual feedback analysis
- quickly identify customer sastisfaction trends
- track complaints and improvement areas
- centralize customer experience data

Project Purpose:

This project was built as a learning excercise to explore_
- Workflow automation
- AI integration into real-world processes
- structured handling of unstructured text data
- automation of internal reporting

Future Improvements
Planned improvements include:
- automated customer follow-up emails
- severity classification for complaints
- alerting internal teams for critical issues
- dashboard for monthly feedback analytics
- improved survery fronted

  Author

  Trung Tan Pham
  Apprentice- Fachinformatiker für Anwendungsentwicklung
