# Spring Boot Project Setup Guide

A simple Spring Boot REST API with examples for DateTime, Greeting, Calculator, Random, and User CRUD operations.

---

## 🟠 Create Spring Boot Project in IntelliJ IDEA

### Method 1: Using Spring Initializr (Built-in)

#### Step 1: Create New Project
1. Open IntelliJ IDEA
2. Click **File** → **New** → **Project**
3. Select **Spring Initializr** from the left panel

#### Step 2: Configure Project
| Field | Value |
|-------|-------|
| Name | `my-spring-app` |
| Location | Choose your folder |
| Language | Java |
| Type | Maven |
| Group | `com.example` |
| Artifact | `my-spring-app` |
| Package name | `com.example.myspringapp` |
| JDK | 17 or higher |
| Packaging | Jar |

#### Step 3: Select Dependencies
- Click **Next**
- Search and add:
  - ✅ **Spring Web**
  - ✅ **Spring Boot DevTools** (optional, for auto-reload)
- Click **Create**

#### Step 4: Run the Project
1. Wait for Maven to download dependencies
2. Open `src/main/java/.../MySpringAppApplication.java`
3. Click the **green play button** ▶️ next to `main()` method
4. Or right-click → **Run**

### Method 2: Import Existing Project

1. **File** → **Open**
2. Select the folder containing `pom.xml`
3. Click **OK**
4. IntelliJ will auto-detect Maven and import

---

## 🔵 Create Spring Boot Project in Visual Studio Code

### Prerequisites

Install these VS Code extensions:
1. **Extension Pack for Java** (Microsoft)
2. **Spring Boot Extension Pack** (VMware)

To install:
- Press `Ctrl + Shift + X`
- Search for the extension name
- Click **Install**

### Method 1: Using Spring Initializr Extension

#### Step 1: Open Command Palette
- Press `Ctrl + Shift + P` (Windows/Linux)
- Press `Cmd + Shift + P` (Mac)

#### Step 2: Create Project
1. Type **Spring Initializr: Create a Maven Project**
2. Select it and press Enter

#### Step 3: Follow the Prompts
| Prompt | Selection |
|--------|-----------|
| Spring Boot version | `3.2.0` (or latest stable) |
| Language | Java |
| Group Id | `com.example` |
| Artifact Id | `my-spring-app` |
| Packaging type | Jar |
| Java version | 17 |

#### Step 4: Select Dependencies
- Search and select:
  - ✅ **Spring Web**
  - ✅ **Spring Boot DevTools**
- Press **Enter** to confirm

#### Step 5: Choose Location
- Select a folder to save the project
- VS Code will generate and open the project

#### Step 6: Run the Project

**Option A: Using Spring Boot Dashboard**
1. Click the **Spring Boot icon** in the sidebar (leaf icon)
2. Click the **play button** ▶️ next to your app

**Option B: Using Terminal**
```bash
./mvnw spring-boot:run
```
Or on Windows:
```bash
mvnw.cmd spring-boot:run
```

**Option C: Using Run Button**
1. Open `src/main/java/.../MySpringAppApplication.java`
2. Click **Run** above the `main()` method

### Method 2: Import Existing Project in VS Code

1. **File** → **Open Folder**
2. Select folder containing `pom.xml`
3. VS Code will auto-detect and configure

---

## 🌐 Using Spring Initializr Website (Works for Both IDEs)

### Step 1: Generate Project
1. Go to **https://start.spring.io**
2. Configure:

| Field | Value |
|-------|-------|
| Project | Maven |
| Language | Java |
| Spring Boot | 3.2.0 |
| Group | `com.example` |
| Artifact | `my-spring-app` |
| Packaging | Jar |
| Java | 17 |

3. Click **Add Dependencies**:
   - Spring Web
   - Spring Boot DevTools

4. Click **Generate** → Downloads a `.zip` file

### Step 2: Extract and Open
1. Extract the ZIP file
2. Open the folder in IntelliJ or VS Code

---

## 📝 Quick Comparison

| Feature | IntelliJ IDEA | VS Code |
|---------|--------------|---------|
| Built-in Spring Support | ✅ Yes (Ultimate) | Via Extensions |
| Spring Initializr | ✅ Built-in | ✅ Via Extension |
| Auto-complete | ✅ Excellent | ✅ Good |
| Debugging | ✅ Excellent | ✅ Good |
| Memory Usage | Higher | Lower |
| Price | Free (Community) / Paid (Ultimate) | Free |

---

## 🚀 Running This Project

```bash
mvn spring-boot:run
```

Or build and run the JAR:
```bash
mvn clean package
java -jar target/datetime-api-1.0.0.jar
```

---


## 📋 Requirements

- Java 17 or higher
- Maven 3.6+
