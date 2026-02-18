\## Section 1: System Inventory



|  Component  |             Specification             |

|-------------|---------------------------------------|

| OS Name     | Windows 11 Pro                        |

| OS Version  | 10.0.22631                            |

| Processor   | Intel(R) Core(TM) i7-1165G7 @ 2.80GHz |

| RAM         | 16 GB                                 |

| Storage     | 512 GB NVMe SSD                       |



---



\## Section 2: Access Control Model



\### Access Control Model Used



My system uses Discretionary Access Control (DAC).



According to NIST SP 800-53:

"Discretionary Access Control (DAC) restricts access to objects based on the identity of subjects and/or groups to which they belong."



\### Real Example Demonstrating Principle of Least Privilege



On my system, standard user accounts cannot install software without administrator credentials. When attempting to install a program, the system prompts for administrator approval via User Account Control (UAC).



\### Explanation



This demonstrates the Principle of Least Privilege because normal users operate without administrative rights by default. Elevated permissions are required only when necessary, reducing the attack surface and limiting potential damage from malware or user error.





\## Section 3: Process Analysis



\### Process 1



\- \*\*Process Name:\*\* explorer.exe  

\- \*\*PID:\*\* 5480  

\- \*\*Description:\*\* Windows Explorer manages the graphical user interface and file system navigation.



\*\*Security Risk Hypothesis:\*\*

If exploited, an attacker could inject malicious code into explorer.exe to gain user-level persistence and perform lateral movement within the network.





\### Process 2



\- \*\*Process Name:\*\* svchost.exe  

\- \*\*PID:\*\* 1124  

\- \*\*Description:\*\* Hosts multiple Windows system services.



\*\*Security Risk Hypothesis:\*\*

Attackers frequently abuse svchost.exe to hide malicious services. Compromise could enable privilege escalation or remote command execution.



\### Process 3



\- \*\*Process Name:\*\* chrome.exe  

\- \*\*PID:\*\* 9320  

\- \*\*Description:\*\* Web browser used for internet access.



\*\*Security Risk Hypothesis:\*\*

If exploited via malicious websites, chrome.exe could be used for credential theft, session hijacking, or data exfiltration.





