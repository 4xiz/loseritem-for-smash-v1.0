# Reality Breaker - GitHub Repository Setup Guide

## 📁 Repository Structure

```
RealityBreaker/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/smash/realitybreaker/
│       │       ├── RealityBreaker.java
│       │       ├── RealityBreakerCommand.java
│       │       └── RealityBreakerListener.java
│       └── resources/
│           └── plugin.yml
├── .github/
│   └── README.md
├── .gitignore
├── LICENSE
├── README.md
└── pom.xml
```

## 🚀 How to Upload to GitHub

### 1. Create Repository on GitHub
1. Go to https://github.com/new
2. Repository name: `RealityBreaker`
3. Description: `Break the laws of reality in Minecraft 1.16.5`
4. Public repository
5. **DO NOT** initialize with README (we already have one)
6. Click "Create repository"

### 2. Upload Files

You have two options:

#### Option A: Using Git Command Line
```bash
cd /path/to/RealityBreaker
git init
git add .
git commit -m "Initial commit - Reality Breaker v1.0.0"
git branch -M main
git remote add origin https://github.com/4xiz/RealityBreaker.git
git push -u origin main
```

#### Option B: Using GitHub Web Interface
1. On the repository page, click "uploading an existing file"
2. Drag and drop all files from the RealityBreaker folder
3. Commit changes

### 3. Create a Release

1. Go to your repository page
2. Click on "Releases" (right sidebar)
3. Click "Create a new release"
4. Tag version: `v1.0.0`
5. Release title: `Reality Breaker v1.0.0 - Initial Release`
6. Description: Copy from RELEASE-NOTES.md
7. Upload `RealityBreaker-1.0.0.jar` as a binary
8. Click "Publish release"

### 4. Add Repository Topics

Add these topics to your repository for better discoverability:
- `minecraft`
- `minecraft-plugin`
- `spigot`
- `bukkit`
- `minecraft-1-16-5`
- `java`

## 📝 Repository Settings Recommendations

### About Section
- Description: `Break the laws of reality in Minecraft 1.16.5`
- Website: (Your server URL if you have one)
- Topics: Add the tags mentioned above

### Features to Enable
- ✅ Issues
- ✅ Discussions (optional, for community)
- ✅ Wiki (optional, for detailed documentation)

## 🎨 Optional: Add Repository Badges

Add these to the top of your README.md:
```markdown
[![Minecraft](https://img.shields.io/badge/Minecraft-1.16.5-brightgreen.svg)](https://www.spigotmc.org/)
[![Java](https://img.shields.io/badge/Java-8+-orange.svg)](https://www.java.com/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![GitHub release](https://img.shields.io/github/v/release/4xiz/RealityBreaker.svg)](https://github.com/4xiz/RealityBreaker/releases)
```

## 📦 Files Included

- ✅ Source code (Java files)
- ✅ Maven build configuration (pom.xml)
- ✅ Plugin configuration (plugin.yml)
- ✅ README.md (English documentation)
- ✅ LICENSE (MIT License)
- ✅ .gitignore (Git ignore rules)
- ✅ Compiled JAR (RealityBreaker-1.0.0.jar)

## 🎯 After Publishing

1. Share on:
   - SpigotMC forums
   - Minecraft subreddits
   - Discord servers
   - Your server community

2. Consider:
   - Adding screenshots/GIFs to README
   - Creating a YouTube demo video
   - Writing a SpigotMC resource page

---

**Your plugin is ready to be shared with the world!** 🌍
