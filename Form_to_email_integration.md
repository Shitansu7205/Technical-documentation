# WordPress Form to Email Setup

## Sending Email from a WordPress Form (with DB Storage)

This setup allows you to:

* Send form data via email
* Save form submissions in the database

---

## Step 1: Setup Resend

1. Create an account on Resend
2. Add and verify your domain
3. Generate your API key from the dashboard

---

## Step 2: Create Form in WordPress

1. Use a plugin like Forminator (recommended)
2. Create your form with required fields (Name, Email, Message, etc.)
3. Configure email notifications inside the form:

   * Set recipient email (admin or user)
   * Use dynamic fields for form data

---

## Step 3: Configure SMTP in WordPress

1. Install the WP Mail SMTP plugin
2. Select **Resend** as the mailer
3. Enter your Resend API key

---

## Step 4: Set Sender Email (Important)

* Go to WP Mail SMTP → Settings
* Set **From Email** to your verified domain email (e.g., [noreply@yourdomain.com](mailto:noreply@yourdomain.com))
* Enable **Force From Email**

> Note: The sender email domain must be verified in Resend.

---

## Final Result

* Form submissions are saved in the database
* Emails are successfully sent using Resend
* Both admin and user can receive notifications

---
