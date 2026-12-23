# Logout Management

[All manuals](../README.md) · [Open PDF](PDF/Broken-Authentication-Logout-Management.pdf) · [Weak Passwords](../Weak-Passwords/README.md)

**Broken Authentication** · bWAPP · Tharun Kumar S · IIITDM Kancheepuram · December 2026

[Introduction](#section-1) · [Overview](#section-2) · [Scope](#section-3) · [Setup](#section-4) · [Walkthrough](#section-5) · [Results](#section-6) · [Reference](#section-7) · [Mitigation](#section-8) · [Conclusion](#section-9)

<a name="section-1"></a>

## 1. Introduction

Authentication sessions allow users to remain signed in while accessing protected pages. A secure logout process must invalidate the authenticated session so that previously issued session identifiers cannot be reused to access restricted resources.

This manual examines **Broken Authentication - Logout Management** in the deliberately vulnerable bWAPP (Buggy Web Application) environment. The assessment uses **Kali Linux** and **Bee-Box** in Oracle VirtualBox, with **Burp Suite** to capture authenticated HTTP requests and inspect server responses after logout.

The experiment evaluates logout behavior at three security settings:

- Low Security Level

<!-- -->

- Medium Security Level

<!-- -->

- High Security Level

The objective is to determine whether saved authenticated requests remain valid after logout, compare the observed server responses, and identify appropriate session-management protections. Testing is limited to the isolated educational laboratory environment.

<a name="section-2"></a>

## 2. Vulnerability Overview

## 2.1 What is Broken Authentication?

Broken Authentication refers to weaknesses in login or session-management processes that can allow unauthorized access to protected application resources.

A secure application must establish authenticated sessions correctly and invalidate them when the user logs out.

## 2.2 What is Insecure Logout Management?

Insecure Logout Management occurs when an application does not properly terminate an authenticated session after logout.

If the old session identifier remains valid, a previously captured authenticated request may still access protected pages without requiring the user to log in again.

## 2.3 Why Does This Vulnerability Occur?

Logout-management weaknesses are generally caused by incomplete session invalidation or insufficient authentication checks.

Common causes include:

- **Improper Session Invalidation:** The server continues to recognize the session after the user logs out.

<!-- -->

- **Session Cookie Mismanagement:** Authentication cookies or associated server-side sessions remain usable after logout.

<!-- -->

- **Reusable Session IDs:** Previously issued session identifiers are accepted by protected endpoints.

<!-- -->

- **Incomplete Logout Handling:** The application redirects users to a login page without fully revoking their access.

## 2.4 Potential Impact

Improper logout management may result in:

- **Unauthorized Access:** Protected pages remaining accessible through an old authenticated session.

<!-- -->

- **Session Reuse:** Captured session identifiers being reused after the legitimate user logs out.

<!-- -->

- **Sensitive Data Exposure:** Confidential information being accessible when the session should be terminated.

<!-- -->

- **Account Misuse:** Actions being performed under a session that should no longer be authorized.

The actual impact depends on whether the server accepts the old session after logout and which resources that session can access.

<a name="section-3"></a>

## 3. Objectives and Scope

## 3.1 Objectives

The primary objectives of this security assessment are:

1.  To understand secure logout management and the risks of improper session invalidation.

<!-- -->

2.  To configure the bWAPP testing environment using Kali Linux, Bee-Box, and Oracle VirtualBox.

<!-- -->

3.  To capture an authenticated HTTP request using Burp Suite and examine its session cookie.

<!-- -->

4.  To log out and replay the previously captured request to test whether the old session remains usable.

<!-- -->

5.  To compare the observed server responses at Low, Medium, and High security levels.

## 3.2 Scope of Assessment

This experiment focuses on **Broken Authentication - Logout Management** in the bWAPP application.

The assessment includes:

- Accessing the Logout Management functionality under the three security settings.

<!-- -->

- Capturing an authenticated request using Burp Suite Proxy.

<!-- -->

- Resending the saved request after logout using Burp Suite Repeater.

<!-- -->

- Recording HTTP response status, redirects, and whether authenticated access is still permitted.

## 3.3 Testing Environment and Limitations

The experiment is conducted in an isolated educational environment using Kali Linux and Bee-Box through Oracle VirtualBox.

Testing is limited to the deliberately vulnerable bWAPP application and the recorded logout requests. The observed responses show how the tested sessions behave; they do not establish the security of every session-management function or all application endpoints.

<a name="section-4"></a>

## 4. Lab Setup and Software Installation

## 4.1 Software Requirements

The following software and tools are used to perform the Broken Authentication - Logout Management experiment.

| Software / Tool                        | Purpose                                                  | Download Link                                                              |
|----------------------------------------|----------------------------------------------------------|----------------------------------------------------------------------------|
| Oracle VirtualBox                      | Runs the testing and vulnerable target virtual machines. | [VirtualBox Downloads](https://www.virtualbox.org/wiki/Downloads)          |
| Kali Linux (Prebuilt VirtualBox Image) | Testing machine used to access bWAPP and run Burp Suite. | [Kali Pre-built VMs](https://www.kali.org/get-kali/#kali-virtual-machines) |
| Bee-Box v1.6 (bWAPP)                   | Deliberately vulnerable target machine hosting bWAPP.    | [Bee-Box Download](https://sourceforge.net/projects/bwapp/files/bee-box/)  |

## 4.2 Downloading the Required Software

#### Step 1: Download and Install Oracle VirtualBox

1.  Visit the [official VirtualBox download page](https://www.virtualbox.org/wiki/Downloads).

<!-- -->

2.  Under **VirtualBox Platform Packages**, select **Windows hosts**.

<!-- -->

3.  Download the installer and follow the setup wizard to install VirtualBox.

<!-- -->

4.  Launch Oracle VirtualBox and verify that VirtualBox Manager opens.*Figure 4.1: Downloading and installing Oracle VirtualBox.*

![Logout Management lab screenshot 1](HTML/images/image.png)

![Logout Management lab screenshot 2](HTML/images/image%201.png)

![Logout Management lab screenshot 3](HTML/images/image%202.png)

![Logout Management lab screenshot 4](HTML/images/image%203.png)

![Logout Management lab screenshot 5](HTML/images/image%204.png)

![Logout Management lab screenshot 6](HTML/images/image%205.png)

![Logout Management lab screenshot 7](HTML/images/image%206.png)

#### Step 2: Download the Prebuilt Kali Linux VirtualBox Image

1.  Visit [Kali Linux – Pre-built Virtual Machines](https://www.kali.org/get-kali/#kali-virtual-machines).

<!-- -->

2.  Select the **VirtualBox** option for the **64-bit (AMD64)** architecture.

<!-- -->

3.  Download the compressed virtual machine archive (`.7z`).

<!-- -->

4.  An installer ISO is **not** required because the downloaded image is already configured for VirtualBox.

![Logout Management lab screenshot 8](HTML/images/image%207.png)

*Figure 4.2: Downloading the prebuilt Kali Linux VirtualBox image.*

#### Step 3: Download the Bee-Box Virtual Machine

1.  Visit the [Bee-Box download page](https://sourceforge.net/projects/bwapp/files/bee-box/).

<!-- -->

2.  Download `bee-box_v1.6.7z`, containing the vulnerable bWAPP environment.

<!-- -->

3.  Keep the archive ready for the Bee-Box configuration steps.

![Logout Management lab screenshot 9](HTML/images/image%208.png)

*Figure 4.3: Downloading the Bee-Box virtual machine archive.*

## 4.3 Kali Linux Virtual Machine Setup

#### Step 4: Extract the Kali Virtual Machine Archive

1.  Open the folder containing the downloaded Kali Linux `.7z` archive.

<!-- -->

2.  Right-click the archive and extract it using **7-Zip** or another compatible extractor.

<!-- -->

3.  Open the extracted folder and locate the `.vbox` VirtualBox machine configuration file and its associated virtual disk.

<!-- -->

4.  Keep all extracted machine files together in the same folder.

![Logout Management lab screenshot 10](HTML/images/image%209.png)

![Logout Management lab screenshot 11](HTML/images/image%2010.png)

*Figure 4.4: Extracting the Kali Linux VirtualBox machine files.*

#### Step 5: Add the Existing Kali Machine to VirtualBox

1.  Open **Oracle VirtualBox Manager**.

<!-- -->

2.  Select **Machine → Add** (or use the available Add option).

<!-- -->

3.  Browse to the extracted Kali folder and select the `.vbox` file.

<!-- -->

4.  Confirm that the Kali Linux machine now appears in VirtualBox Manager.

![Logout Management lab screenshot 12](HTML/images/image%2011.png)

![Logout Management lab screenshot 13](HTML/images/image%2012.png)

*Figure 4.5: Registering the existing Kali Linux virtual machine in VirtualBox.*

#### Step 6: Review Kali Virtual Machine Settings

1.  Select the Kali Linux machine in VirtualBox and open **Settings**.

<!-- -->

2.  Under **System**, allocate approximately **4096 MB (4 GB) RAM** and **2 virtual CPUs**, if supported by the host computer.

<!-- -->

3.  Under **Display**, verify the graphics settings and adjust video memory if necessary.

<!-- -->

4.  Do not create a new virtual hard disk or attach an installer ISO; the prebuilt machine already includes its virtual disk.

<!-- -->

5.  Save the configuration.

![Logout Management lab screenshot 14](HTML/images/image%2013.png)

![Logout Management lab screenshot 15](HTML/images/image%2014.png)

![Logout Management lab screenshot 16](HTML/images/image%2015.png)

*Figure 4.6: Reviewing the hardware allocation of the prebuilt Kali machine.*

#### Step 7: Start Kali Linux and Sign In

1.  In VirtualBox Manager, select the registered Kali Linux machine and click **Start**.

<!-- -->

2.  Allow Kali Linux to boot to the login screen.

<!-- -->

3.  Sign in using the default credentials supplied with the official prebuilt image: username `kali` and password `kali`.

<!-- -->

4.  Verify that the Kali Linux desktop loads successfully.

![Logout Management lab screenshot 17](HTML/images/image%2016.png)

*Figure 4.7: Successfully starting the prebuilt Kali Linux virtual machine.*

#### Step 8: Verify Kali Linux Network Interfaces

1.  Open the Kali Linux terminal using `Ctrl + Alt + T`.

<!-- -->

2.  Run `ip a` to view the available network interfaces and assigned IP addresses.

<!-- -->

3.  Record the displayed interface information. Connectivity with Bee-Box will be verified after both virtual machines are configured.

![Logout Management lab screenshot 18](HTML/images/image%2017.png)

*Figure 4.8: Viewing Kali Linux network interfaces and IP addresses.*

## 4.4 Bee-Box Virtual Machine Setup

#### Step 9: Extract the Bee-Box Virtual Machine Files

- Open the **Downloads** folder and locate the downloaded `bee-box_v1.6.7z` archive.

<!-- -->

- Right-click the archive and select **Extract to "bee-box_v1.6"** using WinRAR, 7-Zip, or any compatible extraction software.

<!-- -->

- Wait for the extraction process to complete.

<!-- -->

- Open the extracted folder and locate the `bee-box.vmdk` virtual disk file.

<!-- -->

- Keep all extracted files in the same folder, including the numbered VMDK disk segments.

![Logout Management lab screenshot 19](HTML/images/image%2018.png)

![Logout Management lab screenshot 20](HTML/images/b5fb19e1-69b7-4e73-ba8f-88946d1318b3.png)

*Figure 4.9: Extracting the bee-box archive and locating the virtual hard disk for VirtualBox.*

#### Step 10: Create a New Virtual Machine for Bee-Box

- Open **Oracle VirtualBox** on the Windows laptop.

<!-- -->

- Click the **New** button to create a virtual machine.

<!-- -->

- Enter `bee-box` as the virtual machine name.

<!-- -->

- Select **Linux** as the operating system.

<!-- -->

- Set **OS Distribution** to **Ubuntu** and **OS Version** to **Ubuntu (64-bit)**.

<!-- -->

- Leave the **ISO Image** field empty and click **Next** to continue.

![Logout Management lab screenshot 21](HTML/images/image%2019.png)

*Figure 4.10: Creating a new bee-box virtual machine in Oracle VirtualBox.*

#### Step 11: Configure Bee-Box Virtual Machine Hardware

- In the **Hardware** configuration window, set **Base Memory** to `2048 MB (2 GB)` or higher, depending on the available system RAM.

<!-- -->

- Leave **Enable EFI** unchecked.

<!-- -->

- Click **Next** to proceed to the virtual hard disk configuration.

![Logout Management lab screenshot 22](HTML/images/image%2020.png)

*Figure 4.11: Allocating RAM and CPU resources for the bee-box virtual machine.*

#### Step 12: Attach the Existing Bee-Box Virtual Hard Disk

- Select the **bee-box** virtual machine and click **Settings → Storage**.

<!-- -->

- Under **Controller: SATA**, click the **Add Hard Disk (+)** icon and select **Choose a Disk File**.

<!-- -->

- Browse to the extracted bee-box folder and select the main `bee-box.vmdk` file (approximately 1 KB).

<!-- -->

- Click **Open → Choose → OK** to attach the disk.

![Logout Management lab screenshot 23](HTML/images/image%2021.png)

![Logout Management lab screenshot 24](HTML/images/5310073a-ccde-4118-981a-f155deebbc35.png)

![Logout Management lab screenshot 25](HTML/images/image%2022.png)

*Figure 4.12: Attaching the existing bee-box virtual hard disk through VirtualBox Storage settings.*

#### Step 13: Start the Bee-Box Virtual Machine

- In **Oracle VirtualBox Manager**, select the **bee-box** virtual machine.

<!-- -->

- Verify that `bee-box.vmdk` is attached under **Storage → SATA Port 0**.

<!-- -->

- Click the green **Start** button to boot bee-box.

<!-- -->

- Wait for the Ubuntu desktop or login screen to appear.

![Logout Management lab screenshot 26](HTML/images/image%2023.png)

*Figure 4.13: Starting the bee-box virtual machine and accessing its Ubuntu desktop.*

## 4.5 Network Configuration and Connectivity

#### Step 14: Configure Network Adapters for Kali Linux and Bee-Box

- Shut down both **Kali Linux** and **bee-box** virtual machines.

<!-- -->

- In VirtualBox Manager, select **Kali_linux** and click **Settings → Network → Adapter 1**.

<!-- -->

- Change **Attached to** from `NAT` to **Bridged Adapter**

<!-- -->

- Click **OK** to save the configuration.

<!-- -->

- Repeat the same steps for **bee-box**, selecting the **same physical network interface**.

![Logout Management lab screenshot 27](HTML/images/image%2024.png)

*Figure 4.14: Configuring Kali Linux and bee-box to communicate through the same network.*

#### Step 15: Verify IP Addresses and Network Connectivity

- Start both **Kali Linux** and **bee-box** virtual machines.

<!-- -->

- Open the terminal in Kali Linux and run `ip a` to check its IP address.

<!-- -->

- Open the terminal in bee-box and run `ifconfig` to check its IP address.

<!-- -->

- Ensure both machines are connected to the same network, with IP addresses in the same subnet (e.g., Kali: `192.168.56.101`, bee-box: `192.168.56.102`). The IP addresses may vary depending on the network configuration.

![Logout Management lab screenshot 28](HTML/images/image%2025.png)

![Logout Management lab screenshot 29](HTML/images/image%2026.png)

*Figure 4.15: Verifying network connectivity between Kali Linux and bee-box using their assigned IP addresses.*

<a name="section-5"></a>

## 5. Attack Walkthrough: Broken Authentication - Logout Management

## 5.1 Initial Access and Low Security Test

#### Step 1: Access the bWAPP Application

- Start both **Kali Linux** and **bee-box** virtual machines in Oracle VirtualBox.

<!-- -->

- Open **Firefox** inside Kali Linux.

<!-- -->

- Enter `http://<bee-box-IP>/` in the address bar, replacing `<bee-box-IP>` with the actual IP address of bee-box.

<!-- -->

- Press **Enter** to access the bWAPP homepage.

![Logout Management lab screenshot 30](HTML/images/image%2027.png)

*Figure 5.1: Accessing the bWAPP application through Firefox in Kali Linux.*

#### Step 2: Log In to the bWAPP Application

- On the bWAPP homepage, locate the **Login** section.

<!-- -->

- Enter `bee` in the **Username** field.

<!-- -->

- Enter `bug` in the **Password** field.

<!-- -->

- Click the **Login** button to access the bWAPP portal.

![Logout Management lab screenshot 31](HTML/images/image%2028.png)

*Figure 5.2: Logging into the bWAPP application using the default credentials.*

#### Step 3: Select the Logout Management Vulnerability

- After logging in, locate the **Bugs** dropdown menu on the bWAPP portal.

<!-- -->

- Select **A2 - Broken Auth. & Session Mgmt. → Broken Authentication - Logout Management**.

<!-- -->

- Set the **Security Level** to **Low** and click **Set** to apply it.

<!-- -->

- Click the **Hack** button to open the vulnerable page containing the **Logout** link.

![Logout Management lab screenshot 32](HTML/images/image%2029.png)

*Figure 5.3: Selecting the Broken Authentication - Logout Management vulnerability at Low security level.*

#### Step 4: Open the Logout Management Page

- After clicking **Hack**, the **Broken Authentication - Logout Management** page will appear.

<!-- -->

- Locate the **Logout** link displayed on the page.

<!-- -->

- Copy the current page URL from the browser's address bar to use later when testing session access after logout.

<!-- -->

- Do not click **Logout** yet.

![Logout Management lab screenshot 33](HTML/images/image%2030.png)

*Figure 5.4: Identifying the Logout link and recording the protected page URL before testing session invalidation.*

#### Step 5: Launch Burp Suite in Kali Linux

- Open the **Applications Menu** in Kali Linux and search for **Burp Suite**.

<!-- -->

- Click **Burp Suite** to launch the application.

<!-- -->

- Select **Temporary project** and click **Next**.

<!-- -->

- Choose **Use Burp defaults** and click **Start Burp**.

<!-- -->

- Wait for the Burp Suite dashboard to appear.

![Logout Management lab screenshot 34](HTML/images/image%2031.png)

![Logout Management lab screenshot 35](HTML/images/image%2032.png)

*Figure 5.5: Launching Burp Suite and configuring a temporary project for HTTP request analysis.*

#### Step 6: Open Burp Suite's Built-in Browser

- In Burp Suite, navigate to **Proxy → Intercept**.

<!-- -->

- Click **Open browser** to launch Burp Suite's built-in browser.

<!-- -->

- Enter `http://<bee-box-IP>/` in the address bar.

<!-- -->

- Log in using `bee` / `bug` and open **Broken Authentication - Logout Management** at **Low** security level.

![Logout Management lab screenshot 36](HTML/images/image%2033.png)

![Logout Management lab screenshot 37](HTML/images/image%2034.png)

*Figure 5.6: Opening Burp Suite's browser to access the Logout Management vulnerability.*

#### Step 7: Capture the Authenticated Request

- In **Burp Suite → Proxy → Intercept**, ensure **Intercept is off**.

<!-- -->

- Open **Proxy → HTTP history**, refresh the Logout Management page in Burp's browser, and locate the latest `GET /bWAPP/ba_logout.php` request.

![Logout Management lab screenshot 38](HTML/images/image%2035.png)

*Figure 5.7: Capturing the authenticated Logout Management request before logout.*

#### Step 8: Send the Authenticated Request to Burp Repeater

- In **Burp Suite → Proxy → HTTP history**, right-click the latest `GET /bWAPP/ba_logout.php` request and select **Send to Repeater**.

<!-- -->

- Open the **Repeater** tab and click **Send** while still logged in. Verify that the response shows `HTTP/1.1 200 OK` and contains the **Logout Management** page.

![Logout Management lab screenshot 39](HTML/images/image%2036.png)

![Logout Management lab screenshot 40](HTML/images/image%2037.png)

*Figure 5.8: Verifying that the authenticated session is valid before clicking Logout.*

#### Step 9: Log Out of the bWAPP Application

- Return to **Burp Suite's browser** and click the **Logout** link on the Logout Management page.

<!-- -->

- Confirm the logout if prompted, and observe the page displayed afterward.

![Logout Management lab screenshot 41](HTML/images/image%2038.png)

*Figure 5.9: Logging out of the bWAPP application at Low security level.*

#### Step 10: Replay the Authenticated Request After Logout

- Return to **Burp Suite → Repeater** and select the previously saved `GET /bWAPP/ba_logout.php` request.

<!-- -->

- Click **Send** again using the original `PHPSESSID` and examine the server's response.

![Logout Management lab screenshot 42](HTML/images/image%2039.png)

*Figure 5.10: Replaying the original authenticated request to check whether the session remains valid after logout.*

#### Step 11: Verify Session Access After Logout at Low Security

- In **Burp Suite → Repeater**, examine the response to the saved `GET /bWAPP/ba_logout.php` request after logout.

<!-- -->

- Observe that the server returns `HTTP/1.1 200 OK` instead of redirecting to the login page.

<!-- -->

- Compare the response with the authenticated page captured before logout. The repeated `200 OK` response suggests that the old session request is still accepted at Low security.

![Logout Management lab screenshot 43](HTML/images/image%2040.png)

*Figure 5.11: Verifying whether the previous session remains accessible after logout at Low security level.*

## 5.2 Medium Security Test

#### Step 12: Change the Security Level to Medium

- Return to **Burp Suite's browser**, log in to bWAPP again using `bee` / `bug`, and set the **Security Level** to **Medium**.

<!-- -->

- Click **Set** to apply the security level, then select **Broken Authentication - Logout Management** and click **Hack**.

![Logout Management lab screenshot 44](HTML/images/image%2041.png)

*Figure 5.12: Configuring bWAPP to test Logout Management at Medium security level.*

#### Step 13: Capture and Verify the Authenticated Request at Medium Security

- In **Burp Suite → Proxy → HTTP history**, refresh the Logout Management page and locate the latest `GET /bWAPP/ba_logout.php` request.

<!-- -->

- Right-click and select **Send to Repeater**, then click **Send**. Verify that `security_level=1` appears in the Cookie header and the response contains the Logout Management page.

![Logout Management lab screenshot 45](HTML/images/image%2042.png)

![Logout Management lab screenshot 46](HTML/images/image%2043.png)

*Figure 5.13: Verifying the authenticated session at Medium security before logout.*

#### Step 14: Log Out and Replay the Request at Medium Security

- Return to **Burp Suite's browser** and click the **Logout** link on the Logout Management page.

<!-- -->

- Go back to **Burp Suite → Repeater** and click **Send** again to replay the saved request using the original `PHPSESSID`.

![Logout Management lab screenshot 47](HTML/images/image%2044.png)

![Logout Management lab screenshot 48](HTML/images/image%2045.png)

*Figure 5.14: Testing whether the previous session remains valid after logout at Medium security level.*

#### Step 15: Verify Session Access After Logout at Medium Security

- In **Burp Suite → Repeater**, examine the response and verify that it shows `HTTP/1.1 302 Found`.

<!-- -->

- Check the **Location** header for `login.php`, confirming that the old session is redirected to the login page.

![Logout Management lab screenshot 49](HTML/images/image%2046.png)

*Figure 5.15: Confirming that the previous session is no longer accepted after logout at Medium security level.*

## 5.3 High Security Test

#### Step 16: Change the Security Level to High

- Return to **Burp Suite's browser**, log in to bWAPP using `bee` / `bug`, and change the **Security Level** to **High**.

<!-- -->

- Click **Set** to apply the security level, then select **Broken Authentication - Logout Management** and click **Hack**.

![Logout Management lab screenshot 50](HTML/images/image%2047.png)

*Figure 5.16: Configuring bWAPP to test Logout Management at High security level.*

#### Step 17: Capture and Verify the Authenticated Request at High Security

- In **Burp Suite → Proxy → HTTP history**, refresh the Logout Management page and locate the latest `GET /bWAPP/ba_logout.php` request.

<!-- -->

- Right-click the request and select **Send to Repeater**.

![Logout Management lab screenshot 51](HTML/images/image%2048.png)

![Logout Management lab screenshot 52](HTML/images/image%2049.png)

*Figure 5.17: Capturing and sending the authenticated Logout Management request to Burp Repeater at High security.*

#### Step 18: Verify the Authenticated Request at High Security

- Open **Burp Suite → Repeater** and select the request sent from HTTP history.

<!-- -->

- Verify that the **Cookie** header contains `security_level=2`.

<!-- -->

- Click **Send** and confirm that the response shows `HTTP/1.1 200 OK` with the Logout Management page.

![Logout Management lab screenshot 53](HTML/images/image%2050.png)

*Figure 5.18: Verifying the authenticated Logout Management page at High security before logout.*

#### Step 19: Log Out of bWAPP at High Security

- Return to **Burp Suite's browser** and click the **Logout** link on the Logout Management page.

<!-- -->

- Confirm the logout if prompted and observe the page displayed afterward.

![Logout Management lab screenshot 54](HTML/images/image%2051.png)

*Figure 5.19: Logging out of the bWAPP application at High security level.*

#### Step 20: Replay the Authenticated Request After Logout at High Security

- Return to **Burp Suite → Repeater** and select the previously saved `GET /bWAPP/ba_logout.php` request.

<!-- -->

- Verify that the original `PHPSESSID` and `security_level=2` remain unchanged.

<!-- -->

- Click **Send** to replay the request after logout.

<!-- -->

- Examine the HTTP status and response in the **Response** panel.

![Logout Management lab screenshot 55](HTML/images/image%2052.png)

*Figure 5.20: Testing whether the original session remains accessible after logout at High security level.*

#### Step 21: Verify Session Access After Logout at High Security

- In **Burp Suite → Repeater**, examine the response to the saved authenticated request after logout.

<!-- -->

- Observe the status `HTTP/1.1 302 Found` and the header `Location: login.php`.

<!-- -->

- Record the result as **Session Access Denied** because the previous authenticated request is redirected to the login page at High security.

![Logout Management lab screenshot 56](HTML/images/image%2053.png)

*Figure 5.21: Verifying whether the previous session remains accessible after logout at High security level.*

## 5.4 Comparison of Results

#### Step 22: Compare Logout Management Results Across Security Levels

- Review the HTTP responses captured in Burp Suite at **Low, Medium, and High** security levels.

<!-- -->

- Compare whether the original authenticated session remains accessible after logout.

| Security Level | Response After Logout     | Observed Result                                                                      |
|----------------|---------------------------|--------------------------------------------------------------------------------------|
| Low (0)        | `200 OK`                  | Saved request returned a successful HTTP response; session persistence is suspected. |
| Medium (1)     | `302 Found` → `login.php` | Session access denied.                                                               |
| High (2)       | `302 Found` → `login.php` | Session access denied.                                                               |

**Result:** The old request received `200 OK` at Low security, whereas Medium and High redirected it to the login page. The screenshots establish these HTTP responses; confirming access to protected data would require checking the returned page content.

<a name="section-6"></a>

## 6. Results Analysis

## 6.1 Low Security Level (0)

- **Observed result:** After logout, replaying the previously captured `GET /bWAPP/ba_logout.php` request with `security_level=0` returned `HTTP/1.1 200 OK`.

<!-- -->

- **Explanation:** The server returned a successful HTTP response rather than redirecting the saved request to the login page. This suggests a possible logout-management weakness, but the response body must be checked to confirm whether protected content was still accessible.

## 6.2 Medium Security Level (1)

- **Observed result:** The saved request with `security_level=1` returned `HTTP/1.1 302 Found` and `Location: login.php` after logout.

<!-- -->

- **Explanation:** The server redirected the replayed request to the login page instead of serving the Logout Management page. This indicates that the old request was denied access in the tested Medium-security configuration.

## 6.3 High Security Level (2)

- **Observed result:** Replaying the request with `security_level=2` after logout also returned `HTTP/1.1 302 Found` with `Location: login.php`.

<!-- -->

- **Explanation:** As at Medium security, the server redirected the saved request to the login page. This supports the conclusion that the tested High-security request no longer provided authenticated access after logout.

## 6.4 Overall Interpretation

- The same authenticated endpoint was tested at all three security levels using a saved request and its original session cookie.

<!-- -->

- **Low:** `200 OK`, indicating possible continued access.

<!-- -->

- **Medium and High:** `302 Found` redirecting to `login.php`, indicating that the replayed request was not allowed to access the page.

<!-- -->

- These findings describe the observed HTTP responses only. They do not establish complete session invalidation across all application endpoints.

<a name="section-7"></a>

## 7. Payloads and Commands Used

## 7.1 Authenticated HTTP Request

- **Target endpoint:** `GET /bWAPP/ba_logout.php`.

<!-- -->

- **Application login:** `bee` / `bug` (the bWAPP lab credentials).

<!-- -->

- **Session identifier:** `PHPSESSID`, captured while the user was authenticated.

<!-- -->

- The saved request was sent once before logout and replayed after logout to compare the responses. As a `GET` request, it did not contain a login form body.

<!-- -->

- The request below is an illustrative format based on the Burp Suite captures. Replace the placeholders with the values from your own virtual machines and session.

``` code
GET /bWAPP/ba_logout.php HTTP/1.1
Host: <bee-box-IP>
Cookie: PHPSESSID=<session-id>; security_level=0
```

## 7.2 Security-Level and Session Cookies

- `security_level=0` indicates **Low** security.

<!-- -->

- `security_level=1` indicates **Medium** security.

<!-- -->

- `security_level=2` indicates **High** security.

<!-- -->

- `PHPSESSID` holds the session identifier. Its value is specific to the active login session and should remain the same when replaying that session's saved request after logout.

<!-- -->

- The three security levels were tested in their respective authenticated sessions; differences in their post-logout responses were examined in Burp Suite Repeater.

## 7.3 Tools and Commands Used

- **Burp Suite Proxy → HTTP history:** Located the authenticated `GET /bWAPP/ba_logout.php` request.

<!-- -->

- **Burp Suite Repeater:** Replayed the saved request before and after logout, allowing the HTTP status and `Location` header to be compared.

<!-- -->

- **`ip a`:** Displayed the Kali Linux network interfaces and assigned IP address.

<!-- -->

- **`ifconfig`:** Displayed the Bee-Box network interfaces and assigned IP address.

<!-- -->

- **`ping -c 4 &lt;bee-box-IP&gt;`:** An optional connectivity check from Kali Linux to Bee-Box, useful for troubleshooting the lab network.

**Observed outcome:** The saved request returned `200 OK` at Low security and `302 Found` with a redirect to `login.php` at Medium and High security.

<a name="section-8"></a>

## 8. Mitigation and Prevention

## 8.1 Overview

- Secure logout must prevent previously authenticated sessions from being used to access protected resources.

<!-- -->

- Redirecting a browser to the login page is not sufficient unless the server also revokes the session.

<!-- -->

- Session security should be enforced consistently across all protected endpoints and security configurations.

## 8.2 Proper Server-Side Session Invalidation

- Invalidate the server-side session immediately when the user logs out.

<!-- -->

- Remove or revoke authentication-related session data so the previous `PHPSESSID` cannot authorize further requests.

<!-- -->

- Verify that replaying an authenticated request after logout no longer returns protected content.

## 8.3 Secure Session Cookie Management

- Expire the session cookie during logout, while also invalidating the matching server-side session.

<!-- -->

- Use appropriate cookie attributes such as **HttpOnly**, **Secure** over HTTPS, and **SameSite** to reduce common session-related risks.

<!-- -->

- Regenerate the session identifier after successful login or privilege changes to limit session fixation.

## 8.4 Authentication Checks and Access Control

- Verify that each protected page checks whether the current session is authenticated and authorized.

<!-- -->

- Reject requests carrying expired, revoked, or otherwise invalid session identifiers.

<!-- -->

- Apply the same access checks to direct URLs, background requests, and endpoints accessed through saved requests.

## 8.5 Session Timeout and Sensitive Data Protection

- Configure inactivity and maximum session-lifetime limits appropriate to the application's risk.

<!-- -->

- Avoid caching sensitive authenticated pages where browser history or shared devices may expose information after logout.

<!-- -->

- Use HTTPS to protect session cookies and authentication traffic in transit.

## 8.6 Security Testing and Monitoring

- Capture a request while logged in, log out, and replay the original request with the unchanged session identifier.

<!-- -->

- Confirm both the HTTP response and returned content, not just the status code, to determine whether protected information remains accessible.

<!-- -->

- Monitor unusual session reuse and repeat logout-validation tests after changes to authentication code.

## 8.7 Final Recommendation

- Combine immediate server-side session revocation, secure cookie handling, endpoint-level access checks, and session timeouts.

<!-- -->

- Treat any post-logout response returning protected content as a security finding requiring investigation and remediation.

<!-- -->

- Verify session termination through repeatable tests at every supported security level and across relevant protected pages.

<a name="section-9"></a>

## 9. Conclusion

## 9.1 Summary of Findings

The **Broken Authentication - Logout Management** experiment compared saved authenticated requests in bWAPP at Low, Medium, and High security levels. After logout, the replayed request returned `HTTP/1.1 200 OK` at Low security, whereas Medium and High returned `HTTP/1.1 302 Found` with a redirect to `login.php`.

## 9.2 Key Technical Outcomes

Burp Suite Proxy was used to capture the authenticated `GET /bWAPP/ba_logout.php` request, and Burp Suite Repeater was used to resend it after logout. The observations show different handling of the old request across the three security levels, highlighting the importance of verifying session invalidation on the server.

## 9.3 Limitations of the Assessment

The testing was limited to the Logout Management endpoint in a deliberately vulnerable educational environment. A `200 OK` response at Low security suggests possible session persistence but does not, by itself, confirm that protected content remained accessible. The `302 Found` redirects at Medium and High show that the tested request was redirected, but do not prove that every endpoint or session-management control is secure.

---

[All manuals](../README.md) · [Open PDF](PDF/Broken-Authentication-Logout-Management.pdf) · [Weak Passwords](../Weak-Passwords/README.md)
