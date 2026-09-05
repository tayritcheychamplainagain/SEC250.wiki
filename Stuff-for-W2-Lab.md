Q1

![alt](https://github.com/tayritcheychamplainagain/SEC250/blob/main/Screenshot%202026-08-31%20123522.png)

Q2

![alt](https://github.com/tayritcheychamplainagain/SEC250/blob/main/Screenshot%202026-08-31%20124017.png)

Q3

![alt](https://github.com/tayritcheychamplainagain/SEC250/blob/main/Screenshot%202026-08-31%20124452.png)

Q4

![alt](https://github.com/tayritcheychamplainagain/SEC250/blob/main/Screenshot%202026-08-31%20125523.png)

Having both FTP and SAMBA open especially concerns me, FTP is an inherently insecure (nonencrypted) protocol and SAMBA has some known security vulnerabilities

Q5

![alt](https://github.com/tayritcheychamplainagain/SEC250/blob/main/Screenshot%202026-08-31%20130402.png)

![alt](https://github.com/tayritcheychamplainagain/SEC250/blob/main/Screenshot%202026-08-31%20130608.png)

Q6

![alt](https://github.com/tayritcheychamplainagain/SEC250/blob/main/Screenshot%202026-08-31%20131012.png)

Q7

I found a weird folder with various programs (cat, find, less, ls, pwd) in it, which to me signals evidence of a foreign actor in the system, why would these program executables be there? I think an attack is going on.

![alt](https://github.com/tayritcheychamplainagain/SEC250/blob/main/Screenshot%202026-09-05%20151907.png)

Q8 

1. In short, I first started by gathering OSINT on the company, finding their Apache version, and doing some research on what vulns that Apache version had. Then, armed with this knowledge, I ran a network scan on the website to see if there were any open services or ports. I found SAMBA, FTP, and most importantly, SSH. Then I did more OSINT to find potential usernames for the SSH login, and a friend gave me a trivially decryptable password. Armed with the website IP, and usernames, and a singular password, I was able to SSH into the web root. In short, I found a suspicious folder called restricted_bin, with various executables inside. Trying to create a textfile in the directory immediately gave me the context needed as to why this folder existed, as it denied me the permission. 

2. I think it could've been caught pretty early if someone ran audits on *who* exactly was logging in and what they were doing. If I were running that kind of audit, I would have immediately reported the suspicious folder in arodriguez's home directory. It may have been caught at a relatively early stage!

3. I would personally rate this vulnerability a 10, because of the way it allows people access to any file on the web root via path traversal, which the CVSS Score concurs with me on, rating this vulnerability as a 9.8. I think this could have very bad business implications, someone could arbitrarily read any document on the webroot, and with what I was able to find in this lab, any file on the server as a whole. This can give rise to leaks of confidential information, website defacement, etc. and it's just a generally awful prospect business-wise. 

4. From what I was able to gather, it was purely for 'compatibility testing', according to TechNova. I can gather from this that it was not meant to be public. I guess they thought it wasn't going to be enough of a risk if it was only a compatibility testing server? I should note I was not able to find any such formal 'Risk Acceptance Form' but the explanation I have seems good.

5. I disagree with TechNova's decision to keep the server up, as has been demonstrated in this lab, it directly lead to the open holes for a breach, one which I identified in the lab. Quite frankly, it was quite irresponsible of TechNova as a company. Sure, it may have taken some time and resources to update the server, but with a known exploitable vulnerability like this one, I think it would have been very much essential to update it. The fact that the server has all the public information one needs to log into it, is damning. No amount of business justification could outweigh the serious and blatant security holes here.