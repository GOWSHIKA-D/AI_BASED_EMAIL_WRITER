# 📩 Smart Email Writer

## Overview

Smart Email Writer is an AI-powered web application that helps users generate professional and personalized emails instantly. Users simply provide the purpose of the email and select a preferred tone, and the application generates a complete email with an appropriate subject line, greeting, body, and closing.

This project leverages Generative AI to simplify email writing for students, professionals, and businesses.

---

## Features

* 📧 Generate complete emails automatically
* 🎯 Multiple email use cases

  * Leave Requests
  * Job Applications
  * Meeting Invitations
  * Customer Support Queries
  * Business Proposals
  * Thank You Emails
  * Follow-up Emails
* 😊 Tone customization

  * Professional
  * Formal
  * Friendly
  * Casual
  * Persuasive
  * Appreciative
  * Urgent
* ✨ Automatic subject line generation
* ⚡ Fast AI-powered responses
* 🌐 Simple and user-friendly Streamlit interface

---

## Technologies Used

* Python
* Streamlit
* Google Gemini API
* Generative AI

---

## Project Structure

```text
Smart-Email-Writer/
│
├── app.py
├── requirements.txt
├── README.md
└── assets/
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/smart-email-writer.git
cd smart-email-writer
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure API Key

Replace the API key in the application with your own Google Gemini API key.

```python
genai.configure(api_key="YOUR_API_KEY")
```

---

## Run the Application

```bash
python -m streamlit run app.py
```

The application will start locally and open in your browser.

---

## How It Works

1. Enter the purpose of the email.
2. Select the desired tone.
3. Click the Generate button.
4. The AI creates a complete email including:

   * Subject Line
   * Greeting
   * Email Body
   * Closing Statement

---

## Example Input

**Purpose:**

```text
Request leave for two days due to a family function.
```

**Tone:**

```text
Professional
```

---

## Example Output

**Subject:** Leave Request for Two Days

Dear Manager,

I hope you are doing well. I would like to request leave for two days to attend a family function. I will ensure that all my responsibilities are completed before my absence.

Thank you for your understanding.

Best Regards,
[Your Name]

---

## Future Enhancements

* Multiple language support
* Email templates
* Copy-to-clipboard feature
* Download email as PDF
* Email reply generation
* Grammar and tone improvement suggestions

---

## Author

**Gowshika D**

B.Tech Information Technology

---

## License

This project is intended for educational and learning purposes.
