# Methoda Pilot Program - Deployment Guide

## 📦 Complete Package Overview

You now have a complete pilot-ready website with:

### **Public-Facing Pages:**
1. `landing-page.html` - Main marketing site
2. `guide.html` - Complete user documentation
3. `contact.html` - Professor outreach & support
4. `payment.html` - Student purchase flow
5. `app.html` - The actual Methoda application (your methoda-final.html)

### **Admin Tools:**
6. `admin.html` - Pilot key management (password-protected)

---

## 🚀 Quick Start: Launch Your Pilot in 30 Minutes

### **Step 1: Host the Files (5 minutes)**

**Option A: GitHub Pages (Free, Easiest)**
```bash
# Create a new GitHub repo
git init
git add .
git commit -m "Initial Methoda pilot launch"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/methoda.git
git push -u origin main

# Enable GitHub Pages:
# Go to repo Settings → Pages → Source: main branch → Save
# Your site will be at: https://YOUR_USERNAME.github.io/methoda/
```

**Option B: Netlify (Free, Drag & Drop)**
1. Go to netlify.com
2. Drag all HTML files into Netlify
3. Get instant URL: `https://random-name.netlify.app`
4. Optional: Add custom domain

**Option C: Vercel (Free, Fast)**
```bash
npm install -g vercel
vercel --prod
# Follow prompts, get instant deployment
```

### **Step 2: Configure Admin Panel (2 minutes)**

**CRITICAL: Change the admin password!**

Open `admin.html` and find line 329:
```javascript
const ADMIN_PASSWORD = 'methoda2024';  // CHANGE THIS!
```

Change to a secure password. This protects your key generation system.

### **Step 3: Update URLs (3 minutes)**

In all files, replace placeholder URLs with your actual deployment URL:

```bash
# Find and replace in all files:
# [YOUR_METHODA_URL] → https://your-actual-url.com
# hello@methoda.app → your-actual-email@domain.com
```

Files to check:
- `landing-page.html` (navigation links)
- `guide.html` (links to app)
- `contact.html` (form actions)
- `payment.html` (redirect URLs)
- `admin.html` (instructions template)

### **Step 4: Test Everything (10 minutes)**

**Public Flow:**
1. Visit `landing-page.html` → Check all navigation works
2. Click "Try Demo" → Verify `app.html` loads
3. Go through all 5 steps of the app
4. Export a design summary → Confirm PDF/print works
5. Check `guide.html` → All examples load
6. Submit `contact.html` form → Check console logs

**Admin Flow:**
1. Go to `admin.html`
2. Log in with your password
3. Generate 2-3 test keys (professor + student types)
4. Copy keys, test in payment flow
5. Export keys to CSV
6. Verify stats update correctly

### **Step 5: Generate Pilot Keys (10 minutes)**

**For Your First Professors:**

1. Go to `admin.html`
2. Generate Professor keys:
   - Type: Professor (Free)
   - Count: 5-10 (one per professor)
   - Email: (their actual email)
   - Notes: "Initial pilot cohort - Fall 2024"

3. Copy each key and email to professors with this template:

```
Subject: Methoda Pilot Access - Free for Your Research Methods Course

Hi [Professor Name],

Thanks for your interest in piloting Methoda! Here's your free access:

ACCESS KEY: [PASTE_KEY_HERE]

QUICK START:
1. Try the demo: [YOUR_URL]/app.html
2. Read the guide: [YOUR_URL]/guide.html
3. When ready, use your key for full access

WHAT YOU CAN DO:
- Unlimited research design projects
- See examples (Social Anxiety, Sleep studies)
- Export professional design summaries
- Generate student keys for your class

WHAT I NEED FROM YOU:
- 15 min: Try it yourself
- 5 min: Introduce to students (optional)
- 30 min: End-of-semester feedback call

Questions? Reply to this email or visit [YOUR_URL]/contact.html

Best,
[Your Name]
```

---

## 🎓 Professor Onboarding Workflow

