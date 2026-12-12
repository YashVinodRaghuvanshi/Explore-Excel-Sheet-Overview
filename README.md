# 📊 ExploreExcelSheet

### Explore Excel workbooks. Search, organize, and explore your data — directly in your browser.

<p align="center">
  <a href="https://exploreexcelsheet.pages.dev/">
    <img src="https://img.shields.io/badge/🚀_Live_Demo-ExploreExcelSheet-16A34A?style=for-the-badge" alt="Live Demo" />
  </a>
  <a href="https://github.com/YashVinodRaghuvanshi/ContentViewer.UI.Core">
    <img src="https://img.shields.io/badge/Source_Code-GitHub-181717?style=for-the-badge&logo=github" alt="Source Code" />
  </a>
</p>

**ExploreExcelSheet** is a browser-based Excel workbook viewer designed to make spreadsheet data easier to explore, navigate, and organize.

Instead of opening a full desktop spreadsheet application just to inspect data, users can load an Excel workbook and interact with its contents through a clean, intuitive web interface.

The application processes workbook data locally in the browser, helping users explore their spreadsheets without sending workbook contents to an application backend.

---
## 👨‍💻 Project Ownership & Source Code

This project was independently designed and developed by me, **Yash Vinod Raghuvanshi**.

The application is publicly deployed so visitors and recruiters can explore and experience its functionality.

**Regarding the source code:**
- The project is an original implementation developed by me.
- The complete source code is maintained in a private GitHub repository.
- The public repository serves as a project showcase and provides access to the live application.
- The source code is kept private to protect the project's implementation and intellectual property.

I'm happy to walk through the architecture, technical decisions, implementation details, and development process during a technical discussion or interview.

## 🎯 The Problem

Excel workbooks are commonly used to store structured information, but exploring them isn't always convenient.

Users may need to:
- Quickly inspect workbook contents without installing desktop software.
- Navigate workbooks containing multiple worksheets.
- Search and filter records.
- Organize columns to focus on relevant information.
- Keep important columns visible while navigating horizontally.
- Inspect individual records without losing the overall table context.

ExploreExcelSheet was built to address these everyday spreadsheet exploration challenges through a lightweight browser-based experience.

## 💡 The Solution

ExploreExcelSheet provides an interactive workspace where users can open Excel workbooks and explore their data using familiar table operations.

The focus is on usability, data navigation, and local-first processing.

**No account required. No workbook upload to an application server. Just open your workbook and explore.**

---

## ✨ Features

### 📂 Excel Workbook Viewer
- Import `.xls` and `.xlsx` workbooks.
- View workbook data in an interactive table.
- Navigate between multiple worksheets.
- Work with spreadsheet data through a structured interface.

### 🔍 Search and Filtering
- Search through spreadsheet records.
- Apply advanced filters to narrow down data.
- Support text, number, and date-based filtering.
- Combine filter conditions using AND / OR logic.

### 📊 Column Management
- Hide columns that aren't currently needed.
- Reorder columns to organize the workspace.
- Sort data for easier exploration.
- Freeze multiple columns to maintain context while scrolling.

### 📄 Data Navigation
- Navigate records using pagination.
- Configure the number of rows displayed per page.
- Select records and preview their information.
- Inspect individual row details in a dedicated view.

### 💾 Persistent Workspace
- Preserve workspace state using browser storage.
- Use IndexedDB for local persistence.
- Restore the workspace after reopening the application.

### 🔐 Privacy-Focused Processing
- Workbook processing happens locally in the browser.
- Workbook contents are not uploaded to an application backend.
- Local browser storage is used for workspace persistence.

---

## 🖥️ Application Preview

<p align="center">
  <img src="public/images/exploreexcel-workspace.PNG" alt="ExploreExcelSheet workspace showing the spreadsheet viewer" width="100%" />
</p>

<p align="center">
  <i>ExploreExcelSheet — Interactive spreadsheet exploration workspace.</i>
</p>

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, JavaScript |
| Build Tool | Vite |
| Styling | Tailwind CSS |
| State Management | Zustand |
| Spreadsheet Processing | SheetJS (xlsx) |
| Browser Storage | IndexedDB |
| Storage Utility | idb-keyval |
| Deployment | Cloudflare Pages |

### Why These Technologies?

- **React:** Builds a component-based, interactive user interface.
- **Vite:** Provides a fast development and build workflow.
- **Tailwind CSS:** Supports consistent and maintainable UI styling.
- **Zustand:** Manages application and workspace state.
- **SheetJS:** Reads and processes Excel workbook data.
- **IndexedDB:** Provides browser-based persistent storage for workspace data.
- **idb-keyval:** Simplifies asynchronous IndexedDB operations.

---

## 🏗️ How It Works

ExploreExcelSheet follows a browser-based processing workflow.

1. **Select a workbook:** The user chooses an Excel file from their device.
2. **Read workbook data:** SheetJS reads the workbook in the browser.
3. **Display worksheets:** Workbook sheets are made available through the application interface.
4. **Explore records:** Users search, filter, sort, and organize the displayed data.
5. **Manage the workspace:** Column visibility, ordering, selection, and other workspace interactions help users focus on relevant information.
6. **Persist local state:** IndexedDB stores supported workspace data so it can be restored later.

The application is designed around local processing rather than sending workbook contents to a remote application server.

---

## 🚀 Getting Started

Want to explore the source code or run the application locally?

### Prerequisites

- Node.js
- npm

### Installation

Clone the repository:

```bash
git clone https://github.com/YashVinodRaghuvanshi/ContentViewer.UI.Core.git
```

Navigate into the project:

```bash
cd ContentViewer.UI.Core
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL provided by Vite in your browser.

### Production Build

```bash
npm run build
```

To preview the production build locally:

```bash
npm run preview
```

---

## 🔒 Privacy and Data Handling

ExploreExcelSheet is designed with a local-first approach.

- Excel workbook processing is performed in the browser.
- Workbook contents are not sent to an application backend.
- Workspace persistence uses browser-based storage.
- Users should understand that clearing browser site data can remove locally persisted workspace information.

This approach helps users explore spreadsheet data without requiring a remote workbook-processing service.

---

## 🎯 Project Goals

The project was developed to explore and solve a practical problem through software engineering.

Key engineering goals include:

- Building a useful, real-world React application.
- Designing an interactive interface for structured spreadsheet data.
- Managing complex frontend state.
- Working with browser file-processing APIs and Excel workbooks.
- Implementing persistent client-side storage.
- Creating reusable and maintainable UI functionality.
- Improving the overall spreadsheet exploration experience.

---

## 👨‍💻 Author

**Yash Vinod Raghuvanshi**

Software Engineer | Full Stack Engineer | Product Builder

- GitHub: [@YashVinodRaghuvanshi](https://github.com/YashVinodRaghuvanshi)
- Instagram: [@thewhiteswancg](https://instagram.com/thewhiteswancg)
- Live Application: [ExploreExcelSheet](https://exploreexcelsheet.pages.dev/)

---

<p align="center">
  <b>Built with ❤️ to make spreadsheet exploration simpler.</b>
</p>
