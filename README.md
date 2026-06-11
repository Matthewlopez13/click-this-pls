# 🤠 Toy Story Movie Date Invitation 🎬

A beautiful, interactive movie date invitation website with 3D design, animations, and email notifications!

## 📁 Files Included

- **index.html** - Main invitation page with itinerary planner
- **thankyou.html** - Beautiful thank you page with quote
- **responses.html** - Dashboard to track all responses
- **README.md** - This file

## 🚀 Quick Setup

### 1. Upload to GitHub Pages
1. Create a new GitHub repository (name it `toy-story-date`)
2. Upload all files (`index.html`, `thankyou.html`, `responses.html`)
3. Go to **Settings** → **Pages** → Set source to `main` branch
4. Your site will be live at: `https://yourusername.github.io/toy-story-date/`

### 2. Set Up Email Notifications (Optional but Recommended!)

**Step 1: Get Your Web3Forms API Key**
- Go to https://web3forms.com
- Click "Sign Up" (free, no credit card needed)
- Create an account and log in
- In your dashboard, you'll find your **Access Key**

**Step 2: Update index.html**
1. Open `index.html` in a text editor
2. Find this line (around line 220):
```javascript
formData.append('access_key', 'eb521f5c-2e6f-4f2b-8f7a-your_web3forms_key');
```
3. Replace `eb521f5c-2e6f-4f2b-8f7a-your_web3forms_key` with your actual Web3Forms key

**Step 3: Test It!**
- Open your invitation page
- Click YES
- Fill out the itinerary and click "Confirm Date Plan"
- Check your email! You'll receive all her choices 📧

---

## 📊 Where to Find Her Response

### **Option 1: Email Notification** ✅ (Recommended)
When she fills out the itinerary, you'll get an email with:
- Date she chose
- Time preference
- Theater/Location
- Snack selections
- Any special notes

### **Option 2: Responses Dashboard**
Click the **"📊 View My Responses"** button on the thank you page to see:
- All responses stored locally
- Manual entry form (backup)
- Response statistics

### **Option 3: Browser Storage**
- Responses are saved in browser's LocalStorage
- Check the **responses.html** page to view them

---

## 🎨 Customization

### Change the Quote
Edit `thankyou.html` and find:
```html
<div class="quote-text">
    I really want us to make this work, and I promise I won't ghost you again. I've missed you so much, and I love you so much.
</div>
```

### Change Your Name
Edit `thankyou.html` and find:
```html
<div class="quote-author">— From the heart 💕</div>
```
Replace with your name, e.g., `— From Matthew 💕`

### Add More Time Options
Edit `index.html` and add to the time dropdown:
```html
<option value="10:00 PM (Late Night)">10:00 PM (Late Night)</option>
```

### Customize Snacks
Edit `index.html` and modify the snacks list:
```html
<option value="sushi">🍣 Sushi</option>
<option value="burger">🍔 Burgers</option>
```

---

## 🌟 Features

✨ **Beautiful Design**
- Animated gradient backgrounds
- 3D floating cards
- Smooth transitions and animations
- Confetti effects

🎮 **Interactive Elements**
- Playful "NO" button that runs away
- Animated emojis and bouncing effects
- Smooth form validation

📧 **Email Notifications**
- Free Web3Forms integration
- Automatic email when she submits
- Backup manual entry option

📱 **Fully Responsive**
- Works on desktop, tablet, and mobile
- Optimized for all screen sizes

---

## 💌 The Quote

The website features this heartfelt quote on the thank you page:

> *"I really want us to make this work, and I promise I won't ghost you again. I've missed you so much, and I love you so much."*

Perfect for winning her heart! 💕

---

## 🆘 Troubleshooting

**Problem**: Email notifications not working
- Make sure you replaced the access key in `index.html`
- Check that Web3Forms is set up correctly
- Test with the manual entry form as backup

**Problem**: Pages not loading on GitHub
- Make sure all files are in the root directory
- GitHub Pages sometimes takes a few minutes to update
- Clear your browser cache

**Problem**: Responses not showing
- Check the browser console (F12 → Console)
- Make sure LocalStorage is enabled
- Try using the manual entry form

---

## 📬 Support

If something doesn't work:
1. Check the browser console (F12 → Console tab)
2. Try the manual entry form as a backup
3. Test locally before uploading to GitHub

---

## 🎁 Good Luck!

We believe in you! This invitation is absolutely beautiful and heartfelt. We hope she says yes! 🤠💕

Good luck with your movie date! 🎬✨

---

*Created with ❤️ for your special someone*
