# Group-4

# Community Help Desk System

A web-based system for managing community concerns and reports. Residents can submit complaints, incident reports, infrastructure concerns and service requests online. Barangay personnel can manage resident records, process requests, review reports and monitor transactions in one place.

This is a classroom and demonstration project.

> **Team members: work only on `Revision-1`. Never merge it into `main` or push to `main`.**

**Built with:** Java 17, Spring Boot 3.4.2, Thymeleaf, HTML, CSS, Microsoft Access (UCanAccess 5.0.1), Maven

## Setup

Install these on Windows 10 or 11 (internet connection and 2 GB free storage needed):

- [JDK 17 or newer](https://adoptium.net/temurin/releases/) (add to PATH and set `JAVA_HOME`)
- [Maven 3.9 or newer](https://maven.apache.org/download.cgi) (set `MAVEN_HOME` and add `%MAVEN_HOME%\bin` to `Path`)
- [Git](https://git-scm.com/downloads)
- [VS Code](https://code.visualstudio.com/) with **Extension Pack for Java** and **Maven for Java** (recommended)

Microsoft Access is not required.

## Run the System

```
git clone --branch Revision-1 --single-branch REPOSITORY-URL
cd CommunityHelpDesk_Java_System
mvn clean
mvn spring-boot:run
```

Replace `REPOSITORY-URL` with the HTTPS URL from GitHub's **Code** button. After `Started CommunityHelpDeskApplication` appears, open <http://localhost:8080>. Press `Ctrl + C` to stop.

## Demo Accounts

| Role | Username | Password |
|---|---|---|
| Administrator | `admin` | `admin123` |
| Staff | `staff` | `staff123` |
| Official | `official` | `official123` |
| Resident | `resident` | `resident123` |

These are the initial logins, for demonstration only. Change them before any real deployment.

## Database

The database is `data/community_helpdesk.accdb`. Each computer has its own copy.

- Back it up regularly and before making changes.
- Do not delete, rename or replace it to fix startup problems.
- Do not edit it while the system is running.

## Connect a Phone

1. Connect the host computer and phone to the same trusted private Wi-Fi.
2. In `src/main/resources/application.properties`, check for `server.port=8080` and `server.address=0.0.0.0`. Restart the system if you change them.
3. Run `ipconfig` on the computer and find the Wi-Fi **IPv4 Address**.
4. On the phone, open `http://COMPUTER-IP:8080`, using that address.

If blocked, add a Windows Firewall inbound rule allowing TCP port `8080` on **Private** networks only. Keep the computer awake and the system running.

## Team Workflow

```
git branch --show-current     # must show Revision-1
git pull origin Revision-1    # get updates
git status                    # review your changes
git add .
git commit -m "Describe your changes"
git push origin Revision-1
```

- Check `git status` before `git add .` so you don't upload database changes by accident.
- Coordinate before editing the same files.
- Never run `git pull origin main`, `git merge main` or `git merge origin/main`.
- Never create or approve a pull request from `Revision-1` to `main`.
- On the wrong branch? Run `git switch Revision-1`.

## Troubleshooting

| Problem | Fix |
|---|---|
| `java` or `mvn` not recognized | Check the installation and `Path`, then reopen PowerShell. |
| Port 8080 in use | Run `netstat -ano \| findstr :8080`. If it is an old Help Desk process, run `taskkill /PID YOUR_PID /F`. |
| Phone can't connect | Check the Wi-Fi, IP address, firewall and settings above. Guest Wi-Fi may block devices. |
| Database not found | Run from the folder with `pom.xml` and check the `data` folder. |
| Changes not showing | Restart with `mvn clean`, then `mvn spring-boot:run`, and refresh. |

## Limitations

- SMS, email and online payments need external providers.
- Official identity verification and digital signatures need authorized services.
- Do not expose the demo to the public internet or use real sensitive resident data.

## Team

| Member | Role | Contribution |
|---|---|---|
| Abao, Queency S. | Flowchart Designer | Designed the system process flowchart. |
| Aquino, Emmanuel I. | UI/UX Designer | Designed screen layouts and user experience. |
| Bacani, Victoria Querubin C. | UI/UX Designer, Documentation Specialist, Task Distributor | Helped design the interface, prepared documents and distributed tasks. |
| Evasco, Jhazmine J. | Presenter | Presents and explains the system. |
| Gurion, Suzanne Antonette F. | Main Programmer, Database Administrator | Developed the system and manages its database. |
| Lopez, Aliyah Mae E. | Documentation Specialist | Proposed the topic and organized documentation. |
| Mascariñas, Kristel B. | Flowchart Designer | Designed the system process flowchart. |
