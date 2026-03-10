# 🌊 Tide Table — Daily Email Setup Guide
**Pescatarian Low-Carb Dinner Suggestions at 5PM ET, every day**

---

## What You're Building
- A **Cloudflare Worker** (free, always-on) that serves today's dinner suggestion
- A **Make.com automation** that hits your worker at 5PM ET and emails you via Gmail

Total setup time: ~20 minutes. No coding required.

---

## PART 1: Deploy to Cloudflare Workers (free)

### Step 1 — Create a Cloudflare account
1. Go to **https://workers.cloudflare.com**
2. Click **"Sign Up"** → create a free account

### Step 2 — Create a new Worker
1. From your Cloudflare dashboard, click **"Workers & Pages"** in the left sidebar
2. Click **"Create Application"** → **"Create Worker"**
3. Give it a name like `tide-table-dinner`
4. Click **"Deploy"** (deploys a default worker first — we'll replace the code)

### Step 3 — Paste the Worker code
1. On the Worker page, click **"Edit Code"**
2. **Delete all existing code** in the editor
3. Open the file `meal-worker.js` (included with these instructions)
4. **Copy all the code** and paste it into the editor
5. Click **"Save and Deploy"**

### Step 4 — Get your Worker URL
After deploying, you'll see a URL like:
```
https://tide-table-dinner.YOUR-SUBDOMAIN.workers.dev
```
**Copy this URL — you'll need it in Part 2.**

To test it: open your URL in a browser. You should see a JSON response with tonight's dinner suggestion.

---

## PART 2: Set Up Daily Email with Make.com (free)

### Step 1 — Create a Make.com account
1. Go to **https://make.com**
2. Sign up for a free account

### Step 2 — Create a new Scenario
1. Click **"Create a new scenario"**
2. You'll see a blank canvas with a **"+"** button

### Step 3 — Add a Schedule trigger
1. Click the **"+"** → search for **"Schedule"**
2. Select **"Schedule"** (the clock icon)
3. Configure it:
   - **Run scenario**: Every Day
   - **At**: `17:00` (5:00 PM)
   - **Timezone**: `America/New_York`
4. Click **OK**

### Step 4 — Add an HTTP request module
1. Click the **"+"** after the Schedule module
2. Search for **"HTTP"** → select **"Make a Request"**
3. Configure:
   - **URL**: Paste your Cloudflare Worker URL from Part 1
   - **Method**: GET
   - **Parse response**: Yes
4. Click **OK**

### Step 5 — Add Gmail module
1. Click **"+"** after the HTTP module
2. Search for **"Gmail"** → select **"Send an Email"**
3. Click **"Add"** to connect your Google account → follow the login prompts
4. Configure the email:
   - **To**: your email address
   - **Subject**: Click the HTTP module's output → select `subject` field
     *(this will auto-fill with "🌊 Tonight's Dinner: [Meal Name]")*
   - **Content**: Switch to **HTML** mode → click HTTP output → select `html` field
5. Click **OK**

### Step 6 — Turn on your Scenario
1. Click **"Run once"** first to test it — check your inbox!
2. If it works, toggle the scenario **ON** (bottom left switch)
3. Make.com will now email you every day at 5PM ET 🎉

---

## Your Daily Email Will Include
- 🐟 The meal name, tag, and description
- 📊 Net carbs, protein, and cook time
- 📋 Step-by-step recipe instructions
- 🛒 Full shopping list

---

## Troubleshooting

**Worker not loading?**
- Make sure you saved and deployed after pasting the code
- Try adding `/json` to your URL to see raw data

**Make.com not sending email?**
- Check that the HTTP module shows a `200` status in test runs
- Make sure Gmail is properly connected (re-authorize if needed)
- Check your spam folder for the first email

**Wrong meal / wrong day?**
- The meal rotates daily based on day-of-year, automatically

---

## Want to Customize?
Open `meal-worker.js` and edit the `meals` array to add/remove dishes.
Each meal needs: `name`, `description`, `tag`, `carbs`, `protein`, `cookTime`, `recipe` (array), `shopping` (array).

---

*Built with Cloudflare Workers + Make.com + Gmail*