### **Email Template: Initial Outreach**

Use the template in the deployment guide above, personalizing:
- Subject line with their institution
- Reference how you found them
- Mention specific courses they teach

### **Email Template: Student Keys**

When professor requests student keys:

```
Subject: Student Access Keys for [Course Name]

Hi [Professor],

Great! Here are [NUMBER] student access keys for your class:

[PASTE KEYS HERE - one per line]

STUDENT INSTRUCTIONS:
Have students:
1. Go to [YOUR_URL]/payment.html
2. Enter their access key (skips payment)
3. Start building research designs

MONITORING:
- Student progress dashboard: Coming soon
- For now, students export designs for submission
- They can email exports to you directly

Need more keys? Just let me know!

Best,
[Your Name]
```

---

## 💰 Payment Integration (Future)

Currently, `payment.html` has a **placeholder** for Stripe. To activate:

### **Option 1: Stripe Integration (Recommended)**

```javascript
// In payment.html, add Stripe script:
<script src="https://js.stripe.com/v3/"></script>

// Initialize Stripe:
const stripe = Stripe('pk_test_YOUR_PUBLISHABLE_KEY');

// Replace the demo payment handler with:
const {token} = await stripe.createToken(cardElement);

// Send to your backend:
const response = await fetch('YOUR_BACKEND_URL/create-payment', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({
    token: token.id,
    email: email,
    amount: 1500  // $15 in cents
  })
});
```

**Backend Setup (Node.js example):**
```javascript
const stripe = require('stripe')('sk_test_YOUR_SECRET_KEY');

app.post('/create-payment', async (req, res) => {
  const {token, email, amount} = req.body;
  
  const charge = await stripe.charges.create({
    amount: amount,
    currency: 'usd',
    source: token,
    description: 'Methoda Pilot - Student Access',
    receipt_email: email
  });

  // Generate access key
  const key = generateKey();
  
  // Save to database
  await saveKey(key, email);
  
  res.json({success: true, key: key});
});
```

### **Option 2: Manual Payment (Pilot Phase)**

For small pilot:
1. Professor emails you for student keys
2. You invoice them manually (if applicable)
3. Generate keys in admin panel
4. Email keys to professor
5. They distribute to students

---

## 📊 Analytics & Tracking

### **Google Analytics Setup (Optional)**

Add to all pages before `</head>`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-YOUR_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-YOUR_ID');
</script>
```

Track key events:
- Page views
- Demo starts
- Exports completed
- Contact form submissions
- Payment initiations

### **Simple Usage Tracking**

In `app.html`, add:

```javascript
// Track completion of each step
function trackStep(stepName) {
  if (typeof gtag !== 'undefined') {
    gtag('event', 'step_completed', {
      'event_category': 'research_design',
      'event_label': stepName
    });
  }
}
```

---

## 🔒 Security Checklist

- [ ] Changed admin password in `admin.html`
- [ ] Added HTTPS (automatic with GitHub Pages, Netlify, Vercel)
- [ ] No sensitive data in localStorage (currently safe)
- [ ] Form submissions sanitized (if adding backend)
- [ ] API keys not exposed in frontend code
- [ ] Payment processing via Stripe (if enabled)

---

## 📝 Pre-Launch Checklist

### **Content:**
- [ ] All URLs updated to actual domain
- [ ] Email addresses updated
- [ ] Testimonials added (or marked as placeholder)
- [ ] Pricing confirmed
- [ ] Guide examples tested

### **Functionality:**
- [ ] App loads and works through all 5 steps
- [ ] Export function works (print dialog opens)
- [ ] Admin panel generates keys
- [ ] Contact forms show submission confirmation
- [ ] Mobile responsive (test on phone)

### **Admin:**
- [ ] Admin password changed
- [ ] Test keys generated
- [ ] CSV export tested
- [ ] Instructions template downloaded

### **Communication:**
- [ ] Professor outreach email drafted
- [ ] Student instructions prepared
- [ ] Support response templates ready
- [ ] Feedback survey created (Google Forms)

---

## 🎯 Pilot Program Launch Strategy

### **Week 1: Soft Launch**
- Reach out to 2-3 trusted professors
- Get them to try the demo
- Collect immediate feedback
- Fix any critical bugs

### **Week 2-3: Pilot Cohort**
- Recruit 5-10 professors
- Distribute professor keys
- Help them introduce to students
- Monitor usage patterns

### **Week 4-8: Active Pilot**
- Professors use in classes
- Students build research designs
- Collect usage data
- Weekly check-ins with professors

### **Week 9-10: Feedback Collection**
- Send feedback surveys
- Schedule professor calls
- Analyze what worked/didn't
- Plan improvements

### **Week 11-12: Iteration**
- Implement top-requested features
- Fix reported issues
- Prepare for wider launch

---

## 💬 Communication Templates

### **Weekly Check-in (Professors)**

```
Subject: Quick Methoda Check-in - Week [X]

