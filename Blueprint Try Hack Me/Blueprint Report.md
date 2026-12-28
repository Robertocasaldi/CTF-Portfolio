
# osCommerce 2.3.4 – PHP Code Injection to Remote Code Execution

## 1. Reconnaissance

The application was not accessible over HTTP on port 80. The web application was accessible over HTTPS on port 443, so I continued the enumeration using HTTPS.

![](images/Pasted%20image%2020261228180405.png)



## 2. Vulnerability Research

After identifying the application as osCommerce 2.3.4, I searched for publicly available exploits affecting this version.

I found the following Exploit-DB entry:

- **Exploit:** [osCommerce 2.3.4.1 – DB_DATABASE Remote Code Execution](https://www.exploit-db.com/exploits/44374)
    
- **EDB-ID:** 44374
    
- **CVE:** CVE-2018-25114
    

The vulnerability affects the installation process and allows an unauthenticated attacker to inject PHP code into the generated configuration file.

## 3. Vulnerability Description

**Finding: PHP Code Injection Leading to Remote Code Execution (RCE)**

The application accepts user-controlled input through the `DB_DATABASE` parameter during the installation process.

This input is inserted into the generated `configure.php` file without proper sanitization or safe handling.

As a result, an attacker can inject arbitrary PHP code, which is executed when the generated configuration file is accessed.

**Contributing Security Misconfiguration: Accessible Installation Directory**

The `/install/` directory remains accessible after installation, allowing unauthenticated users to access the installation functionality and reach the vulnerable code path.

**Impact:** Successful exploitation can lead to Remote Code Execution on the server.

## 4. Exploitation


![](images/Pasted%20image%2020261228180558.png)


I initially attempted to obtain a reverse shell using msfvenom-generated payloads. After several unsuccessful attempts, I decided to use Nishang.

 The exploit then submitted the malicious installation parameters, causing the vulnerable application to generate a modified `configure.php` file.

 I started a Python HTTP server on my Kali machine to host the Nishang PowerShell script. The target downloaded the script from my machine and executed it through PowerShell.

By accessing the generated configuration file, the injected PHP code was executed. This triggered the PowerShell payload, which downloaded and executed the Nishang script.

A Netcat listener was configured to receive the incoming reverse shell connection.

**Result:** A reverse shell was successfully obtained on the target machine.

![](images/Pasted%20image%2020261228180748.png)

![](images/Pasted%20image%2020261228180807.png)

## 5. Burp Suite Verification

After successfully exploiting the vulnerability using the Python script, I reproduced the relevant HTTP request manually using Burp Suite Repeater.

This allowed me to inspect the vulnerable parameter and understand how the injected value was processed by the application.

It also helped me understand the interaction between Python string escaping, PHP code generation and PowerShell command execution.

![](images/Pasted%20image%2020261228180654.png)


![](images/Pasted%20image%2020261228180901.png)


### Technical Note: Python, PHP and PowerShell Interaction

During this lab, I learned how different languages interact during the exploitation process.

- **Python:** used to send the HTTP POST request to the vulnerable installation endpoint.
    
- **PHP:** processes the submitted parameters and generates the vulnerable `configure.php` file.
    
- **PowerShell:** executes the command injected through the PHP code injection vulnerability.
    
- **Nishang:** provides the PowerShell reverse shell functionality.
    
- **Netcat:** listens for and receives the incoming reverse shell connection.
    

One particularly interesting aspect was understanding how quotation marks and escape characters (`\`) work when passing commands between Python, PHP and PowerShell.

This helped me understand how improperly handled user input can escape its intended string context and introduce executable PHP code into a generated PHP file.








## 6. Mitigation

1. **Remove or restrict the installation directory:** delete `/install/` after installation or restrict access to authorized administrators.
    
2. **Validate user input:** validate `DB_DATABASE` against a strict allowlist of permitted database names and reject unexpected characters.
    
3. **Avoid unsafe PHP code generation:** do not construct PHP configuration files by directly concatenating user-controlled input. Use safe configuration mechanisms and proper serialization or escaping.
    
4. **Update the application:** install a patched and supported version of osCommerce and verify that the installation process cannot be invoked again by unauthenticated users.