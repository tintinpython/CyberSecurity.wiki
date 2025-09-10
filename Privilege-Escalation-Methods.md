<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>Privilege escalation is a critical phase in both ethical hacking and adversarial attacks—where the goal is to gain higher-level access on a system than originally permitted. Since you're building audit scripts and cyber labs, here's a modular breakdown of <strong>privilege escalation techniques</strong> across platforms, with examples and detection ideas:</p>
<hr />
<h2>🧱 Categories of Privilege Escalation</h2>

Type | Description
-- | --
Vertical Escalation | Gaining higher privileges (e.g., user → root or admin)
Horizontal Escalation | Gaining access to other users at the same privilege level


<hr />
<h2>🧑‍💻 Common Techniques (Linux &amp; Windows)</h2>
<h3>🔐 Linux-Based Methods</h3>
<ul>
<li><p><strong>SUID Binaries Abuse</strong><br />
Exploit binaries with the <code>setuid</code> bit set to run as root.<br />
Example: <code>find / -perm -4000 -type f 2&gt;/dev/null</code></p>
</li>
<li><p><strong>Misconfigured <code>sudo</code> Access</strong><br />
If <code>sudo</code> allows running commands without password, exploit it.<br />
Example: <code>sudo vim</code>, then <code>:!sh</code> to spawn a shell.</p>
</li>
<li><p><strong>Kernel Exploits</strong><br />
Use known vulnerabilities (e.g., Dirty COW) to escalate.<br />
Tools: <code>exploit-db</code>, <code>linux-exploit-suggester.sh</code></p>
</li>
<li><p><strong>Writable <code>/etc/passwd</code> or <code>/etc/sudoers</code></strong><br />
Modify user privileges directly if misconfigured.</p>
</li>
<li><p><strong>Cron Job Hijacking</strong><br />
Inject malicious scripts into root-owned cron jobs.</p>
</li>
<li><p><strong>PATH Hijacking</strong><br />
If root runs a script with untrusted <code>$PATH</code>, place a malicious binary.</p>
</li>
</ul>
<hr />
<h3>🪟 Windows-Based Methods</h3>
<ul>
<li><p><strong>Bypass UAC (User Account Control)</strong><br />
Abuse auto-elevating binaries or misconfigured UAC settings.</p>
</li>
<li><p><strong>Unquoted Service Paths</strong><br />
Inject malicious executables into service paths with spaces.<br />
Example: <code>C:\Program Files\My App\app.exe</code> → place <code>My.exe</code></p>
</li>
<li><p><strong>DLL Hijacking</strong><br />
Replace DLLs loaded by privileged apps with malicious ones.</p>
</li>
<li><p><strong>Token Impersonation / Potatoes</strong><br />
Use tools like <code>Juicy Potato</code> or <code>Rogue Potato</code> to impersonate tokens.</p>
</li>
<li><p><strong>AlwaysInstallElevated</strong><br />
If enabled in registry, install <code>.msi</code> files with SYSTEM privileges.</p>
</li>
<li><p><strong>Insecure Registry Permissions</strong><br />
Modify startup keys or service configs to run malicious code.</p>
</li>
</ul>
<hr />
<h2>🧪 Tools for Enumeration</h2>
<ul>
<li><strong>Linux</strong>: <code>LinPEAS</code>, <code>Linux Exploit Suggester</code>, <code>pspy</code>, <code>chkrootkit</code></li>
<li><strong>Windows</strong>: <code>WinPEAS</code>, <code>Seatbelt</code>, <code>PowerUp</code>, <code>AccessChk</code></li>
</ul>
<hr />
<h2>🛡️ Detection &amp; Defense</h2>
<ul>
<li>Monitor for unusual use of <code>sudo</code>, <code>setuid</code>, or service creation.</li>
<li>Use SIEM tools to correlate privilege escalation attempts.</li>
<li>Harden configurations: disable unnecessary SUIDs, enforce UAC, restrict cron jobs.</li>
</ul>
<hr />
<p>Would you like a visual cheat sheet or audit script to detect these in your cyber lab? I can also help you build a modular privilege escalation scanner for Linux or Windows.</p>
<!--EndFragment --></BODY></HTML>