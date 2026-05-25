# Webpack Project Deployment Guide

A complete guide for setting up a webpack project with ES modules and deploying to GitHub Pages.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Project Setup](#project-setup)
- [Development](#development)
- [Deployment to GitHub Pages](#deployment-to-github-pages)
- [Quick Deploy Reference](#quick-deploy-reference)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- Node.js (v14 or higher)
- npm
- Git
- GitHub account

## Project Setup

### Starting from a cloned empty repository

Assuming you have an empty GitHub repo cloned locally with `main` branch checked out.

### Phase 1: Initialize Project

```bash
# Initialize npm with ES modules
npm init -y --init-type=module
```

If you didn't use `--init-type=module`, edit `package.json` and add:
```json
"type": "module",
```

### Phase 2: Install Dependencies

```bash
# Install webpack and essential plugins
npm install --save-dev webpack webpack-cli html-webpack-plugin

# Install loaders (for CSS, HTML, images)
npm install --save-dev style-loader css-loader html-loader

# Optional: dev server for local development
npm install --save-dev webpack-dev-server
```

### Phase 3: Create Configuration

**Create `webpack.config.js`:**
```javascript
import path from "node:path";
import HtmlWebpackPlugin from "html-webpack-plugin";

export default {
  mode: "development",
  entry: "./src/index.js",
  output: {
    filename: "main.js",
    path: path.resolve(import.meta.dirname, "dist"),
    clean: true,
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: "./src/template.html",
    }),
  ],
  module: {
    rules: [
      {
        test: /\.css$/i,
        use: ["style-loader", "css-loader"],
      },
      {
        test: /\.html$/i,
        use: ["html-loader"],
      },
      {
        test: /\.(png|svg|jpg|jpeg|gif)$/i,
        type: "asset/resource",
      },
    ],
  },
};
```

### Phase 4: Create Project Structure

```bash
# Create source directory and files
mkdir src
touch src/index.js src/template.html src/styles.css
```

**`src/template.html`:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Project</title>
</head>
<body>
  <div id="content">
    <h1>Hello World</h1>
  </div>
</body>
</html>
```

**`src/index.js`:**
```javascript
import './styles.css';

console.log("Hello World");
// Your JavaScript code here
```

**`src/styles.css`:**
```css
body {
  font-family: sans-serif;
  margin: 0;
  padding: 20px;
}
```

### Phase 5: Configure Build Scripts

**Edit `package.json`** - add to `"scripts"`:**
```
{
  // ... other package.json stuff
  "scripts": {
    "build": "webpack",
    "dev": "webpack serve --open",
    "deploy": "git subtree push --prefix dist origin gh-pages"
  },
  // ... other package.json stuff
}

```

### Phase 6: Verify Setup

```bash

# Install
npm install  
# Build the project
npm run build

# Verify dist folder was created
ls dist
# Should see: index.html, main.js
```

Open `dist/index.html` in your browser to verify it works.

**Or use dev server:**
```bash
npm run dev
# Browser opens automatically at http://localhost:8080
```

### Phase 7: Git Setup

```bash
# Create .gitignore
echo "node_modules/
dist/" > .gitignore

# Initial commit
git add .
git commit -m "Initial project setup"
git push origin main
```

### Phase 8: Create gh-pages Branch

```bash
# Create orphan branch (clean, no history)
git checkout --orphan gh-pages

# Remove all files from staging
git rm -rf .

# Create empty initial commit
git commit -m "Initial gh-pages" --allow-empty
git push origin gh-pages

# Return to main
git checkout main
```

**Note:** `git checkout --orphan` creates a branch with no commit history, keeping your deployment branch clean and separate from source code.

## Development

### Running Locally

```bash
# Build once
npm run build

# Build with watch mode (rebuilds on file changes)
npx webpack --watch

# Development server with auto-reload
npm run dev
```

### Project Structure

```
project/
├── src/
│   ├── index.js          # Main JavaScript entry point
│   ├── template.html     # HTML template
│   ├── styles.css        # Stylesheet
│   └── (other assets)    # Images, etc.
├── dist/                 # Built files (generated, not committed)
├── webpack.config.js     # Webpack configuration
├── package.json          # Project dependencies and scripts
└── .gitignore           # Git ignore file
```

## Deployment to GitHub Pages

### Phase 9: Build and Deploy

```bash
# 1. Build the project
npm run build

# 2. Switch to gh-pages
git checkout gh-pages

# 3. Copy dist contents to gh-pages root
git checkout main -- dist
mv dist/* .
mv dist/.* . 2>/dev/null || true
rmdir dist

# 4. Commit and push
git add .
git commit -m "Deploy to GitHub Pages"
git push origin gh-pages

# 5. Return to main for development
git checkout main
```

### Phase 10: Configure GitHub Pages

1. Go to: `https://github.com/username/repo-name/settings/pages`
2. **Source**: Deploy from a branch
3. **Branch**: `gh-pages` / `root`
4. Click **Save**
5. Wait 1-2 minutes
6. Visit: `https://username.github.io/repo-name/`

## Quick Deploy Reference

For future updates after changing code:

```bash
# On main branch - commit changes
git add .
git commit -m "Update feature"
git push origin main

# Build and deploy
npm run build
git checkout gh-pages
git checkout main -- dist
mv dist/* . && rmdir dist
git add .
git commit -m "Update deployment"
git push origin gh-pages
git checkout main
```

## One-Line Deploy Script

Add to `package.json`:
```json
"deploy": "npm run build && git checkout gh-pages && git checkout main -- dist && mv dist/* . && rmdir dist && git add . && git commit -m \"Deploy\" && git push origin gh-pages && git checkout main"
```

Then deploy with:
```bash
npm run deploy
```

## Troubleshooting

### Build fails

**Error: Cannot find module 'webpack' or loaders**
```bash
# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

**Error: Module parse failed for CSS**
- Verify `style-loader` and `css-loader` are installed
- Check webpack.config.js module rules
- Ensure CSS file is imported in index.js

**Error: Can't resolve image**
- Verify `asset/resource` rule in webpack config
- Check image path in source files
- Ensure image file exists in src/

### 404 on GitHub Pages

- Wait 2-3 minutes after pushing
- Verify files are at root of gh-pages branch (not in dist folder)
  ```bash
  git checkout gh-pages
  ls
  # Should see: index.html, main.js, (assets)
  # Should NOT see: dist/, src/, webpack.config.js
  ```
- Check repo Settings → Pages configuration
- Ensure branch is `gh-pages` and folder is `/ (root)`

### Images not loading

- Verify `asset/resource` rule in webpack.config.js
- Check that images are imported or referenced correctly in source
- Inspect `dist` folder after build to see if images were copied
- Check browser console for 404 errors

### CSS not working

- Verify `style-loader` and `css-loader` are in package.json
- Check webpack.config.js has CSS rule configured
- Ensure CSS is imported in index.js: `import './styles.css';`
- Check browser dev tools to see if styles are applied

### Module not found errors

```bash
# Clear npm cache and reinstall
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

### Changes not appearing on GitHub Pages

- Clear browser cache (Ctrl+Shift+R / Cmd+Shift+R)
- Verify you pushed to gh-pages branch: `git push origin gh-pages`
- Check GitHub Pages settings to confirm correct branch
- Wait a few minutes for GitHub to rebuild

## Additional Notes

### ES Modules vs CommonJS

This guide uses ES modules (`"type": "module"` in package.json and `import` statements). If you prefer CommonJS:
- Remove `"type": "module"` from package.json
- Use `require()` instead of `import`
- Use `module.exports` instead of `export default`
- Change webpack.config.js to use `const` and `module.exports`

### npx vs npm run

| Command | Description |
|---------|-------------|
| `npx webpack` | Runs webpack directly |
| `npm run build` | Runs `webpack` as defined in package.json scripts |
| `npx webpack serve` | Runs webpack-dev-server |
| `npm run dev` | Runs `webpack serve --open` as defined in package.json |

Use `npm run` commands for consistency and to document available scripts in package.json.

### Customizing Webpack Config

**Multiple entry points:**
```javascript
entry: {
  main: "./src/index.js",
  admin: "./src/admin.js",
},
output: {
  filename: "[name].js",
  // ...
}
```

**Production mode:**
```javascript
mode: "production",  // Enables minification and optimizations
```

**Source maps:**
```javascript
devtool: "source-map",  // For easier debugging
```

## License

MIT - Feel free to use this guide for your projects.
