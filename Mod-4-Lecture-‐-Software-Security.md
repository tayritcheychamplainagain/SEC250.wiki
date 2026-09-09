SOFTWARE SECURITY!!!!

why is it important? - increased use of software, and webapps as well as IoT devices. not all of these implements use best practices. updated security policies and software is essential! especially for high-risk industries (aviation, medical!) 

we use countermeasures to make software safe!!!!!!

completeness and correctness of inputs - make sure no important inputs are missing, make sure said inputs are valid and safe
data in transmission and storage - make sure the data is not lost or altered, and remains accurate and consistent over time.
completeness and correctness of processing - make sure systems perform all steps they need to, and make sure they perform those steps right
completeness and correctness of updates - ensures updates occur where they should, and apply what they should.

firewalls are very vulnerable to stuff like port scans, recon, attack surface determination, etc. if this control is too permissive, attackers can easily bypass all controls and attack directly. for webapps, firewalls can take the forms of checks for SQL injection and XSS detection. subject to bypass attempts, DoS attempts, misconfigs, etc.

web server is vuln to sql injection, xss, file inclusion, rce, business logic attacks, auth flaws (bad passwords, etc.)

databases vuln to SQL injection, privilege escalation, data corruption / tampering, backup/snapshot theft.

OSes themselves can be vuln to command injection, priv escalation, FS attacks, memory attacks, DoSing through resource exhaustion, etc.

vulns in webapps - misconfigs, invalid inputs, not patching, permissions, downloads, login/logout issues

vulns in web browsers - bad configs, non-needed addons, popups, scripts, and also potential for running malware / executables.

vulns in web servers - default users / perms not changed, dir perms not changed and badly set up, sample files and scripts undeleted, not patching, generally just default configs and not having firewall configs

SQL injection attacks used to understand database contents and structure, to get data from the database, modifying data, bypassing auth, executing cmds remotely

cmd injection attacks - unsanitized inputs allows for user data to be entered directly into the system shell along with a prompt

..say, (legitimate command) && sudo rm -rf /* --no-preserve-root

xss - when inputs not validated, attkers can embed a script into an input field. this then gets passed to other users which have it execute in their browser. 

PREVENTIONS!

Validate all inputs.

Configure things appropriately

patch everything all the time

don't save credentials in a web browser

Authentication and Encryption on the web, achieved with Digital Certs and TLS (HTTPS)
















