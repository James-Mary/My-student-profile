# 📚 Complete Deployment Guide: Student Profile to AWS Amplify
## ENGR. IFEANYI JAMES CHIBUEZE - LIONTECH ACADEMY CANADA

---

## 🎯 Overview
This guide will walk you through deploying your student profile website from your local machine to the web using:
- **Git Bash** (Version Control)
- **GitHub** (Repository Hosting)
- **AWS Amplify** (Web Hosting & Deployment)

**Total Time Required:** ~20-30 minutes

---

## 📋 Prerequisites
Before starting, ensure you have:

1. **Git Bash** installed ([Download here](https://git-scm.com/))
   - Verify: Open Git Bash and run: `git --version`

2. **GitHub Account** ([Create free account](https://github.com))
   - You'll need this to host your code

3. **AWS Account** ([Create free account](https://aws.amazon.com/free/))
   - AWS Amplify has free tier (perfect for students!)

4. **Text Editor/IDE** (VS Code recommended)

5. Your `index.html` file (already created in `WEEK 6 GIT PROJECT` folder)

---

## 🚀 STEP-BY-STEP DEPLOYMENT

### **STEP 1: Initialize Git Repository Locally**

#### 1.1 Open Git Bash
- Right-click in your `WEEK 6 GIT PROJECT` folder
- Select **"Git Bash Here"**

#### 1.2 Initialize Git
```bash
git init
```
Output should show: `Initialized empty Git repository in ...`

#### 1.3 Configure Git (First Time Only)
```bash
git config --global user.name "ENGR. IFEANYI JAMES CHIBUEZE"
git config --global user.email "your-email@example.com"
```
Replace `your-email@example.com` with your actual email

#### 1.4 Verify Configuration
```bash
git config --global user.name
git config --global user.email
```

---

### **STEP 2: Create Files for Deployment**

#### 2.1 Create .gitignore (Optional but recommended)
```bash
echo "node_modules/" > .gitignore
echo ".DS_Store" >> .gitignore
echo ".env" >> .gitignore
```

#### 2.2 Verify Your File Structure
Your folder should contain:
```
WEEK 6 GIT PROJECT/
├── index.html
└── .gitignore (optional)
```

Check with:
```bash
ls -la
```

---

### **STEP 3: Commit Your Code to Local Git**

#### 3.1 Stage All Files
```bash
git add .
```

#### 3.2 Verify Staged Files
```bash
git status
```
You should see `index.html` listed as "Changes to be committed"

#### 3.3 Create First Commit
```bash
git commit -m "Initial commit: Add student profile index.html"
```

#### 3.4 Check Commit History
```bash
git log
```

---

### **STEP 4: Create Repository on GitHub**

#### 4.1 Go to GitHub
- Visit: https://github.com/new
- You must be logged in

#### 4.2 Create Repository
Fill in the form:
- **Repository name:** `student-profile` (or any name you prefer)
- **Description:** `Professional student profile for ENGR. IFEANYI JAMES CHIBUEZE`
- **Public/Private:** Select **Public** (required for Amplify free tier)
- **Add README:** Uncheck (we'll skip this)
- **Add .gitignore:** Skip (we already have one)

**Click: Create Repository**

#### 4.3 Copy Remote URL
After creation, you'll see a green "Code" button. Click it and copy the **HTTPS** URL. It will look like:
```
https://github.com/YOUR-USERNAME/student-profile.git
```

---

### **STEP 5: Connect Local Git to GitHub**

#### 5.1 In Git Bash, Add Remote
```bash
git remote add origin https://github.com/YOUR-USERNAME/student-profile.git
```
Replace `YOUR-USERNAME` with your actual GitHub username

#### 5.2 Verify Remote Connection
```bash
git remote -v
```
Should show two lines with your URL

#### 5.3 Push Code to GitHub
```bash
git branch -M main
git push -u origin main
```

#### 5.4 Enter GitHub Credentials
- For HTTPS, GitHub may ask for credentials
- Enter your GitHub username and password
- If using Personal Access Token: [Create one here](https://github.com/settings/tokens)

#### 5.5 Verify on GitHub
- Go to your repository: `https://github.com/YOUR-USERNAME/student-profile`
- You should see your `index.html` file uploaded ✅

---

### **STEP 6: Deploy to AWS Amplify**

#### 6.1 Go to AWS Amplify Console
- Visit: https://console.aws.amazon.com/amplify/
- Sign in with your AWS account

#### 6.2 Create New App
- Click **Create App**
- Select **Host web app**

#### 6.3 Connect GitHub Repository
1. Select **GitHub** as source
2. Click **Connect repository**
3. GitHub will ask for authorization
4. Authorize AWS Amplify to access your repositories
5. Select:
   - **Repository:** `student-profile` (your repo name)
   - **Branch:** `main`
6. Click **Next**

#### 6.4 Configure Build Settings
- Keep default settings (since we don't need a build process for static HTML)
- Click **Next**

#### 6.5 Review Your App Settings
- Review all settings
- Click **Create app and deploy**

#### 6.6 Wait for Deployment
- AWS Amplify will now:
  - Build your app
  - Deploy your website
  - Generate a live URL
  
- This takes 2-3 minutes. You'll see a green checkmark when complete ✅

#### 6.7 Access Your Live Website
Once deployment completes:
- Click on the generated URL (e.g., `https://main.d1234.amplifyapp.com`)
- Your student profile is now LIVE on the internet! 🎉

---

## 🔄 Making Updates (After Initial Deployment)

Whenever you update your `index.html`:

### In Git Bash:
```bash
# Make changes to index.html in your editor

# Stage changes
git add index.html

# Commit changes
git commit -m "Update: [describe your change]"

# Push to GitHub
git push origin main
```

**AWS Amplify will automatically detect the update and redeploy!** ✅

---

## 🆘 Troubleshooting

### Problem: "fatal: not a git repository"
**Solution:** Make sure you're in the correct folder and ran `git init`
```bash
cd "WEEK 6 GIT PROJECT"
git init
```

### Problem: "remote origin already exists"
**Solution:** Remove the existing remote and add the correct one
```bash
git remote remove origin
git remote add origin https://github.com/YOUR-USERNAME/student-profile.git
```

### Problem: GitHub asks for password (after setting SSH)
**Solution:** Use Personal Access Token instead:
1. Create token: https://github.com/settings/tokens
2. When asked for password, paste the token

### Problem: Amplify deployment stuck
**Solution:** 
1. Check the Amplify dashboard for error logs
2. Ensure your `index.html` is in the repository root
3. Try redeploying manually in Amplify console

### Problem: Can't access your live website
**Solution:**
1. Wait 5 minutes for DNS propagation
2. Clear browser cache (Ctrl+Shift+Del)
3. Try in incognito mode

---

## 📊 Monitoring Your Deployment

### Check Deployment Status:
1. Go to https://console.aws.amazon.com/amplify/
2. Click your app
3. Monitor deployment pipeline
4. View live logs in real-time

### Custom Domain Name (Optional):
1. In Amplify console → Domain management
2. Add custom domain (e.g., `ifeanyi-profile.com`)
3. Follow DNS configuration steps

---

## 💡 Pro Tips

✅ **Enable Auto-deployment:** Amplify automatically deploys when you push to GitHub
✅ **Create multiple branches:** Try `dev` and `main` branches for staging
✅ **Use Pull Requests:** For major changes, create PRs before merging to main
✅ **Monitor with CloudWatch:** AWS provides free metrics and logs
✅ **Cache invalidation:** Amplify handles this automatically

---

## 📱 Verify Responsiveness

Your profile is fully responsive! Test on:
- Desktop browser (Chrome, Firefox, Safari)
- Tablet (iPad, Android)
- Mobile phone (iPhone, Android)

All devices should display properly thanks to the CSS media queries.

---

## 🎓 What You've Learned

✅ Git version control basics
✅ GitHub repository management
✅ Continuous deployment with AWS Amplify
✅ Connecting local projects to the cloud
✅ Web hosting and deployment

---

## 🔗 Useful Links

- **Git Documentation:** https://git-scm.com/doc
- **GitHub Guides:** https://guides.github.com
- **AWS Amplify Docs:** https://docs.amplify.aws/
- **AWS Free Tier:** https://aws.amazon.com/free/
- **HTML/CSS Reference:** https://developer.mozilla.org/

---

## 🎉 Congratulations!

Your professional student profile is now live on the internet! 
Share your unique Amplify URL with:
- LIONTECH ACADEMY CANADA
- Potential employers
- Colleagues and mentors

**Next Steps:**
1. Update the profile with your real social media links
2. Add a contact form for job inquiries
3. Add more projects as you complete them
4. Deploy additional projects using the same process

---

**Created:** March 2026
**For:** ENGR. IFEANYI JAMES CHIBUEZE
**Institution:** LIONTECH ACADEMY CANADA
**Specializations:** DevOps | Cybersecurity | AI | Cloud Computing

---