Hi [Professor],

Quick check-in on how Methoda is working in [Course]:

1. How many students are using it?
2. Any technical issues?
3. Any student feedback?
4. Need more access keys?

No need for a long response—even bullet points help!

Thanks,
[Your Name]
```

### **Student Support Response**

```
Subject: Re: Methoda Help - [Issue]

Hi [Student],

Thanks for reaching out! Here's how to fix that:

[SPECIFIC SOLUTION]

If you're still stuck:
1. Check the guide: [URL]/guide.html
2. Try the example studies first
3. Email me directly: [YOUR_EMAIL]

Good luck with your research!

Best,
[Your Name]
```

---

## 🐛 Common Issues & Fixes

### **"My project disappeared"**
→ Projects save in browser localStorage. If they cleared browser data, it's gone.
→ Future: Add cloud sync for paid accounts

### **"Export isn't working"**
→ Pop-up blocker. Have them allow pop-ups for your site.
→ Alternative: Copy/paste from the export modal

### **"Can't move to next step"**
→ Requirements not met. Check the progress hint text.
→ Most common: Forgot to add IV or DV in step 2

### **"Access key isn't working"**
→ Check if key is active in admin panel
→ Verify they're entering it correctly (copy/paste)
→ Check if key was already used

---

## 📈 Success Metrics

Track these to measure pilot success:

**Engagement:**
- Professors signed up: Target 10
- Students using: Target 200
- Designs completed: Target 500
- Exports generated: Target 300

**Quality:**
- Average steps completed: Target 4+
- Time spent building: Target 20+ min
- Repeat usage: Target 30%

**Feedback:**
- Professor NPS: Target 8+
- Student satisfaction: Target 75%+
- Would recommend: Target 80%+

---

## 🎓 Next Steps After Pilot

Based on feedback, prioritize:

1. **Cloud sync** - Don't lose projects
2. **Professor dashboard** - See student progress
3. **LMS integration** - Canvas, Blackboard, Moodle
4. **Collaboration mode** - Peer review features
5. **Advanced designs** - Factorial, longitudinal
6. **Mobile app** - Native iOS/Android

---

## 📞 Support

**For Technical Issues:**
- Check browser console for errors
- Test in incognito mode
- Try different browser
- Clear cache and reload

**For Pilot Questions:**
- Email: [YOUR_EMAIL]
- Response time: <24 hours
- Emergency: Add phone number

---

## 🎉 You're Ready!

You have everything you need to launch a successful pilot program:

✅ Professional landing page  
✅ Complete user guide  
✅ Payment/signup flow  
✅ Contact & support system  
✅ Admin panel for key management  
✅ Deployment instructions  
✅ Communication templates  

**Next Action:**
1. Deploy to GitHub Pages / Netlify / Vercel
2. Change admin password
3. Generate 10 professor keys
4. Send outreach emails
5. Launch! 🚀

---

*Good luck with your pilot program! Remember: iterate based on feedback, stay close to professors, and keep the pedagogy-first mindset.*
