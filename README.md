# 🏭 AI Content Factory

![AI Content Factory](AI%20Content%20Factory.PNG)

## 📌 Overview
The **AI Content Factory** is an automated n8n workflow designed to streamline your content creation process. By simply providing a single topic, the workflow leverages the power of OpenAI's GPT-4o to generate a complete, multi-platform content package and automatically saves it to your Google Drive.

## ✨ Features
- **YouTube Script:** Generates a 60-second YouTube Shorts script with a hook, body, and call-to-action.
- **TikTok Caption:** Creates a viral TikTok caption with relevant emojis.
- **Instagram Post:** Drafts an engaging Instagram post to boost audience interaction.
- **Blog Article:** Writes a well-structured SEO blog intro paragraph.
- **Thumbnail Prompt:** Provides a DALL-E image generation prompt for an eye-catching thumbnail.
- **Hashtags:** Suggests an array of trending and relevant hashtags.

## 🛠️ Prerequisites
To run this workflow, you will need the following credentials configured in n8n:
- **OpenAI API Key**
- **Google Drive OAuth2**

## 🚀 How to Use
1. Import the `AI Content Factory.json` workflow into your n8n instance.
2. Connect your OpenAI and Google Drive credentials.
3. Test the workflow by sending a `POST` request to the `/content-factory` webhook endpoint with the following JSON payload:
   ```json
   { "topic": "your topic here" }
   ```
4. Check your Google Drive for the beautifully generated content package!
