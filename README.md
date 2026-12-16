&#x20;OBJECTIVE



My task is to Setup and Use a Firewall on Windows.



For this task, I used Windows Defender Firewall to learn how to create and manage firewall rules and how it helps in protecting a computer from unwanted network traffic.



&#x20;IMPLEMENTATION



As per the hints and mini guide:



\* First, I opened Windows Defender Firewall with Advanced Security using `wf.msc`.



\* I checked the existing Inbound Rules and Outbound Rules to see what rules were already available in my system.



\* Then I created a new inbound rule to block incoming traffic on port 23 (Telnet).



\* While creating the rule, I selected TCP as the protocol and entered 23 as the port number.



\* I selected "Block the connection" and kept all three profiles (Domain, Private and Public) selected.



\* After creating the rule, I checked whether it was enabled and whether the correct port and protocol were selected using PowerShell.



\* I also learned how to remove a firewall rule. After checking the configuration, I removed the temporary rule using PowerShell and checked whether it was removed successfully.



CONCLUSION



As I went through this task, I learned how to use Windows Defender Firewall and how it helps to control network traffic.



I also got an idea about Inbound and Outbound Rules and learned how to create, check and delete firewall rules using PowerShell.



Overall, this task helped me understand the basic working of a firewall and why blocking unnecessary or insecure connections is important for system security.

