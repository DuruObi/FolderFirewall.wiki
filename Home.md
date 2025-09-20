# 📘 FolderFirewall Wiki

Welcome to the **FolderFirewall Project Wiki** 🚀  
This wiki documents the design, goals, and progress of FolderFirewall — a security application disguised as a folder, offering a safe sandbox environment and encrypted file manager.

---

## 📂 Sections
- [About](#-about)
- [Architecture](#-architecture)
- [UI Design](#-ui-design)
- [Development Roadmap](#-development-roadmap)
- [Contributing](#-contributing)

---

## 📖 About

**FolderFirewall** is a unique security app that appears as a normal folder but acts as a powerful protection tool when opened.

### Goals
- Provide **sandboxed environments** for safe file operations.  
- Allow **encrypted file management**.  
- Appear as a **simple folder** to avoid suspicion.  

### Why This Matters
Cybersecurity is critical. FolderFirewall helps organizations and individuals safely handle files without exposing their system to attacks.

---

## 🏗 Architecture

FolderFirewall consists of:

1. **UI Layer** – Folder-style interface, access prompt, and simulated environments.  
2. **Core Engine** – Manages sandboxing, cloning system states, and file encryption.  
3. **Backend Services** – File handling, isolation logic, and security protocols.  
4. **Docs & Tests** – Documentation and unit/integration testing.  

📄 For detailed UI mockups → see [`docs/design/architecture.md`](../blob/main/docs/design/architecture.md).

---

## 🎨 UI Design

### Fake Folder Icon
- Appears identical to a system folder.  
- Clicking opens the **Access Prompt**.  

### Access Prompt
- Options: `Start Secure Clone` | `Manage Files`.  
- Clean modern design with dark background.  

### Secure Clone
- Sandbox environment with isolated fake desktop.  

### Manage Files
- Table-based explorer with file metadata.  

➡️ Prototype built in **Figma**.

---

## 🛣 Development Roadmap

### Phase 1 – Setup (✅ in progress)
- [x] Repo created on GitHub  
- [x] Folder structure added  
- [x] Architecture docs drafted  
- [ ] Wiki initialized  

### Phase 2 – Prototype
- [ ] Create simple `app.py` with folder-like UI  
- [ ] Implement fake file manager  

### Phase 3 – Core Features
- [ ] Add sandboxed clone environment  
- [ ] Add encryption to managed files  
- [ ] User authentication (optional)  

### Phase 4 – Testing & Release
- [ ] Unit tests  
- [ ] Beta release  

---

## 🤝 Contributing

We welcome contributors to the **FolderFirewall Project**!  

### Steps to Contribute
1. Fork the repo  
2. Clone your fork locally  
3. Create a feature branch  
4. Commit and push changes  
5. Open a Pull Request (PR)  

### Code of Conduct
- Be respectful  
- Document your code  
- Write tests where possible  

