# 🎉 Reality Breaker - ダウンロードリスト

## ✅ JAR以外の全ファイル（ソースコード + ドキュメント）

アーカイブファイルは/mnt/user-data/outputsへの書き込みに問題があるため、
以下のファイルを個別にダウンロードしてください：

### 📁 ソースコード
```
RealityBreaker/
├── pom.xml
├── src/
│   └── main/
│       ├── java/com/smash/realitybreaker/
│       │   ├── RealityBreaker.java
│       │   ├── RealityBreakerCommand.java
│       │   └── RealityBreakerListener.java
│       └── resources/
│           └── plugin.yml
├── .github/
│   └── README.md
├── README.md
└── LICENSE
```

### 📄 個別ファイルリンク

#### ドキュメント
- [README-GitHub.md](computer:///mnt/user-data/outputs/README-GitHub.md) - GitHubのメインREADME
- [LICENSE](computer:///mnt/user-data/outputs/LICENSE) - MITライセンス
- [RELEASE-NOTES.md](computer:///mnt/user-data/outputs/RELEASE-NOTES.md) - リリースノート
- [GITHUB-SETUP.md](computer:///mnt/user-data/outputs/GITHUB-SETUP.md) - GitHub公開手順
- [COMPLETE-PACKAGE.md](computer:///mnt/user-data/outputs/COMPLETE-PACKAGE.md) - 完全ガイド

#### ソースコードファイル（以下の内容をコピーしてください）

---

## 📝 ソースコードの完全版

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

### `src/main/resources/plugin.yml`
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

### `.github/README.md`
```markdown
# Reality Breaker - Minecraft Plugin

Break the laws of reality in Minecraft 1.16.5

## Quick Start

1. Download the latest release
2. Put `RealityBreaker-1.0.0.jar` in your `plugins` folder
3. Restart server
4. Use `/rb` to get the item
5. Right-click to activate!

For full documentation, see [README.md](README.md)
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

## 🚀 GitHubにアップロードする手順

1. **GitHubで新規リポジトリ作成**
   - リポジトリ名: `RealityBreaker`
   - Public
   - READMEは初期化しない

2. **ローカルでプロジェクト作成**
   - 上記のファイルを全て配置
   - Javaファイルは[COMPLETE-PACKAGE.md](computer:///mnt/user-data/outputs/COMPLETE-PACKAGE.md)に記載

3. **GitHubにpush**
   ```bash
   git init
   git add .
   git commit -m "Initial commit - Reality Breaker v1.0.0"
   git branch -M main
   git remote add origin https://github.com/4xiz/RealityBreaker.git
   git push -u origin main
   ```

4. **リリース作成**
   - JARファイル: [RealityBreaker-1.0.0.jar](computer:///mnt/user-data/outputs/RealityBreaker-1.0.0.jar)
   - Tag: `v1.0.0`

---

## ℹ️ Note

Javaソースコードの完全版は **[COMPLETE-PACKAGE.md](computer:///mnt/user-data/outputs/COMPLETE-PACKAGE.md)** に記載されています。

全てのファイルを手動でダウンロードして、プロジェクト構造を再現してください。

---

**作者: 4xiz**
**ライセンス: MIT**
