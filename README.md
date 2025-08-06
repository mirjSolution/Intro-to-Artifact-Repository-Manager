# 🗄️ Intro to Artifact Repository Manager

This is an introduction of what an **artifact repository** is and the role of an **artifact repository manager**, with a focus on **Nexus Repository Manager** as an example.

---

## 📦 What is an Artifact?

An **artifact** is a built application packaged into a single, shareable, and movable file. Artifacts can be in different formats based on the programming language and build tools used:

- `.jar`, `.war` (Java)
- `.zip`, `.tar`
- Docker images
- Python packages, NPM packages, NuGet packages, etc.

---

## 🏢 Artifact Repository

An **artifact repository** is a central place where built artifacts are stored. Different repositories are typically used for different formats:

- Java artifacts in a Maven repository
- JavaScript packages in an NPM repository
- Docker images in a Docker repository

This ensures proper management and retrieval of different types of artifacts.

---

## 🛠️ Artifact Repository Manager

An **artifact repository manager** consolidates multiple repository formats under a single tool. It allows teams to:

- Upload and store artifacts
- Retrieve artifacts for deployment
- Manage permissions and access centrally

Popular artifact repository managers:

- **Nexus Repository Manager** (by Sonatype)
- JFrog Artifactory
- Apache Archiva

---

## 🌐 Private vs Public Repositories

- **Private Repositories**: Managed internally within a company using tools like **Nexus**.
- **Public Repositories**: Open to everyone, e.g., **Maven Central Repository**, **NPM Registry**.

---

## 🔁 Proxy Repositories in Nexus

Nexus can **proxy public repositories** so all artifact access (public or private) goes through Nexus. This centralizes artifact management and simplifies access control.

---

## ⚙️ Key Features of Nexus Repository Manager

- **Supports multiple formats**: Maven, NPM, NuGet, Docker, Python, Helm, and more.
- **LDAP Integration**: Simplified access control for large teams.
- **REST API**: Automate artifact upload/download in CI/CD pipelines (e.g., with Jenkins).
- **Backup & Restore**: Easy storage management and disaster recovery.
- **Version Management**: Manage tags, releases, and development versions.
- **Cleanup Policies**: Automatically delete old artifacts to save space.
- **Search Functionality**: Locate artifacts easily across repositories.
- **User Tokens**: Authentication for automation tools (non-human users).

---

## 🔍 Use Case in CI/CD

1. **Jenkins** builds an application and pushes the artifact to **Nexus**.
2. Deployment tools retrieve the artifact from Nexus to deploy it to servers.
3. All artifact versions and formats are managed centrally in Nexus.

---

## 📖 Summary

An **artifact repository manager** like Nexus simplifies artifact storage, sharing, and retrieval across multiple projects and teams. It plays a critical role in **DevOps** and **CI/CD pipelines** by centralizing and automating artifact management.

---

## 📎 Resources

- [Nexus Repository Manager](https://www.sonatype.com/nexus-repository-oss)
- [Maven Central Repository](https://search.maven.org/)
- [NPM Registry](https://www.npmjs.com/)

---

🧑‍💻 _Created by Rico John Dato-on_
🔗 [LinkedIn](https://www.linkedin.com/in/rico-john-dato-on) • [Portfolio](https://ricodatoon.netlify.app)
