# **Microsoft Intune Naming Convention: Configuration Policies**

## **1\. Document Control**

### **Version Control**

| Role | Name | Date |
| :---- | :---- | :---- |
| **Drafted By** | \[Name\] | \[YYYY-MM-DD\] |
| **Reviewed By** | \[Name\] | \[YYYY-MM-DD\] |
| **Approved By** | \[Name\] | \[YYYY-MM-DD\] |

### **Change History**

| Version | Date | Author | Summary of Changes |
| :---- | :---- | :---- | :---- |
| 1.0 | \[YYYY-MM-DD\] | \[Author Name\] | Initial draft of the naming convention. |
|  |  |  |  |

## **2\. Admin Management Requirements**

All Intune administrators are required to follow these procedures when creating, modifying, or deleting configuration policies to ensure stability, prevent conflicts, and maintain a clean environment.

* **Prevent Duplication:** Before creating any new policy, thoroughly search Intune to ensure a similar policy does not already exist.  
* **Test Before Production:** All new policies **must** be created with the Test prefix (e.g., Test.GC.Win...) and assigned to a test group. Never create a policy directly in the production scope.  
* **Peer Review:** Policies must be peer-reviewed for technical accuracy and adherence to this naming standard before being moved from Test to Pilot or Prod.  
* **Clear Documentation:** The "Description" field in Intune **must** be filled out for every policy. It should include:  
  * A brief summary of the policy's purpose.  
  * The change request or ticket number (e.g., REQ12345).  
  * The date of creation and the creator's name.  
* **Lifecycle Management:** Test and Pilot policies should not be left indefinitely. Once testing is complete, the policy should either be promoted to production (by removing the \[Purpose\] prefix and re-assigning) or deleted.  
* **Scope & Assignment:** Policy assignments must be as precise as possible. Avoid assigning broad policies to "All Users" or "All Devices" unless that is the explicit, documented intent.

## **3\. Purpose**

This document defines the standardized naming convention for all Microsoft Intune configuration policies. The goal is to ensure all policies are easily identifiable, sortable, and scalable as our environment grows. A consistent naming scheme is critical for efficient management, troubleshooting, and auditing.

## **4\. Standard Naming Structure**

All configuration policies will follow a dot-delimited structure. The general format is:

\[Purpose\].\[Scope\].\[Platform\].\[Category\].\[Function\].\[SpecificSetting\].\[OptionalDetail\]

*Note: The \[Purpose\] component is **omitted** when its value is Prod (Production). It is required for all other values (e.g., Test, Pilot).*

## **5\. Component Breakdown**

Each component of the name is defined as follows:

### **\[Purpose\]**

* **Purpose:** Identifies the policy's lifecycle stage or intent. This component is **omitted** from the name for production policies to keep them clean and short.  
* **Values:**  
  * Prod: (Default) For all policies enforced in the production environment. This prefix is **omitted** from the final policy name.  
  * Test: (Required) For policies in active testing before production rollout.  
  * Pilot: (Required) For policies rolled out to a specific pilot user group.  
  * Demo: (Required) For demonstration or training purposes.

### **\[Scope\]**

* **Purpose:** Identifies the organizational scope, business unit, or project the policy applies to.  
* **Values:**  
  * GC: Greater China  
  * CIO: CIO (Business Unit)  
  * CDL: CDL (Business Unit)  
  * Project: For project-specific or temporary policies that fall outside a standard business unit.

### **\[Platform\]**

* **Purpose:** The target operating system or platform for the policy.  
* **Values:**  
  * Win: Windows  
  * macOS: macOS  
  * iOS: iOS / iPadOS  
  * Android: Android Enterprise  
  * Linux: Linux

### **\[Category\]**

* **Purpose:** A high-level grouping of the policy's intent, often aligning with major OS or Intune concepts.  
* **Suggested Values:**  
  * System: OS-level settings (e.g., Sign-In, Display, Power, OS updates).  
  * Apps: Application lifecycle, settings, or restrictions.  
  * Security: Security-specific baselines and settings (e.g., Defender, BitLocker, Firewall, FileVault).  
  * Network: Connectivity settings (e.g., Wi-Fi, VPN, Proxies).  
  * Restrictions: Device feature restrictions (e.g., blocking camera, USB).  
  * Custom: For custom OMA-URI settings that don't fit other categories.

