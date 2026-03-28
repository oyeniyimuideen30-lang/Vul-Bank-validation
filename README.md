🧪 QA Testing Report: Multi-Platform Module Validation
This repository contains the comprehensive test execution results and bug documentation for the core banking/logistics modules across Web and Mobile platforms.

📋 Tested Modules
Authentication: Account Creation, Login, and Password Reset.

Core Functionality: Dashboard Verification, Balance Sync, and Money Transfer.

User Management: Profile Picture Upload functionality.

📂 Repository Structure
Mobile Evidence Screenshots/: UI/UX defects and negative test case captures for the mobile application.

Web Evidence Screenshots/: UI/UX defects and negative test case captures for the web interface.

Postman Export/: API collection including request payloads and response headers for both positive and negative validation.

Bug Report/: Detailed Excel log and a link to the live Google Sheet tracking document.

⚠️ Critical Blocker (Current Status)
Issue: Login Service Disruption

Timestamp: ~11:30 AM

Status: BLOCKER (Prevents further end-to-end testing and screenshot capture).

Error Payload:

JSON
{
    "error": "connection pool exhausted",
    "message": "Login failed",
    "status": "error"
}
Note: All defects identified prior to this disruption have been fully documented in the reports above.

🛠 Tools Used
Postman: API Testing & Documentation

Google Sheets/Excel: Bug Tracking & Priority Mapping

ADB/Xcode/Web Inspectors: Evidence Capture
