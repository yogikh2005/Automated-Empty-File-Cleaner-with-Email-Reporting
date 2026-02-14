# 🧹 Automated Empty File Cleaner with Email Reporting

## 📌 Project Overview

This project is a Python-based automation tool that periodically scans a target directory, identifies empty files, removes them automatically, generates a detailed execution report, and sends the report via email.

The application is useful for maintaining clean directories, freeing unnecessary disk space, and automating file maintenance tasks.

---

## 🚀 Features

### ✅ Automatic Empty File Detection

* Scans all files recursively inside the target directory.
* Identifies files having size `0 Bytes`.

### ✅ Empty File Removal

* Automatically deletes detected empty files.
* Helps keep directories clean and organized.

### ✅ Periodic Scheduling

* Uses the `schedule` library.
* Executes automatically at user-defined time intervals.

### ✅ Log Generation

* Creates timestamp-based log files.
* Stores execution details for auditing and tracking.

### ✅ Email Reporting

* Sends generated log reports as email attachments.
* Uses Gmail SMTP server with App Password authentication.

### ✅ Disk Cleanup Automation

* Reduces unnecessary clutter.
* Useful for automated maintenance tasks.

---

## 🛠 Technologies Used

| Technology   | Purpose                     |
| ------------ | --------------------------- |
| Python       | Core Programming Language   |
| os Module    | File & Directory Operations |
| schedule     | Task Scheduling             |
| smtplib      | Email Sending               |
| EmailMessage | Email Attachment Handling   |
| sys          | Command Line Arguments      |
| time         | Timestamp Generation        |

---

## 📂 Project Structure

```text
Project/
│
├── EmptyFileCleaner.py
├── LogFiles/
│   ├── YK_Mon_Jun_15_12_30_00_2026.txt
│   └── ...
│
└── README.md
```

---

## ⚙️ How It Works

### Step 1

The scheduler starts and waits for the configured interval.

### Step 2

The target directory is scanned recursively.

### Step 3

All empty files are identified.

### Step 4

Detected empty files are deleted.

### Step 5

A detailed report is generated.

### Step 6

The report is emailed automatically to the specified recipient.

---

## 📋 Log File Information

The generated report contains:

* Total files scanned
* Total empty files removed
* Execution timestamp
* Automation status

Example:

```text
--------------------------------------------------
This is log file created by Yogi Automation
This is Directory Cleaner Script
--------------------------------------------------
Total files scanned : 150
Total Empty files found : 12
This log file is created at : Mon Jun 15 12:30:00 2026
--------------------------------------------------
Thank You Using Automation Empty File Remover
--------------------------------------------------
```

---

## 📧 Gmail Configuration

Before running the project:

1. Enable 2-Step Verification on your Gmail account.
2. Generate an App Password.
3. Update the following variables:

```python
sender_email = "your_email@gmail.com"
app_password = "your_app_password"
```

---

## ▶️ Usage

### Help

```bash
python EmptyFileCleaner.py --h
```

### Usage Information

```bash
python EmptyFileCleaner.py --u
```

### Execute Automation

```bash
python EmptyFileCleaner.py 5 Demo LogFiles receiver@gmail.com
```

### Parameters

| Parameter                                       | Description               |
| ----------------------------------------------- | ------------------------- |
| 5                                               | Time interval in minutes  |
| Demo                                            | Target directory          |
| LogFiles                                        | Directory for log storage |
| [receiver@gmail.com](mailto:receiver@gmail.com) | Email recipient           |

---

## 💻 Example Execution

```bash
python EmptyFileCleaner.py 10 C:\Projects Logs admin@gmail.com
```

This command will:

* Scan `C:\Projects`
* Run every 10 minutes
* Store logs in `Logs`
* Send report to `admin@gmail.com`

---

## 🎯 Real-World Applications

### System Administration

Automatically clean temporary folders.

### Server Maintenance

Remove unused empty files from application directories.

### Storage Optimization

Reduce unnecessary clutter in large file systems.

### Automated Monitoring

Generate scheduled reports for maintenance teams.

---

## 🔮 Future Enhancements

* GUI Dashboard using Tkinter
* PDF Report Generation
* Multiple Email Recipients
* File Cleanup Statistics Dashboard
* Cloud Storage Backup
* Windows Service Deployment
* Automatic Compression of Reports

---

## 👨‍💻 Author

**Yogiraj Khaladkar**

Python Automation Project

Automated Empty File Cleaner & Email Reporting System

---

## 📜 License

This project is open-source and available for educational and learning purposes.
