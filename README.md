# 🚀 n8n Workflow Backup to Google Drive

A simple yet powerful **n8n automation** that exports **all workflows from your n8n instance** and securely backs them up to **Google Drive** as JSON files.

Each execution automatically creates a **timestamped backup folder**, ensuring your workflows are **versioned, organized, and easy to restore**.

Perfect for:

- 🔐 Disaster recovery  
- 🔄 Workflow migration  
- 🧾 Version history tracking  
- ☁️ Cloud-based backups  

---

# ✨ Features

- ✅ Automatically exports **all workflows** from your n8n instance  
- 📁 Creates a **timestamped backup directory** in Google Drive  
- 📄 Saves each workflow as a **clean JSON file**  
- 🔁 Iterates through workflows efficiently using batch processing  
- ☁️ Stores backups safely in **Google Drive**

---

# 🧠 How It Works

The workflow performs the following sequence:

1️⃣ Trigger the workflow manually  
2️⃣ Create a **timestamped backup folder** in Google Drive  
3️⃣ Retrieve **all workflows** from the n8n API  
4️⃣ Loop through each workflow  
5️⃣ Convert workflow data into a **JSON file**  
6️⃣ Upload the file to the newly created backup folder  

---

# 🏗 Workflow Architecture

```
Manual Trigger
      │
      ▼
Create Backup Folder (Google Drive)
      │
      ▼
Fetch All Workflows (n8n API)
      │
      ▼
Loop Through Workflows
      │
      ▼
Convert Workflow → JSON File
      │
      ▼
Upload JSON to Google Drive
      │
      └── Repeat for every workflow
```

---

# 📂 Google Drive Backup Structure

Each execution creates a folder similar to:

```
n8n_workflow/
   └── 20260306142530/
         ├── Workflow A.json
         ├── Workflow B.json
         ├── Workflow C.json
```

Folder naming format:

```
yyyyMMddhhmmss
```

Example:

```
20260306143025
```

---

# 🔧 Workflow Nodes Explained

## 🟢 Manual Trigger

Starts the workflow manually from the **n8n editor**.

---

## 📁 Create Folder (Google Drive)

Creates a new **timestamped folder** in Google Drive.

Folder name is dynamically generated:

```
{{$now.format('yyyyMMddhhmmss')}}
```

---

## 🔎 Get Many Workflows

Uses the **n8n API node** to retrieve all workflows from the current instance.

---

## 🔁 Loop Over Items

Processes workflows one by one using **Split In Batches**.

---

## 📄 Convert to File

Converts the workflow JSON into a downloadable file.

Filename:

```
{{$json.name}}.json
```

---

## ☁️ Upload File (Google Drive)

Uploads the generated JSON file into the newly created folder.

Folder reference:

```
$('Create folder').item.json.id
```

---

# 🔑 Requirements

Before running the workflow, configure the following credentials in **n8n**.

## 1️⃣ n8n API Credential

Used by:

- `Get Many Workflows`

Required permission:

```
Read Workflows
```

---

## 2️⃣ Google Drive OAuth2 Credential

Used by:

- Create Folder
- Upload File

Required scopes:

```
drive
drive.file
```

---

# ⚙️ Setup Guide

## 1️⃣ Import Workflow

Import the workflow JSON into your **n8n instance**.

---

## 2️⃣ Configure Google Drive

Open the **Create Folder** node and choose your parent folder.

Example:

```
n8n_workflow
```

---

## 3️⃣ Configure Credentials

Add credentials for:

- n8n API  
- Google Drive OAuth2  

---

## 4️⃣ Execute Workflow

Click:

```
Execute Workflow
```

The workflow will:

1. Create a backup folder  
2. Export all workflows  
3. Upload them to Google Drive  

---