### **\[Function\]**

* **Purpose:** The specific feature, service, or logical group of settings (like a specific settings panel) being configured.  
* **Examples:**  
  * SignIn (System setting)  
  * WindowsUpdate (System setting)  
  * SoftwareUpdate (macOS/iOS setting)  
  * Display (System setting)  
  * HealthMonitoring (System setting)  
  * DeliveryOptimization (System setting)  
  * BitLocker (Windows Security setting)  
  * FileVault (macOS Security setting)  
  * Firewall (Windows/macOS Security setting)  
  * Defender (Windows Security setting)  
  * Passcode (iOS/macOS Security setting)  
  * Edge (Application setting)  
  * DefaultBrowser (Application setting)  
  * iCloud (iOS/macOS setting)  
  * Siri (iOS/macOS setting)  
  * Kiosk (Windows setting)  
  * WiFi (Network setting)  
  * VPN (Network setting)  
  * Email (Network setting)  
  * Certificates (Security setting)

### **\[SpecificSetting\]**

* **Purpose:** The primary setting, feature, or sub-group being configured by the policy.  
* **Examples:**  
  * PreferredDomain (For SignIn function)  
  * EndpointAnalytics (For HealthMonitoring function)  
  * UpdateRing (For WindowsUpdate function)  
  * ActiveHours (For WindowsUpdate function)  
  * DeferralPeriod (For SoftwareUpdate function)  
  * Resolution (For Display function)  
  * EnableSilently (For BitLocker function)  
  * RecoveryKeyEscrow (For FileVault/BitLocker functions)  
  * MinLength (For Passcode function)  
  * BlockSimple (For Passcode function)  
  * MaxInactivity (For Passcode function)  
  * MCC (For DeliveryOptimization function)  
  * Hardware (For DataCollection function)  
  * Removal (For Entertainment apps)  
  * SetFirefox (For DefaultBrowser function)  
  * BlockBackup (For iCloud function)  
  * BlockWhileLocked (For SSiri function)  
  * CorporateSSID (For WiFi function)  
  * ExchangeProfile (For Email function)  
  * FraudWarnings (For Safari/Edge function)

### **\[OptionalDetail\]**

* **Purpose:** (Optional) Used only when necessary to provide further clarification, such as a specific state, action, or sub-type.  
* **Examples:**  
  * Enable  
  * Disable  
  * Block  
  * Audit  
  * Enforce  
  * Notify  
  * Inventory  
  * Phase1  
  * UserScope  
  * DeviceScope  
  * Supervised (For iOS policies)  
  * OSDrives (For BitLocker)  
  * FixedDrives (For BitLocker)  
  * AutoInstall (For Updates)  
  * NotifyDownload (For Updates)  
  * Set1080p (For Resolution setting)

## **6\. Analysis of Examples**

To illustrate the full structure, here are several examples, including the original policies and new cross-platform examples for clarity.

### **Example 1: Windows Preferred Domain (Production)**

**Policy Name:** GC.Win.System.SignIn.PreferredDomain

| Component | Value |
| :---- | :---- |
| \[Purpose\] | Prod (Omitted) |
| \[Scope\] | GC |
| \[Platform\] | Win |
| \[Category\] | System |
| \[Function\] | SignIn |
| \[SpecificSetting\] | PreferredDomain |
| \[OptionalDetail\] | (N/A) |

### **Example 2: Windows Endpoint Analytics (Production)**

**Policy Name:** GC.Win.System.HealthMonitoring.EndpointAnalytics

| Component | Value |
| :---- | :---- |
| \[Purpose\] | Prod (Omitted) |
| \[Scope\] | GC |
| \[Platform\] | Win |
| \[Category\] | System |
| \[Function\] | HealthMonitoring |
| \[SpecificSetting\] | EndpointAnalytics |
| \[OptionalDetail\] | (N/A) |

### **Example 3: Windows Delivery Optimization (Production)**

