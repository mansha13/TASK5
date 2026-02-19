# My Portfolio - GitHub Pages Deployment

This is a simple static website portfolio hosted on GitHub Pages.

## 📋 Files Included

- **index.html** - Main HTML file with portfolio structure
- **style.css** - Styling for responsive design
- **script.js** - JavaScript for interactivity and smooth scrolling
- **README.md** - This documentation file

## 🚀 Features

- Responsive design that works on mobile, tablet, and desktop
- Smooth navigation and scrolling
- Modern gradient styling
- Interactive skill and project cards
- Contact section with links
- Hosted on GitHub Pages for free

## 📝 How to Deploy to GitHub Pages

### Step 1: Create a GitHub Repository
1. Go to [GitHub.com](https://github.com)
2. Create a new repository named: `<yourusername>.github.io`
   - Replace `<yourusername>` with your actual GitHub username
3. Make it Public
4. Click "Create repository"

### Step 2: Clone the Repository Locally
```bash
git clone https://github.com/<yourusername>/<yourusername>.github.io.git
cd <yourusername>.github.io
```

### Step 3: Add Website Files
Copy all files from this folder to your cloned repository:
- index.html
- style.css
- script.js
- README.md

### Step 4: Commit and Push to GitHub
```bash
git add .
git commit -m "Initial portfolio commit - GitHub Pages"
git push -u origin main
```

### Step 5: Verify GitHub Pages Settings
1. Go to your repository on GitHub
2. Click Settings → Pages
3. Verify that:
   - Source is set to "Deploy from a branch"
   - Branch is set to "main"
   - Folder is set to "/ (root)"
4. Wait 1-2 minutes for deployment

### Step 6: Access Your Website
Your portfolio will be live at: `https://<yourusername>.github.io`

## 📝 Git Commands Reference

### Basic Git Workflow
```bash
# Check status
git status

# Add all files
git add .

# Commit changes
git commit -m "Your commit message"

# Push to GitHub
git push origin main

# Pull latest changes
git pull origin main

# View commit history
git log

# Create a new branch
git checkout -b feature-branch

# Switch branches
git checkout main

# Delete a branch
git branch -d branch-name
```

### Reverting Commits
```bash
# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes)
git reset --hard HEAD~1

# Revert a specific commit
git revert commit-hash
```

### Handling Merge Conflicts
1. When conflicts occur, edit the file manually
2. Look for markers: `<<<<<<<`, `=======`, `>>>>>>>`
3. Choose which changes to keep
4. Remove the markers
5. Stage and commit the resolved file

## 🔄 Updating Your Portfolio

After making changes:
```bash
git add .
git commit -m "Update portfolio with new content"
git push origin main
```

GitHub Pages will automatically update within a few minutes.

## 🎨 Customization Tips

### Update Personal Information
- Edit `index.html` to change your name and description
- Update contact links with your actual email and social profiles

### Change Colors
- Edit the color codes in `style.css`
- Look for hex colors like `#667eea` and `#764ba2`

### Add More Projects
- Copy the `.project-card` div in `index.html`
- Update the project title and description

## 🌐 Branching Strategy

Recommended Git workflow:
1. Create a feature branch for new changes: `git checkout -b feature-name`
2. Make changes and commit locally
3. Create a pull request on GitHub
4. Review and merge to main
5. Delete the feature branch

## ❓ Interview Question Answers

### What is Git and why use it?
Git is a version control system that tracks changes in code. It enables:
- Collaboration with multiple developers
- History of all changes
- Ability to rollback to previous versions
- Branching and merging workflows

### How do you push code to GitHub?
```bash
git add .
git commit -m "message"
git push origin branch-name
```

### What is GitHub Pages?
GitHub Pages is a free static hosting service that deploys websites directly from GitHub repositories.

### Difference between static and dynamic websites?
- **Static**: Fixed HTML/CSS/JS files served to all users
- **Dynamic**: Server-generated content that changes based on user input/data

### What is continuous deployment?
Automatically deploying code to production whenever changes are pushed to the main branch. GitHub Pages does this automatically!

## 📚 Resources

- [GitHub Pages Documentation](https://pages.github.com/)
- [Git Documentation](https://git-scm.com/doc)
- [HTML/CSS/JavaScript References](https://developer.mozilla.org/)

## ✅ Deployment Checklist

- [ ] GitHub repository created as `<username>.github.io`
- [ ] Repository is set to Public
- [ ] All files committed and pushed
- [ ] GitHub Pages enabled with main branch
- [ ] Website accessible at `https://<username>.github.io`
- [ ] Website is responsive on mobile
- [ ] All navigation links work
- [ ] Contact links are updated with your information

---

**Deployed on:** GitHub Pages  
**Free Hosting:** ✅ Yes  
**Custom Domain:** Optional (can be added in Settings)
