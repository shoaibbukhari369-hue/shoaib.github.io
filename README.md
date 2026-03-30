# Shoaib Bukhari - Personal Branding Website

This is a high-performance, AI-integrated personal branding website built with React, Tailwind CSS, and Express.

## 🚀 Deployment Instructions

### Option 1: Google Cloud Run (AI Studio Default)
Your app is already configured for Google Cloud Run.
1. Click the **"Share"** button in AI Studio.
2. Your app will be deployed to a public URL.
3. To use a custom domain like `shoaibbukhari.com`, follow the "Manage Custom Domains" steps in the Google Cloud Console for your Cloud Run service.

### Option 2: Vercel (Free Subdomain)
To get a URL like `shoaibbukhari.vercel.app`:
1. Export this project as a ZIP or push it to GitHub.
2. Connect your GitHub repo to [Vercel](https://vercel.com).
3. Vercel will automatically detect the Vite project and deploy it.
4. Note: The Express backend (`server.ts`) will need to be adapted to Vercel Serverless Functions if you want the contact form to work there.

### Option 3: Netlify
1. Export the project.
2. Drag and drop the `dist` folder (after running `npm run build`) into [Netlify](https://netlify.com).
3. You can claim a free `shoaibbukhari.netlify.app` subdomain.

## 📧 Contact Form Setup
The contact form is currently set to log submissions to the server console. To receive real emails:
1. Sign up for a free account at [Resend](https://resend.com).
2. Get your API Key.
3. Add `RESEND_API_KEY` to your environment variables in AI Studio (Settings > Secrets).
4. Update the code in `server.ts` to use the Resend SDK.

## 🛠 How to Update
Simply tell the AI Assistant in AI Studio what changes you want to make (e.g., "Add a new project to my portfolio" or "Change the hero background color"), and it will update the code for you instantly.
