# Digital--Envisioned-Funnel


A modern, fully functional lead capture and eBook sales funnel built with **Next.js**, **Tailwind CSS**, and **Framer Motion**, ready for **Vercel deployment**. Leads are automatically emailed via [Resend](https://resend.com) to `jnworkflow@gmail.com`.  

---

## Features

- Responsive hero section with Stripe checkout button.  
- Animated lead capture form.  
- Automatic email delivery for captured leads.  
- Social proof / benefits section.  
- Footer with legal links.  

---

## One-Click Vercel Deploy

[Click here to deploy on Vercel](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/Digital-Envisioned-Funnel)  

**Steps:**

1. Click the link above.  
2. Connect your GitHub account.  
3. Set the Environment Variable:  

| Key             | Value                       | Environment |
|-----------------|-----------------------------|------------|
| `RESEND_API_KEY` | Your Resend API key (from [resend.com](https://resend.com)) | Production |

4. Click **Deploy**.  

---

## Resend API Setup

1. Go to [https://resend.com](https://resend.com) and sign up.  
2. Navigate to **API Keys**.  
3. Click **Create API Key**.  
4. Copy the key (format: `re_XXXXXXXXXXXXXXXXXXXXXXXX`).  
5. Paste it into the **RESEND_API_KEY** environment variable when deploying.  

---

## Local Development

1. Clone the repo:

```bash
git clone https://github.com/YOUR_USERNAME/Digital-Envisioned-Funnel.git
cd Digital-Envisioned-Funnel
