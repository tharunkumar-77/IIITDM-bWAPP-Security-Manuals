# Weak Passwords

[All manuals](../README.md) · [Open PDF](PDF/Broken-Authentication-Weak-Passwords.pdf) · [Logout Management](../Logout-Management/README.md)

**Broken Authentication** · bWAPP · Tharun Kumar S · IIITDM Kancheepuram · December 2026

[Introduction](#section-1) · [Overview](#section-2) · [Scope](#section-3) · [Setup](#section-4) · [Walkthrough](#section-5) · [Results](#section-6) · [Reference](#section-7) · [Mitigation](#section-8) · [Conclusion](#section-9)

<a name="section-1"></a>

## 1. Introduction

Authentication is a fundamental security mechanism that protects web applications from unauthorized access. Weak password authentication occurs when applications allow predictable or easily guessable credentials, potentially exposing user accounts to security threats.

This manual focuses on **Broken Authentication - Weak Passwords**, demonstrated using the deliberately vulnerable bWAPP (Buggy Web Application) environment.

The practical assessment uses **Kali Linux** as the testing machine and **Bee-Box** as the vulnerable target, both running through Oracle VirtualBox. Burp Suite is used to inspect HTTP authentication requests and analyze server responses.

The assessment examines authentication behavior under three security configurations:

- Low Security Level

<!-- -->

- Medium Security Level

<!-- -->

- High Security Level

The objective is to evaluate authentication weaknesses, compare security-level responses, and identify suitable prevention techniques. All testing is conducted within an isolated, authorized educational laboratory environment.

<a name="section-2"></a>

## 2. Vulnerability Overview

## 2.1 What is Broken Authentication?

Broken Authentication occurs when weaknesses in an application's authentication mechanisms allow unauthorized users to gain access to protected accounts or resources.

Such weaknesses may involve predictable credentials, insecure session handling, or insufficient login protection.

## 2.2 What is Weak Password Authentication?

Weak Password Authentication occurs when an application accepts simple, commonly used, or easily guessable passwords.

Attackers may exploit these weaknesses through password guessing or automated login attempts to gain unauthorized access.

## 2.3 Why Does This Vulnerability Occur?

This vulnerability primarily results from inadequate password security policies and insufficient authentication controls.

Common causes include:

- **Weak Password Policies:** Allowing simple passwords such as `123456`, `password`, or `test`.

<!-- -->

- **Lack of Password Validation:** Failing to reject commonly used or compromised passwords.

<!-- -->

- **Insufficient Login Protection:** Missing rate limiting or restrictions on repeated login attempts.

<!-- -->

- **Default Credentials:** Retaining predictable usernames and passwords.

## 2.4 Potential Impact

Weak password authentication may result in:

- **Unauthorized Access:** Attackers gaining access to user accounts.

<!-- -->

- **Account Compromise:** Unauthorized control over authenticated sessions.

<!-- -->

- **Sensitive Data Exposure:** Disclosure of confidential user information.

<!-- -->

- **Data Manipulation:** Unauthorized modification or deletion of application data.

The actual impact depends on the compromised account's permissions and the application's security controls.

<a name="section-3"></a>

## 3. Objectives and Scope

## 3.1 Objectives

The primary objectives of this security assessment are:

1.  To understand weak password authentication and its security risks.

<!-- -->

2.  To configure a vulnerable testing environment using Kali Linux, Bee-Box, and bWAPP.

<!-- -->

3.  To test authentication behavior across Low, Medium, and High security levels.

<!-- -->

4.  To inspect HTTP login requests and server responses using Burp Suite.

<!-- -->

5.  To compare authentication results and identify appropriate mitigation techniques.

## 3.2 Scope of Assessment

This assessment focuses on the Broken Authentication - Weak Passwords vulnerability in bWAPP.

The assessment includes:

- Testing predictable credentials under different security configurations.

<!-- -->

- Capturing and analyzing authentication requests.

<!-- -->

- Comparing server responses across security levels.

<!-- -->

- Documenting findings using screenshots and observations.

## 3.3 Testing Environment and Limitations

The assessment is conducted within an isolated educational laboratory using Kali Linux and Bee-Box through Oracle VirtualBox.

Testing is restricted to the deliberately vulnerable bWAPP application. The findings represent observed authentication behavior and do not establish the overall security of the application.

<a name="section-4"></a>

## 4. Lab Setup and Software Installation

## 4.1 Software Requirements

The following software and tools are used to perform the Broken Authentication - Weak Passwords experiment.

| Software / Tool                        | Purpose                                                           | Download Link                                                              |
|----------------------------------------|-------------------------------------------------------------------|----------------------------------------------------------------------------|
| Oracle VirtualBox                      | Runs the testing and vulnerable target virtual machines.          | [VirtualBox Downloads](https://www.virtualbox.org/wiki/Downloads)          |
| Kali Linux (Prebuilt VirtualBox Image) | Security testing machine used to access bWAPP and run Burp Suite. | [Kali Pre-built VMs](https://www.kali.org/get-kali/#kali-virtual-machines) |
| Bee-Box v1.6 (bWAPP)                   | Deliberately vulnerable target machine hosting bWAPP.             | [Bee-Box Download](https://sourceforge.net/projects/bwapp/files/bee-box/)  |

## 4.2 Downloading the Required Software

#### Step 1: Download and Install Oracle VirtualBox

1.  Visit the [official VirtualBox download page](https://www.virtualbox.org/wiki/Downloads).

<!-- -->

2.  Under **VirtualBox Platform Packages**, select **Windows hosts**.

<!-- -->

3.  Download the installer and follow the setup wizard to install VirtualBox.

<!-- -->

4.  Launch Oracle VirtualBox and verify that the VirtualBox Manager opens.

![Weak Passwords lab screenshot 1](HTML/images/image.png)

![Weak Passwords lab screenshot 2](HTML/images/image%201.png)

![Weak Passwords lab screenshot 3](HTML/images/image%202.png)

![Weak Passwords lab screenshot 4](HTML/images/image%203.png)

![Weak Passwords lab screenshot 5](HTML/images/image%204.png)

![Weak Passwords lab screenshot 6](HTML/images/image%205.png)

*Figure 4.1: Downloading and installing Oracle VirtualBox.*

#### Step 2: Download the Prebuilt Kali Linux VirtualBox Image

1.  Visit [Kali Linux – Pre-built Virtual Machines](https://www.kali.org/get-kali/#kali-virtual-machines).

<!-- -->

2.  Select the **VirtualBox** option for the **64-bit (AMD64)** architecture.

<!-- -->

3.  Download the compressed virtual machine archive (`.7z`).

<!-- -->

4.  An installer ISO is **not** required because the downloaded image is already configured for VirtualBox.

![Weak Passwords lab screenshot 7](HTML/images/image%206.png)

*Figure 4.2: Downloading the prebuilt Kali Linux VirtualBox image.*

#### Step 3: Download the Bee-Box Virtual Machine

1.  Visit the [Bee-Box download page](https://sourceforge.net/projects/bwapp/files/bee-box/).

<!-- -->

2.  Download `bee-box_v1.6.7z`, which contains the vulnerable bWAPP environment.

<!-- -->

3.  Keep the archive ready for the Bee-Box configuration steps.

![Weak Passwords lab screenshot 8](HTML/images/image%207.png)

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

![Weak Passwords lab screenshot 9](HTML/images/image%208.png)

![Weak Passwords lab screenshot 10](HTML/images/image%209.png)

*Figure 4.4: Extracting the Kali Linux VirtualBox machine files.*

#### Step 5: Add the Existing Kali Machine to VirtualBox

1.  Open **Oracle VirtualBox Manager**.

<!-- -->

2.  Select **Machine → Add** (or use the available Add option).

<!-- -->

3.  Browse to the extracted Kali folder and select the `.vbox` file.

<!-- -->

4.  Confirm that the Kali Linux machine now appears in VirtualBox Manager.

![Weak Passwords lab screenshot 11](HTML/images/image%2010.png)

![Weak Passwords lab screenshot 12](HTML/images/image%2011.png)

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

![Weak Passwords lab screenshot 13](HTML/images/image%2012.png)

![Weak Passwords lab screenshot 14](HTML/images/image%2013.png)

![Weak Passwords lab screenshot 15](HTML/images/image%2014.png)

*Figure 4.6: Reviewing the hardware allocation of the prebuilt Kali machine.*

#### Step 7: Start Kali Linux and Sign In

1.  In VirtualBox Manager, select the registered Kali Linux machine and click **Start**.

<!-- -->

2.  Allow Kali Linux to boot to the login screen.

<!-- -->

3.  Sign in using the default credentials supplied with the official prebuilt image: username `kali` and password `kali`.

<!-- -->

4.  Verify that the Kali Linux desktop loads successfully.

![Weak Passwords lab screenshot 16](HTML/images/image%2015.png)

*Figure 4.7: Successfully starting the prebuilt Kali Linux virtual machine.*

#### Step 8: Verify Kali Linux Network Interfaces

1.  Open the Kali Linux terminal using `Ctrl + Alt + T`.

<!-- -->

2.  Run `ip a` to view the available network interfaces and assigned IP addresses.

<!-- -->

3.  Record the displayed interface information. Connectivity with Bee-Box will be verified after both virtual machines are configured.

![Weak Passwords lab screenshot 17](HTML/images/image%2016.png)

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

![Weak Passwords lab screenshot 18](HTML/images/image%2017.png)

![Weak Passwords lab screenshot 19](HTML/images/b5fb19e1-69b7-4e73-ba8f-88946d1318b3.png)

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

![Weak Passwords lab screenshot 20](HTML/images/image%2018.png)

*Figure 4.10: Creating a new bee-box virtual machine in Oracle VirtualBox.*

#### Step 11: Configure Bee-Box Virtual Machine Hardware

- In the **Hardware** configuration window, set **Base Memory** to `2048 MB (2 GB)` or higher, depending on the available system RAM.

<!-- -->

- Leave **Enable EFI** unchecked.

<!-- -->

- Click **Next** to proceed to the virtual hard disk configuration.

![Weak Passwords lab screenshot 21](HTML/images/image%2019.png)

*Figure 4.11: Allocating RAM and CPU resources for the bee-box virtual machine.*

#### Step 12: Attach the Existing Bee-Box Virtual Hard Disk

- Select the **bee-box** virtual machine and click **Settings → Storage**.

<!-- -->

- Under **Controller: SATA**, click the **Add Hard Disk (+)** icon and select **Choose a Disk File**.

<!-- -->

- Browse to the extracted bee-box folder and select the main `bee-box.vmdk` file (approximately 1 KB).

<!-- -->

- Click **Open → Choose → OK** to attach the disk.

![Weak Passwords lab screenshot 22](HTML/images/image%2020.png)

![Weak Passwords lab screenshot 23](HTML/images/5310073a-ccde-4118-981a-f155deebbc35.png)

![Weak Passwords lab screenshot 24](HTML/images/image%2021.png)

*Figure 4.12: Attaching the existing bee-box virtual hard disk through VirtualBox Storage settings.*

#### Step 13: Start the Bee-Box Virtual Machine

- In **Oracle VirtualBox Manager**, select the **bee-box** virtual machine.

<!-- -->

- Verify that `bee-box.vmdk` is attached under **Storage → SATA Port 0**.

<!-- -->

- Click the green **Start** button to boot bee-box.

<!-- -->

- Wait for the Ubuntu desktop or login screen to appear.

![Weak Passwords lab screenshot 25](HTML/images/image%2022.png)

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

![Weak Passwords lab screenshot 26](HTML/images/image%2023.png)

*Figure 4.14: Configuring Kali Linux and bee-box to communicate through the same network.*

#### Step 15: Verify IP Addresses and Network Connectivity

- Start both **Kali Linux** and **bee-box** virtual machines.

<!-- -->

- Open the terminal in Kali Linux and run `ip a` to check its IP address.

<!-- -->

- Open the terminal in bee-box and run `ifconfig` to check its IP address.

<!-- -->

- Ensure both machines are connected to the same network, with IP addresses in the same subnet (e.g., Kali: `192.168.56.101`, bee-box: `192.168.56.102`). The IP addresses may vary depending on the network configuration.

![Weak Passwords lab screenshot 27](HTML/images/image%2024.png)

![Weak Passwords lab screenshot 28](HTML/images/image%2025.png)

*Figure 4.15: Verifying network connectivity between Kali Linux and bee-box using their assigned IP addresses.*

<a name="section-5"></a>

## 5. Attack Walkthrough: Broken Authentication - Weak Passwords

#### Step 1: Access the bWAPP Application

- Start both **Kali Linux** and **bee-box** virtual machines in Oracle VirtualBox.

<!-- -->

- Open **Firefox** inside Kali Linux.

<!-- -->

- Enter `http://<bee-box-IP>/` in the address bar, replacing `<bee-box-IP>` with the actual IP address of bee-box.

<!-- -->

- Press **Enter** to access the bWAPP homepage.

![Weak Passwords lab screenshot 29](HTML/images/image%2026.png)

*Figure 5.1: Accessing the bWAPP application through Firefox in Kali Linux.*

#### Step 2: Log In to the bWAPP Application

- On the bWAPP homepage, locate the **Login** section.

<!-- -->

- Enter `bee` in the **Username** field.

<!-- -->

- Enter `bug` in the **Password** field.

<!-- -->

- Click the **Login** button to access the bWAPP portal.

![Weak Passwords lab screenshot 30](HTML/images/image%2027.png)

*Figure 5.2: Logging into the bWAPP application using the default credentials.*

#### Step 3: Select the Weak Passwords Vulnerability

- After logging in, locate the **Bugs** dropdown menu on the bWAPP portal.

<!-- -->

- Select **A2 - Broken Auth. & Session Mgmt. → Broken Authentication - Weak Passwords**.

<!-- -->

- Set the **Security Level** to **Low**.

<!-- -->

- Click the **Hack** button to open the vulnerable login form.

![Weak Passwords lab screenshot 31](HTML/images/image%2028.png)

*Figure 5.3: Selecting the Broken Authentication - Weak Passwords vulnerability at Low security level.*

#### Step 4: Test Weak Credentials at Low Security

- On the **Broken Authentication - Weak Passwords** login form, enter `test` in the **Username** field.

<!-- -->

- Enter `test` in the **Password** field.

<!-- -->

- Click the **Login** button to submit the credentials.

<!-- -->

- Observe the **successful login** message displayed by the application.

![Weak Passwords lab screenshot 32](HTML/images/image%2029.png)

![Weak Passwords lab screenshot 33](HTML/images/image%2030.png)

*Figure 5.4: Demonstrating successful authentication using weak credentials at Low security level.*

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

![Weak Passwords lab screenshot 34](HTML/images/image%2031.png)

![Weak Passwords lab screenshot 35](HTML/images/image%2032.png)

*Figure 5.5: Launching Burp Suite and configuring a temporary project for HTTP request analysis.*

#### Step 6: Open Burp Suite's Built-in Browser

- In **Burp Suite**, click the **Proxy** tab.

<!-- -->

- Select the **Intercept** subtab.

<!-- -->

- Click **Open browser** to launch Burp Suite's built-in browser.

<!-- -->

- Enter `http://<bee-box-IP>/` in the address bar, replacing `<bee-box-IP>` with the actual bee-box IP address.

<!-- -->

- Log in using `bee` / `bug` and navigate to **Broken Authentication - Weak Passwords** at **Low** security level.

![Weak Passwords lab screenshot 36](HTML/images/image%2033.png)

![Weak Passwords lab screenshot 37](HTML/images/image%2034.png)

*Figure 5.6: Opening Burp Suite's built-in browser to capture HTTP requests from the bWAPP application.*

#### Step 7: Intercept the Login Request Using Burp Suite

- In **Burp Suite → Proxy → Intercept**, click **Intercept off** to change it to **Intercept on**.

<!-- -->

- Return to Burp Suite's browser and open the **Weak Passwords** login form at **Low** security level.

<!-- -->

- Enter `test` as the **Username** and `test` as the **Password**.

<!-- -->

- Click **Login** to submit the credentials.

<!-- -->

- Return to Burp Suite to view the intercepted HTTP `POST` request containing the submitted credentials.

![Weak Passwords lab screenshot 38](HTML/images/image%2035.png)

![Weak Passwords lab screenshot 39](HTML/images/image%2036.png)

*Figure 5.7: Intercepting the weak-password login request at Low security level using Burp Suite.*

#### Step 8: Locate and Analyze the Intercepted Login Request

- In **Burp Suite → Proxy → Intercept**, locate the captured `POST /bWAPP/ba_weak_pwd.php` request.

<!-- -->

- Find the **Cookie** header and verify that `security_level=0`, indicating Low security.

<!-- -->

- Scroll down to the request body and locate `login=test&password=test&form=submit`.

![Weak Passwords lab screenshot 40](HTML/images/image%2037.png)

*Figure 5.8: Analyzing the HTTP POST request containing weak login credentials at Low security level.*

#### Step 9: Send the Login Request to Burp Repeater

- Right-click anywhere inside the intercepted request and select **Send to Repeater**.

<!-- -->

- Click the **Repeater** tab at the top of Burp Suite.

<!-- -->

- Click **Send** to forward the captured request to the bWAPP server.

<!-- -->

- Observe the HTTP response displayed in the **Response** panel.

![Weak Passwords lab screenshot 41](HTML/images/image%2038.png)

![Weak Passwords lab screenshot 42](HTML/images/image%2039.png)

*Figure 5.9: Sending the captured login request to Burp Repeater and examining the server response.*

#### Step 10: Verify the Login Response at Low Security

- In **Burp Suite → Repeater**, examine the **Response** panel on the right.

<!-- -->

- Press **Ctrl + F** and search for `success` to locate the authentication result.

<!-- -->

- Verify that the server accepts the credentials `test` / `test`.

<!-- -->

- Record the result as **Login Successful**.

![Weak Passwords lab screenshot 43](HTML/images/image%2040.png)

*Figure 5.10: Confirming successful authentication using weak credentials at Low security level.*

#### Step 11: Change the Security Level to Medium

- Return to **Burp Suite's browser** and open the bWAPP portal.

<!-- -->

- Locate the **Security Level** dropdown and change it from **Low** to **Medium**.

<!-- -->

- Click **Set** to apply the new security level.

<!-- -->

- Select **Broken Authentication - Weak Passwords** and click **Hack** to reopen the login form.

![Weak Passwords lab screenshot 44](HTML/images/image%2041.png)

*Figure 5.11: Configuring the bWAPP application to test weak passwords at Medium security level.*

#### Step 12: Test Weak Credentials at Medium Security

- On the **Weak Passwords** login form, enter `test` as the **Username** and `test` as the **Password**.

<!-- -->

- Open **Burp Suite → Proxy → Intercept** and enable **Intercept on**.

<!-- -->

- Return to Burp's browser and click **Login** to submit the credentials.

<!-- -->

- In Burp Suite, locate the intercepted `POST /bWAPP/ba_weak_pwd.php` request.

![Weak Passwords lab screenshot 45](HTML/images/image%2042.png)

*Figure 5.12: Capturing the weak-password login attempt at Medium security level.*

#### Step 13: Analyze the Medium Security Response

- In the intercepted request, verify that the **Cookie** header contains `security_level=1`.

<!-- -->

- Right-click the request and select **Send to Repeater**.

<!-- -->

- Open the **Repeater** tab and click **Send**.

<!-- -->

- Examine the **Response** panel and search for `invalid credentials`.

<!-- -->

- Record the result as **Login Failed: Invalid Credentials**.

![Weak Passwords lab screenshot 46](HTML/images/image%2043.png)

![Weak Passwords lab screenshot 47](HTML/images/image%2044.png)

*Figure 5.13: Confirming that Medium security rejects the weak credentials.*

#### Step 14: Change the Security Level to High

- Return to **Burp Suite's browser** and open the bWAPP portal.

<!-- -->

- Locate the **Security Level** dropdown and select **High**.

<!-- -->

- Click **Set** to apply the new security level.

<!-- -->

- Select **Broken Authentication - Weak Passwords** and click **Hack** to open the login form.

![Weak Passwords lab screenshot 48](HTML/images/image%2045.png)

*Figure 5.14: Configuring bWAPP to test weak passwords at High security level.*

#### Step 15: Test Weak Credentials at High Security

- On the **Weak Passwords** login form, enter `test` as the **Username** and `test` as the **Password**.

<!-- -->

- In **Burp Suite → Proxy → Intercept**, enable **Intercept on**.

<!-- -->

- Return to Burp's browser and click **Login**.

<!-- -->

- Locate the intercepted `POST /bWAPP/ba_weak_pwd.php` request and verify that the **Cookie** header contains `security_level=2`.

![Weak Passwords lab screenshot 49](HTML/images/image%2046.png)

*Figure 5.15: Capturing the weak-password login attempt at High security level.*

#### Step 16: Analyze the High Security Response

- In **Burp Suite → Proxy → Intercept**, right-click the captured POST request and select **Send to Repeater**.

<!-- -->

- Open the **Repeater** tab and verify that the Cookie header contains `security_level=2`.

<!-- -->

- Click **Send** to submit the request to the bWAPP server.

<!-- -->

- In the **Response** panel, search for `invalid credentials`.

<!-- -->

- Record the result as **Login Failed: Invalid Credentials**.

![Weak Passwords lab screenshot 50](HTML/images/image%2047.png)

*Figure 5.16: Verifying the High-security authentication response in Burp Suite Repeater.*

#### Step 17: Compare the Results Across Security Levels

- Review the login responses captured using Burp Suite at Low, Medium, and High security levels.

<!-- -->

- Record the observed results in the following table.

| Security Level | Username | Password | Result              |
|----------------|----------|----------|---------------------|
| Low (0)        | test     | test     | Login Successful    |
| Medium (1)     | test     | test     | Invalid Credentials |
| High (2)       | test     | test     | Invalid Credentials |

**Result:** The weak credentials were accepted at Low security but rejected at Medium and High security levels.

<a name="section-6"></a>

## 6. Results Analysis

## 6.1 Low Security Level (0)

- **Observed result:** Burp Suite Repeater displayed `Successful login!` when the username and password were both `test`.

<!-- -->

- **Explanation:** Under the Low security setting, bWAPP accepted this predictable credential pair. The result demonstrates a weak-password authentication risk in the tested configuration.

## 6.2 Medium Security Level (1)

- **Observed result:** With `security_level=1`, the same credentials produced `Invalid credentials!`.

<!-- -->

- **Explanation:** The unchanged login details were rejected under Medium security, indicating different authentication behavior from Low security. The precise server-side validation rule was not established by this test.

## 6.3 High Security Level (2)

- **Observed result:** With `security_level=2`, Burp Suite again displayed `Invalid credentials!`.

<!-- -->

- **Explanation:** The High setting also rejected this weak credential pair. This shows that the tested login attempt failed, but does not establish whether other weak passwords or automated attempts are prevented.

## 6.4 Overall Interpretation

- The request body remained `login=test&password=test&form=submit` across all three tests; the `security_level` cookie differed.

<!-- -->

- The evidence supports the finding that bWAPP accepted the test credentials at Low security but rejected them at Medium and High security. It does not identify which internal authentication checks caused the difference.

<a name="section-7"></a>

## 7. Payloads and Commands Used

## 7.1 Test Credentials and HTTP Request

- **Username:** `test`

<!-- -->

- **Password:** `test`

<!-- -->

- **Target endpoint:** `POST /bWAPP/ba_weak_pwd.php`

<!-- -->

- **Content type:** `application/x-www-form-urlencoded`

<!-- -->

- The Burp Suite capture shows the following HTTP request format. Replace `&lt;bee-box-IP&gt;` with the IP address assigned to your target machine.

``` code
POST /bWAPP/ba_weak_pwd.php HTTP/1.1
Host: <bee-box-IP>
Content-Type: application/x-www-form-urlencoded
Cookie: PHPSESSID=<session-id>; security_level=0

login=test&password=test&form=submit
```

## 7.2 Security-Level Cookie

- `security_level=0` represents **Low** security.

<!-- -->

- `security_level=1` represents **Medium** security.

<!-- -->

- `security_level=2` represents **High** security.

<!-- -->

- The `login` and `password` fields remained the same during the comparison; the security-level value changed.

<!-- -->

- `PHPSESSID` identifies the application's session. Its actual value varies between sessions, so the example uses a placeholder.

## 7.3 Tools and Commands Used

- **Burp Suite Proxy / Intercept:** Captured the HTTP POST request, submitted form parameters, and security-level cookie.

<!-- -->

- **Burp Suite Repeater:** Resent the captured requests and inspected the response messages for each security level.

<!-- -->

- **`ip a`:** Displayed the Kali Linux network interfaces and IP address.

<!-- -->

- **`ifconfig`:** Displayed the Bee-Box network interfaces and IP address.

<a name="section-8"></a>

## 8. Mitigation and Prevention

## 8.1 Overview

- Weak passwords allow attackers to guess or reuse predictable credentials and access user accounts.

<!-- -->

- Security controls should prevent weak password selection and restrict repeated login attempts.

<!-- -->

- Combining multiple protections reduces the risk of account compromise.

## 8.2 Strong Password Policies and Password Validation

- Encourage long, unique passwords or passphrases for every account.

<!-- -->

- Reject common or compromised passwords such as `123456`, `password`, and `test` during registration and password changes.

<!-- -->

- Remove default and demonstration credentials before deploying an application to production.

## 8.3 Login Rate Limiting and Account Protection

- Limit repeated failed login attempts to reduce automated password guessing.

<!-- -->

- Apply temporary delays or additional verification when login activity appears suspicious.

<!-- -->

- Design protective limits to avoid allowing attackers to easily lock out legitimate users.

## 8.4 Multi-Factor Authentication (MFA)

- Require an additional authentication factor beyond the account password.

<!-- -->

- Use MFA to reduce unauthorized access even when a password has been guessed.

<!-- -->

- Prioritize MFA for administrator accounts and access to sensitive information.

## 8.5 Secure Password Storage and Transmission

- Never store passwords in plaintext or use reversible encryption for routine password verification.

<!-- -->

- Store passwords with properly configured, salted hashing algorithms such as Argon2id or bcrypt.

<!-- -->

- Use HTTPS to protect credentials during transmission and manage authenticated sessions securely.

## 8.6 Login Monitoring and Security Testing

- Record failed login attempts and monitor repeated failures against individual or multiple accounts.

<!-- -->

- Test weak-password rejection, login throttling, and MFA in an authorized environment.

<!-- -->

- The bWAPP `test:test` experiment shows different responses at Low, Medium, and High security, but it does not prove all authentication protections are effective.

## 8.7 Final Recommendation

- Combine password screening, login rate limiting, MFA, secure password handling, and continuous monitoring.

<!-- -->

- Verify authentication protections during development and review them regularly.

<!-- -->

- Avoid relying on password complexity rules as the only security measure.

<a name="section-9"></a>

## 9. Conclusion

## 9.1 Summary of Findings

In the bWAPP Weak Passwords experiment, the credentials `test:test` were accepted at **Low** security and rejected with an **Invalid Credentials** response at **Medium** and **High** security.

## 9.2 Key Technical Outcomes

Burp Suite was used to inspect and replay authentication requests. The tests documented differences in the application's responses across the three security levels.

## 9.3 Limitations of the Assessment

The assessment used one known weak credential pair in a deliberately vulnerable training application. Rejection of that pair does not prove that all weak passwords or automated attacks are blocked.

---

[All manuals](../README.md) · [Open PDF](PDF/Broken-Authentication-Weak-Passwords.pdf) · [Logout Management](../Logout-Management/README.md)
