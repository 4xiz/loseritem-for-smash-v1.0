# 🌌 Reality Breaker - Complete Package

## 📦 What You've Got

### ✅ Ready to Use
- **[RealityBreaker-1.0.0.jar](computer:///mnt/user-data/outputs/RealityBreaker-1.0.0.jar)** - The plugin (put in `plugins` folder)

### 📚 Documentation
- **[README-GitHub.md](computer:///mnt/user-data/outputs/README-GitHub.md)** - Main README for GitHub
- **[RELEASE-NOTES.md](computer:///mnt/user-data/outputs/RELEASE-NOTES.md)** - Release notes for v1.0.0
- **[GITHUB-SETUP.md](computer:///mnt/user-data/outputs/GITHUB-SETUP.md)** - How to upload to GitHub
- **[LICENSE](computer:///mnt/user-data/outputs/LICENSE)** - MIT License file

---

## 🚀 Quick Start for Server Owners

### 1. Installation
1. Download `RealityBreaker-1.0.0.jar` from the link above
2. Put it in your server's `plugins` folder
3. Restart your server

### 2. Usage
```
/rb
```
or
```
/realitybreaker
/reality
```

### 3. Activate
- Right-click with the item in hand
- Watch reality collapse! 🌌

---

## 📤 How to Publish on GitHub

### Method 1: Clone from Command Line
Since the source code is in the sandbox, you'll need to recreate it on your local machine:

1. **Create a new repository on GitHub**
   - Go to https://github.com/new
   - Name: `RealityBreaker`
   - Description: `Break the laws of reality in Minecraft 1.16.5`
   - Public
   - Do NOT initialize with README

2. **Download files from this session**
   - Download all files listed above
   - Extract if needed

3. **Recreate the source structure**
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
   ├── .gitignore
   ├── LICENSE
   ├── README.md
   └── pom.xml
   ```

4. **Upload to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit - Reality Breaker v1.0.0"
   git branch -M main
   git remote add origin https://github.com/4xiz/RealityBreaker.git
   git push -u origin main
   ```

### Method 2: Direct Upload via GitHub Web Interface
1. Create repository (as above)
2. Click "uploading an existing file"
3. Drag and drop all files
4. Commit!

### 3. Create Release
1. Go to Releases → Create new release
2. Tag: `v1.0.0`
3. Title: `Reality Breaker v1.0.0 - Initial Release`
4. Upload `RealityBreaker-1.0.0.jar` as binary
5. Publish!

---

## 📋 Source Code Files

Since you'll need to recreate the source structure, here are the key files:

### `pom.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.smash</groupId>
    <artifactId>RealityBreaker</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <name>RealityBreaker</name>
    <description>Break the laws of reality in Minecraft</description>

    <properties>
        <java.version>1.8</java.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.1</version>
                <configuration>
                    <source>${java.version}</source>
                    <target>${java.version}</target>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>3.2.4</version>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>shade</goal>
                        </goals>
                        <configuration>
                            <createDependencyReducedPom>false</createDependencyReducedPom>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
        <resources>
            <resource>
                <directory>src/main/resources</directory>
                <filtering>true</filtering>
            </resource>
        </resources>
    </build>

    <repositories>
        <repository>
            <id>spigotmc-repo</id>
            <url>https://hub.spigotmc.org/nexus/content/repositories/snapshots/</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>org.spigotmc</groupId>
            <artifactId>spigot-api</artifactId>
            <version>1.16.5-R0.1-SNAPSHOT</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
</project>
```

### `plugin.yml`
```yaml
name: RealityBreaker
version: '1.0.0'
main: com.smash.realitybreaker.RealityBreaker
api-version: 1.16
author: 4xiz
description: Break the laws of reality in Minecraft
commands:
  realitybreaker:
    description: Get the Reality Breaker item
    usage: /realitybreaker
    aliases: [rb, reality]
```

### `.gitignore`
```
target/
*.class
*.jar
!RealityBreaker-*.jar

# Maven
.mvn/
mvnw
mvnw.cmd

# IDE
.idea/
*.iml
.vscode/
.settings/
.project
.classpath

# OS
.DS_Store
Thumbs.db
```

---

## ✨ Features Summary

- 🌌 20-block chaos zone
- 🎨 Rainbow particle boundary
- 🎲 Random gravity & physics
- 🏗️ Virtual floating platforms
- 🎵 Eerie sound effects
- ⏱️ Auto-cleanup after 15s
- 💥 100% safe (no block destruction)
- 🔒 Single-use item
- 👤 Created by **4xiz**

---

## 🎯 Perfect For

- PvP battles (clutch plays)
- Server events
- Map showcases
- Pranking friends
- Creating chaos!

---

## 📞 Need Help?

See [GITHUB-SETUP.md](computer:///mnt/user-data/outputs/GITHUB-SETUP.md) for detailed instructions.

---

**"There is no truth in this world..."**

🌌 **Reality Breaker v1.0.0** by 4xiz 🌌

Enjoy breaking reality! 🚀
