# Group-4

# Community Help Desk System

**A web-based system for managing community concerns and reports**

> **Team members: work only on the `Revision-1` branch. Do not merge it into `main`, and do not use `main` for project work.**

## Contents

- [Overview](#overview)
- [Features](#features)
- [Built With](#built-with)
- [Requirements](#requirements)
- [Getting the Code](#getting-the-code)
- [Running the System](#running-the-system)
- [Database](#database)
- [Demo Accounts](#demo-accounts)
- [Connecting Phones](#connecting-phones)
- [Git Rules](#git-rules)
- [Troubleshooting](#troubleshooting)
- [Limitations and Security](#limitations-and-security)
- [Team Members and Contributions](#team-members-and-contributions)

## Overview

The Community Help Desk System is a web-based platform designed to make barangay services and community concern reporting more convenient, accessible, and organized. It allows residents to submit complaints, incident reports, infrastructure-related concerns, and service requests online. It also helps barangay personnel manage resident records, process requests, review reports, and monitor the status of transactions through a centralized system.

This is a classroom and demonstration project.

## Features

**For residents**

- Submit complaints online
- File incident reports
- Report infrastructure-related concerns
- Request barangay services

**For barangay personnel**

- Manage resident records
- Process service requests
- Review reports
- Monitor the status of transactions in one centralized system

## Built With

| Part | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3.4.2 |
| Front end | Thymeleaf, HTML, CSS |
| Database | Microsoft Access (`.accdb`) |
| Database connection | UCanAccess 5.0.1 |
| Build tool | Apache Maven |

## Requirements

- Windows 10 or 11
- [JDK 17 or newer](https://adoptium.net/temurin/releases/)
- [Apache Maven 3.9 or newer](https://maven.apache.org/download.cgi)
- [Git](https://git-scm.com/downloads)
- [Visual Studio Code](https://code.visualstudio.com/) (recommended), with **Extension Pack for Java** and **Maven for Java**
- Internet connection for downloading dependencies
- At least 2 GB of free storage

Microsoft Access does **not** need to be installed to run the system.

### Installing Java

1. Download the JDK 17 `.msi` installer for Windows x64.
2. Run it. If offered, enable adding Java to PATH and setting `JAVA_HOME`.

### Installing Maven

1. Download the binary zip and extract it to a permanent folder, such as `C:\Program Files\Apache\Maven`.
2. Search Windows for **Edit the system environment variables**, then open **Environment Variables**.
3. Under **System Variables**, create `MAVEN_HOME` and set it to the extracted folder, for example `C:\Program Files\Apache\Maven\apache-maven-3.9.x` (use your actual folder name).
4. Edit `Path`, add `%MAVEN_HOME%\bin`, and save.
5. Close and reopen PowerShell.

### Check your installation

```
java -version
javac -version
mvn -version
git --version
```

## Getting the Code

### First-time setup

1. On GitHub, click **Code** and copy the HTTPS URL.
2. In PowerShell, create and open a folder for the project:
   ```
   mkdir C:\CommunityHelpDesk
   cd C:\CommunityHelpDesk
   ```
3. Clone only the `Revision-1` branch, replacing `REPOSITORY-URL` with the URL you copied:
   ```
   git clone --branch Revision-1 --single-branch REPOSITORY-URL
   ```
4. Open the project:
   ```
   cd CommunityHelpDesk_Java_System
   git branch --show-current
   code .
   ```

The branch command must show `Revision-1`.

### If you already have the repository

Inside the project folder:

```
git fetch origin Revision-1
git switch --track -c Revision-1 origin/Revision-1
```

If you already have a local `Revision-1` branch, use `git switch Revision-1` instead of the second command. Then update it:

```
git pull origin Revision-1
```

## Running the System

### Project structure

```
CommunityHelpDesk_Java_System/
├── pom.xml
├── README_SETUP.txt
├── data/
│   └── community_helpdesk.accdb
└── src/
    └── main/
        ├── java/ph/communityhelpdesk/
        └── resources/
            ├── application.properties
            ├── static/
            └── templates/
```

### Start the application

Open a terminal in the folder that contains `pom.xml`, then run:

```
mvn clean
mvn spring-boot:run
```

The first launch takes longer because Maven downloads dependencies. When you see `Started CommunityHelpDeskApplication`, open:

```
http://localhost:8080
```

You should see the login page. Keep the terminal open while using the system. Press `Ctrl + C` to stop it.

## Database

The database is located at `data/community_helpdesk.accdb`.

- Keep it in the `data` folder and do not create a second one with a different name.
- If the project already includes a database, preserve it.
- Back it up regularly, and before making changes.
- Do not edit it while the application is running.
- Do not delete it to fix startup problems.
- Each computer running the system has its own separate local database.

## Demo Accounts

These are the initial logins, if they have not been changed in the database. They are for classroom demonstrations only.

| Account | Username | Password |
|---|---|---|
| Administrator | `admin` | `admin123` |
| Staff | `staff` | `staff123` |
| Official | `official` | `official123` |
| Resident | `resident` | `resident123` |

**Change these passwords before any real deployment.**

## Connecting Phones

The system runs on one host computer, and phones open it in a browser. The computer and phones must be on the **same Wi-Fi network**. Use a trusted private network only.

1. Make sure `src/main/resources/application.properties` has these settings, then restart the application if you changed them:
   ```
   server.port=8080
   server.address=0.0.0.0
   ```
2. On the host computer, run `ipconfig` and find the Wi-Fi adapter's **IPv4 Address**.
3. If Windows Firewall blocks the connection, open **Windows Defender Firewall with Advanced Security** and create an **Inbound Rule**: Port → TCP → specific local port `8080` → Allow the connection → **Private only**. Name it `Community Help Desk - Port 8080`.
4. Check that the server is listening. You should see `0.0.0.0:8080` marked `LISTENING`:
   ```
   netstat -ano | findstr :8080
   ```
5. On each phone, open `http://COMPUTER-IP:8080`, replacing `COMPUTER-IP` with the address from step 2.

During a demonstration, keep the host computer on, connected, awake and running the application.

## Git Rules

1. Check your branch before editing, committing, pulling or pushing. It must be `Revision-1`:
   ```
   git status --short --branch
   ```
2. Pull only from `Revision-1`. Do not run `git pull origin main`.
3. Push only to `Revision-1`. Never push to `main`.
4. Never run `git merge main` or `git merge origin/main`.
5. Never create or approve a pull request that merges `Revision-1` into `main`.
6. Coordinate with teammates before editing the same files.

To share your work:

```
git status
git add .
git commit -m "Describe your changes"
git push origin Revision-1
```

Check the `git status` list first, because `git add .` stages every changed file, which can include the database.

Repository administrators can also turn on branch protection for `main` in GitHub.

## Troubleshooting

| Problem | What to do |
|---|---|
| `mvn is not recognized` | Check the Maven installation, `MAVEN_HOME` and `Path`, then restart PowerShell or VS Code. |
| `java is not recognized` | Install JDK 17, set `JAVA_HOME`, add the JDK `bin` folder to `Path`, then restart PowerShell. |
| Port 8080 is already in use | Run `netstat -ano \| findstr :8080` and note the PID. Only if it is an old Help Desk process, run `taskkill /PID YOUR_PID /F`. |
| Phone says "This site can't be reached" | Check that the app is running, both devices are on the same Wi-Fi (not mobile data), the IP address is correct, the firewall allows port 8080, and `server.address=0.0.0.0` is set. Guest networks may block devices from reaching each other. |
| Database file not found | Check that `data/community_helpdesk.accdb` exists and that you are running from the project folder. |
| Changes are not appearing | Stop the app, run `mvn clean` and `mvn spring-boot:run`, then refresh the browser. |
| Git shows you are on `main` | Run `git switch Revision-1` before committing or pushing anything. |

## Limitations and Security

- SMS and email delivery require external service providers.
- Online payments require a payment gateway.
- Official identity verification and legally valid digital signatures require authorized services and procedures.
- Do not expose the demo server to the public internet.
- Do not use real, sensitive resident records in an unsecured demo.

## Team Members and Contributions

| Member | Role | Contribution |
|---|---|---|
| Abao, Queency S. | Flowchart Designer | Designed the flowchart showing how the system's processes work. |
| Aquino, Emmanuel I. | UI/UX Designer | Designed the screen layouts and user experience. |
| Bacani, Victoria Querubin C. | UI/UX Designer, Documentation Specialist & Task Distributor | Helped design the interface, prepared the project documents, and distributed tasks among members. |
| Evasco, Jhazmine J. | Presenter | Presents the project and explains the system. |
| Gurion, Suzanne Antonette F. | Main Programmer & Database Administrator | Developed the system and manages its database. |
| Lopez, Aliyah Mae E. | Documentation Specialist | Proposed the project topic and organized the project documentation. |
| Mascariñas, Kristel B. | Flowchart Designer | Designed the flowchart showing how the system's processes work. |
