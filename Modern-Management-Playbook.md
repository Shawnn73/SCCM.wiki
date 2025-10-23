## Hey! Welcome to My Modern Management Playbook

This is my personal brain dump for all things related to Microsoft's modern endpoint management world.

If it involves **Intune**, **Autopilot**, **Defender (MDE)**, or the **PowerShell** to wrangle it all, it'll eventually end up here. I'm building this out to save my solutions, document my processes, and hopefully save my future self a *ton* of time.

### How I'm Organizing This Wiki

I'm trying to group things logically, based on how I actually *do* the job. Here's the plan:

* #### 1. The Foundations (SOPs)
    This is the "rules of the road" section. Getting this right makes life *so* much easier later. This is where I'll keep all my standardized processes.
    * **Naming Conventions:** My standardized names for devices, groups, configuration profiles, apps, and everything else.
    * **Grouping & Targeting:** My philosophy on AAD dynamic vs. assigned groups and how I structure them for targeting.
    * **Deployment Rings:** How I've set up my "Pilot," "Broad," etc., rings for rolling out policies, apps, and updates safely.
    * **RBAC (Roles):** Notes on custom Intune roles I've created.

* #### 2. Device Lifecycle
    This is all about the "birth-to-death" journey of a device.
    * **Windows Autopilot:** My end-to-end setup guides, troubleshooting tips, and notes on the Enrollment Status Page (ESP).
    * **Configuration Profiles:** The "bread and butter." This is where I'll dump my go-to policies from the Settings Catalog, Wi-Fi profiles, BitLocker, etc.
    * **Compliance Policies:** How I define a "healthy" device and what I do with non-compliant ones (e.g., Conditional Access).
    * **Device Retire/Wipe:** The "offboarding" process.

* #### 3. App Deployment
    All the fun and pain of getting software onto machines.
    * **Win32 Apps:** My process for packaging (or "wrapping") apps, detection rules, and dependencies.
    * **Microsoft 365 Apps:** My standard M365 Apps deployment policy.
    * **Store & LOB Apps:** Notes on deploying from the new Microsoft Store or handling those tricky Line-of-Business apps.

* #### 4. Endpoint Security
    The "protect and defend" category.
    * **Microsoft Defender for Endpoint (MDE):** How I onboard devices, configure policies, and my favorite Attack Surface Reduction (ASR) rules.
    * **Security Baselines:** My notes on implementing and customizing the Microsoft security baselines.
    * **KQL Queries:** A collection of my most-used KQL queries for hunting in MDE.

* #### 5. Automation & Scripts
    The "work smarter, not harder" department.
    * **PowerShell Gallery:** My personal library of useful PowerShell scripts for Intune.
    * **Microsoft Graph API:** A cheatsheet of Graph API calls, snippets, and scripts for when the Intune portal just isn't enough.

* #### 6. Troubleshooting & Fixes
    A random collection of "this broke, and here's how I fixed it."
    * **Common Error Codes:** What they mean and how to solve them.
    * **Log File Locations:** Quick reminders on where to find diagnostic logs.
    * **"Gotchas":** Weird bugs or behaviors I've run into.