**Policy Name:** GC.Win.System.DeliveryOptimization.MCC.Enable

| Component | Value |
| :---- | :---- |
| \[Purpose\] | Prod (Omitted) |
| \[Scope\] | GC |
| \[Platform\] | Win |
| \[Category\] | System |
| \[Function\] | DeliveryOptimization |
| \[SpecificSetting\] | MCC |
| \[OptionalDetail\] | Enable |

### **Example 4: Windows Data Collection (Production)**

**Policy Name:** GC.Win.System.DataCollection.Hardware.Inventory

| Component | Value |
| :---- | :---- |
| \[Purpose\] | Prod (Omitted) |
| \[Scope\] | GC |
| \[Platform\] | Win |
| \[Category\] | System |
| \[Function\] | DataCollection |
| \[SpecificSetting\] | Hardware |
| \[OptionalDetail\] | Inventory |

### **Example 5: Windows App Removal (Production)**

**Policy Name:** GC.Win.Apps.Entertainment.Removal

| Component | Value |
| :---- | :---- |
| \[Purpose\] | Prod (Omitted) |
| \[Scope\] | GC |
| \[Platform\] | Win |
| \[Category\] | Apps |
| \[Function\] | Entertainment |
| \[SpecificSetting\] | Removal |
| \[OptionalDetail\] | (N/A) |

### **Example 6: macOS Firewall (Test)**

**Policy Name:** Test.CIO.macOS.Security.Firewall.Enable

| Component | Value |
| :---- | :---- |
| \[Purpose\] | Test |
| \[Scope\] | CIO |
| \[Platform\] | macOS |
| \[Category\] | Security |
| \[Function\] | Firewall |
| \[SpecificSetting\] | Enable |
| \[OptionalDetail\] | (N/A) |

### **Example 7: Windows Display Resolution (Production)**

**Policy Name:** CIO.Win.System.Display.Resolution.Set1080p

| Component | Value |
| :---- | :---- |
| \[Purpose\] | Prod (Omitted) |
| \[Scope\] | CIO |
| \[Platform\] | Win |
| \[Category\] | System |
| \[Function\] | Display |
| \[SpecificSetting\] | Resolution |
| \[OptionalDetail\] | Set1080p |

### **Example 8: macOS Default Browser (Production)**

**Policy Name:** GC.macOS.Apps.DefaultBrowser.SetFirefox

| Component | Value |
| :---- | :---- |
| \[Purpose\] | Prod (Omitted) |
| \[Scope\] | GC |
| \[Platform\] | macOS |
| \[Category\] | Apps |
| \[Function\] | DefaultBrowser |
| \[SpecificSetting\] | SetFirefox |
| \[OptionalDetail\] | (N/A) |

### **Example 9: iOS Camera Restriction (Production)**

**Policy Name:** CDL.iOS.Restrictions.Camera.Block

| Component | Value |
| :---- | :---- |
| \[Purpose\] | Prod (Omitted) |
| \[Scope\] | CDL |
| \[Platform\] | iOS |
| \[Category\] | Restrictions |
| \[Function\] | Camera |
| \[SpecificSetting\] | Block |
| \[OptionalDetail\] | (N/A) |

### **Example 10: Android Wi-Fi Profile (Production)**

**Policy Name:** CIO.Android.Network.WiFi.CorporateSSID

| Component | Value |
| :---- | :---- |
| \[Purpose\] | Prod (Omitted) |
| \[Scope\] | CIO |
| \[Platform\] | Android |
| \[Category\] | Network |
| \[Function\] | WiFi |
| \[SpecificSetting\] | CorporateSSID |
| \[OptionalDetail\] | (N/A) |

## **7\. Guidelines for New Policies**

* **PascalCase:** Use PascalCase (e.g., SignIn, HealthMonitoring) for components that are multi-word.  
* **Conciseness:** Be descriptive but as concise as possible.  
* **Avoid Special Characters:** Only use the . as a delimiter. Do not use spaces, underscores, or other special characters.  
* **Consistency:** Always use the same term for the same thing. For example, always use Win for Windows, not Win10 or W11.