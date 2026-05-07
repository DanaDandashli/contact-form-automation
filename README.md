# 📩 Contact Form Automation (Webhook → Google Sheets → Email Response)

## 🚀 Overview

This project is an automated workflow built using n8n that handles submissions from a custom HTML form (`Contact_Form.html`). It captures user input (name, email, message), stores it in Google Sheets, sends a confirmation email, and returns a response to the user.

---

## 🖥️ Frontend

### 📄 Contact_Form.html

A simple HTML form that collects:

- Name
- Email
- Message

### 🔗 Form Configuration

Make sure your form is configured like this:

```html
<form action="YOUR_N8N_WEBHOOK_URL" method="POST"></form>
```

---

## ⚙️ Workflow Features

- 🌐 **Webhook Trigger**
  - Connected to `Contact_Form.html`
  - Receives: `name`, `email`, `message`

- 📊 **Google Sheets Integration**
  - Appends submitted form data into a spreadsheet
  - Stores user information for later use

  ⚠️ You must configure:
  - Google Sheets Document ID
  - Sheet name

- 📧 **Automated Email Response**
  - Sends confirmation email to the submitted email
  - Subject: _"Thanks for filling out the form!"_

- 🔁 **Webhook Response**
  - Returns:

    ```
    Thanks for filling the form!
    ```

---

## 🧱 Workflow Architecture

```
Contact_Form.html
        ↓
Webhook Trigger (n8n)
        ↓
Check Email in Google Sheets
        ↓
Append OR Update Row
        ↓
Send Confirmation Email
        ↓
Respond to Webhook
```

---

## 🛠️ Technologies Used

- n8n (Workflow Automation)
- Google Sheets API
- Gmail
- HTML (Frontend Form)

---

## 📥 Setup Instructions

### 1. Import Workflow into n8n

- Upload the `.json` workflow file

### 2. Create Google Sheet for Storing Submissions

### 3. Configure Credentials

- Google Sheets
- Gmail

### 4. Update Webhook URL

- Replace `YOUR_N8N_WEBHOOK_URL` inside `Contact_Form.html`

### 5. Run the Form

- Open `Contact_Form.html` in your browser
- Submit data → workflow executes automatically

---

## 🧪 Example Input

```json
{
  "name": "John",
  "email": "john@example.com",
  "message": "Hello!"
}
```

---

## 📌 Use Cases

- Contact forms
- Lead capture systems
- Feedback collection

---

## 👨‍💻 Author

Dana Dandashli
GitHub: https://github.com/DanaDandashli
