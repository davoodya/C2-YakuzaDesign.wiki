Getting Started & Deployment
0-PI-AGENT-SUGGESTION-AUDIT.md
README.md
c2_server.py
miscs/cp_files.sh
requirements-win.txt
requirements.txt
This page covers everything needed to install, configure, and launch the Yakuza C2 Framework — from dependency installation through server startup and client deployment. It also documents the agent audit report and the helper scripts in miscs/.

Prerequisites
Requirement
Detail
Python	3.8+ (3.9+ recommended)
pip	Python package manager
OS (Server)	Windows 10+ or Linux (Ubuntu 20.04+, Debian, Arch)
OS (Client)	Windows 10+ or Linux (GUI or headless)
Network	TCP port 12921 (default) open between server and clients
Sources: 
README.md
#179-181
 
settings.py
#3-4

Installation
1. Clone the Repository
git clone https://github.com/davoodya/C2-YakuzaDesign.git
cd C2-YakuzaDesign
2. Install Dependencies
Two requirements files are provided — one cross-platform and one Windows-specific:

# Cross-platform (server or Linux client)
pip install -r requirements.txt
 
# Windows client (includes pynput, pyperclip, pywin32)
pip install -r requirements-win.txt
Sources: 
README.md
#186-196

Dependency Comparison
The two requirements files share a common base but diverge for platform-specific client capabilities.

Package
Version
requirements.txt
requirements-win.txt
Purpose
cryptography	43.0.1	✅	✅	Fernet (AES-256) encryption via encryption.py
requests	2.32.3	✅	✅	HTTP client for all client→server communication
colorama	0.4.6	✅	✅	Colored terminal output
pyzipper	0.3.6	✅	✅	AES-encrypted ZIP archives (ZIP_LZMA, WZ_AES)
pillow	10.4.0	✅	✅	Screenshot capture (ImageGrab)
inputimeout	1.0.4	✅	✅	Timeout-aware input() for keep-alive on cloud hosts
rotate-screen	0.1.5	✅	✅	Screen rotation (Windows only at runtime)
configparser	7.1.0	✅	✅	Configuration parsing
pynput	1.7.7	❌	✅	Keylogging (Listener) and keyboard control (Controller)
pyperclip	1.9.0	❌	✅	Clipboard access (paste())
pywin32	307	❌	✅	Windows API bindings
The cross-platform requirements.txt omits pynput, pyperclip, and pywin32 because those are only needed by win_client.py. Linux clients import pyperclip directly but do not require pywin32 or pynput (headless variant) or obtain them from system packages (GUI variant).

Sources: 
requirements.txt
#1-21
 
requirements-win.txt
#1-24
 
win_client.py
#14-16
 
linux_client_headless.py
#15

Configuration (settings.py)
Before launching any component, settings.py must be edited. Every server and client module imports constants from this single file.

Shared Parameters (Server + Client)
Constant
Default
Description
PORT	12921	TCP port for the C2 HTTP server
KEY	"U can't touch this!"	Encryption key (≤32 chars, auto-padded by pad_key)
CMD_REQUEST	"/book?isbn="	HTTP GET path for command polling
FILE_REQUEST	"/author?name="	HTTP GET path for file download requests
FILE_SEND	"/reviews"	HTTP PUT path for file uploads
RESPONSE	"/inventory"	HTTP POST path for command output
CWD_RESPONSE	"/title"	HTTP POST path for current working directory
RESPONSE_KEY	"index"	POST form variable name
ZIP_PASSWORD	b"*--->Red_Team_Winning<---*"	AES ZIP archive password
SHELL_LINUX	"/bin/bash"	Shell for Linux server shell
SHELL_WINDOWS	"cmd.exe"	Shell for Windows server shell
Sources: 
settings.py
#2-40

Server-Only Parameters
Constant
Default
Description
BIND_ADDR	"" (all interfaces)	IP to bind the ThreadingHTTPServer
INPUT_TIMEOUT	None	Seconds before auto-issuing KEEP_ALIVE_CMD; set to 225 for Azure
KEEP_ALIVE_CMD	"whoami"	Command sent when INPUT_TIMEOUT fires
INCOMING	"incoming"	Directory for client uploads (auto-created)
OUTGOING	"outgoing"	Directory staging files for client download (auto-created)
LOG	"pwned.log"	Audit log of compromised clients
HEADERS	Chrome User-Agent	HTTP headers for evasion
Sources: 
settings.py
#42-66

Client-Only Parameters
Constant
Default
Description
C2_SERVER	"localhost"	IP/hostname of the C2 server
DELAY	3	Seconds between reconnection attempts
PROXY	None	Optional Tor/SOCKS proxy dict
Sources: 
settings.py
#68-79

Critical: Change KEY and ZIP_PASSWORD before any deployment. The defaults are public. The KEY value must be identical on server and all clients.

Sources: 
0-PI-AGENT-SUGGESTION-AUDIT.md
#152-159

Encryption Bootstrap
The encryption.py module is imported by every server and client file. It creates a module-level cipher object used for all payload encryption/decryption.

cipher = Fernet(urlsafe_b64encode(pad_key(KEY).encode()))
The pad_key function appends "P" characters until the key reaches exactly 32 characters, satisfying Fernet's requirement for a 256-bit key. The padded key is then Base64-URL-safe encoded and used to instantiate a Fernet object.

Encryption bootstrap flow diagram:




















Sources: 
encryption.py
#1-16
 
c2_server.py
#18
 
win_client.py
#21
 
linux_client_headless.py
#18

Launching the Server
Server Startup Sequence
Both c2_server.py (Windows) and c2_server_linux.py (Linux) follow the same startup sequence. The Linux variant adds a shebang (#!/usr/bin/env python3) for direct execution.

Server initialization flow:
















Sources: 
c2_server.py
#454-493
 
c2_server_linux.py
#457-496

Windows Server
python c2_server.py
The server instantiates ThreadingHTTPServer at (BIND_ADDR, PORT) with C2Handler as the request handler class. Global state variables are initialized at module level:

Variable
Initial Value
Purpose
activeClient	1	Pwned ID of the currently active session
clientAccount	""	Account name of the active client
clientHostname	""	Hostname of the active client
pwnedId	0	Auto-incrementing counter for new clients
pwnedDict	{}	Maps pwned IDs → "account@hostname@epoch" strings
cwd	"~"	Current working directory of the active client
Sources: 
c2_server.py
#454-471
 
c2_server.py
#482-489

Linux Server
python3 c2_server_linux.py
# or
chmod +x c2_server_linux.py
./c2_server_linux.py
c2_server_linux.py is structurally identical to c2_server.py. Both define the same C2Handler class with server_version = "Apache/4.6.2" and sys_version = "(CentOS)" to masquerade as an Apache web server. The Linux variant includes the shebang line #!/usr/bin/env python3 for direct execution.

Sources: 
c2_server_linux.py
#1
 
c2_server_linux.py
#84-86
 
c2_server_linux.py
#484-492

Directory Auto-Creation
On startup, both servers check for and create the incoming/ and outgoing/ staging directories if they do not exist:

if not path.isdir(INCOMING):
    mkdir(INCOMING)
if not path.isdir(OUTGOING):
    mkdir(OUTGOING)
Sources: 
c2_server.py
#473-479
 
c2_server_linux.py
#476-482

Deploying Clients
Client Identity Token
Each client constructs a unique identity string at startup, encrypts it, and uses it for all subsequent polling requests. The format is username@hostname@epoch_time.

Client
Identity Construction
win_client.py	getenv("USERNAME") + "@" + getenv("COMPUTERNAME") + "@" + str(time())
linux_client_headless.py	getenv("LOGNAME") + "@" + uname().nodename + "@" + str(time())
linux_client_gui.py	Same as headless
The identity is encrypted once via cipher.encrypt(client.encode()).decode() and stored in encryptedClient for the lifetime of the process.

Sources: 
win_client.py
#99-103
 
linux_client_headless.py
#82-85

Client Polling Loop
All clients share the same polling architecture: an infinite while True loop that issues HTTP GET requests to CMD_REQUEST with the encrypted identity appended.





















Sources: 
win_client.py
#110-148
 
linux_client_headless.py
#92-127

Windows Client
python win_client.py
win_client.py uses freeze_support() from multiprocessing to support PyInstaller-built executables. The if __name__ == "__main__": guard prevents background Process calls from re-executing the main code.

Sources: 
win_client.py
#57-59

Linux GUI Client
python3 linux_client_gui.py
Requires X11/Wayland and GUI libraries (python3-tk, scrot or grim for screenshots).

Sources: 
README.md
#482-495

Linux Headless Client
python3 linux_client_headless.py
Minimal dependencies — no GUI libraries required. Does not support keylogging, screenshots, or display manipulation.

Sources: 
README.md
#497-512
 
linux_client_headless.py
#1-7

Multi-Client Launcher (start6.sh)
The miscs/start6.sh script launches multiple client instances under different Linux user accounts simultaneously:

#!/bin/bash
users=("davoodya" "korosh" "daria" "aria")
for user in "${users[@]}"
do
    sudo -u "$user" python3 ./c2_client.py &
done
Each client runs as a background process under a different user via sudo -u, producing distinct identity tokens (LOGNAME@hostname@epoch). This is useful for testing multi-session management.

Sources: 
miscs/start6.sh
#1-15

End-to-End Deployment Diagram
Sources: 
c2_server.py
#91-121
 
c2_server.py
#300-308
 
c2_server.py
#363-374
 
win_client.py
#110-154

Configuration Checklist
The following table summarizes the minimum configuration changes required before deployment:

Step
File
Constant
Action
1	settings.py	KEY	Change to a unique secret ≤32 characters
2	settings.py	ZIP_PASSWORD	Change to a unique bytes password
3	settings.py	C2_SERVER	Set to the server's reachable IP/hostname
4	settings.py	PORT	Change if 12921 conflicts or for evasion
5	settings.py	BIND_ADDR	Set to specific interface IP or leave "" for all
6	settings.py	INPUT_TIMEOUT	Set to 225 if hosting on Azure/AWS
7	settings.py	PROXY	Configure Tor/SOCKS proxy dict if needed
8	Firewall	—	Open PORT TCP inbound on the server host
Key consistency: KEY, PORT, C2_SERVER, and all HTTP route constants must be identical across server and all client deployments. If any differ, cipher.decrypt will raise InvalidToken.

Sources: 
settings.py
#3-79
 
encryption.py
#6-16
 
README.md
#688-696

Cloud Hosting (Keep-Alive)
Cloud providers (Azure, AWS) terminate idle HTTP connections after ~4 minutes. The server uses inputimeout to handle this:

command = inputimeout(
    f"({clientIp}){clientAccount}@{clientHostname}:{cwd}$ ",
    timeout=INPUT_TIMEOUT
)
When INPUT_TIMEOUT seconds elapse without operator input, a TimeoutOccurred exception fires and the server automatically sends KEEP_ALIVE_CMD (default: "whoami") to keep the session alive.

Set INPUT_TIMEOUT = None to disable this behavior for local/LAN deployments.

Sources: 
c2_server.py
#126-135
 
settings.py
#47-60

Deployment Helper Scripts (miscs/)
cp_files.sh — File Deployment Copy
Copies all Python source files from a VMware shared folder to the current directory, converts line endings for Linux clients (which have shebangs), and sets ownership:

cp /mnt/hgfs/H-Files/Repo/C2_py/[c,e,l,s]*.py .
dos2unix l*.py
chown daya:daya *.py
The glob [c,e,l,s]*.py matches c2_server*.py, encryption.py, linux_client_*.py, and settings.py. The dos2unix call ensures Linux client scripts with #!/usr/bin/env python3 shebangs work correctly.

Sources: 
miscs/cp_files.sh
#1-8

sync_files.py / sync.bat — File Synchronization
sync_files.py provides a sync_directories(src_dir, dst_dir) function that walks a source directory tree and copies any file that is newer (by mtime) or missing in the destination:

def sync_directories(src_dir, dst_dir):
    for root, _, files in os.walk(src_dir):
        for file in files:
            if not dst_file.exists() or os.path.getmtime(src_file) > os.path.getmtime(dst_file):
                shutil.copy2(src_file, dst_file)
The default configuration syncs from "/" to "H:\Repo\C2_py\outcoming". The companion sync.bat is a one-line Windows batch wrapper:

@echo off
python H:\Repo\C2_py\sync_files.py
Sources: 
miscs/sync_files.py
#1-49
 
miscs/sync.bat
#1-2

start6.sh — Multi-User Client Launcher
Launches client processes under four different Linux user accounts (davoodya, korosh, daria, aria) as background processes. Each sudo -u "$user" python3 ./c2_client.py & invocation produces a distinct identity token, enabling multi-session testing.

Sources: 
miscs/start6.sh
#1-15

Helper Scripts and File Relationships

































Sources: 
miscs/cp_files.sh
#1-8
 
miscs/start6.sh
#1-15
 
miscs/sync_files.py
#1-49
 
miscs/sync.bat
#1-2
 
c2_server.py
#473-479

Agent Audit Report (0-PI-AGENT-SUGGESTION-AUDIT.md)
The repository includes a comprehensive code audit in 0-PI-AGENT-SUGGESTION-AUDIT.md. Key findings relevant to deployment:

Critical Deployment Warnings
Severity
Issue
Location
Mitigation
🔴 Critical	Hardcoded KEY and ZIP_PASSWORD	settings.py:7,29	Must change before deployment
🔴 Critical	shell=True in subprocess.run	All client files	Expected for C2; restrict network access
🟡 Medium	Global state (activeClient, pwnedDict, cwd)	c2_server.py:454-471	Thread safety concern in multi-session
🟡 Medium	No path traversal validation on file operations	c2_server.py:347	Add pathlib.Path.resolve() checks
🟢 Low	Debug prints in headless client	linux_client_headless.py:98	Remove before production
Sources: 
0-PI-AGENT-SUGGESTION-AUDIT.md
#86-198

Dependency Risk Assessment
Package
Risk Level
Notes
cryptography	✅ Trusted	Well-maintained, AES-256
requests	✅ Trusted	Standard HTTP library
pyzipper	✅ Trusted	AES ZIP support
pynput	⚠️ Security tool	Keylogging capability — may trigger AV
rotate-screen	⚠️ Windows-specific	Niche package
Sources: 
0-PI-AGENT-SUGGESTION-AUDIT.md
#204-211

Prebuilt Binaries
The BuildVersions/Version 1.0.0/ directory contains PyInstaller-compiled executables for immediate deployment without a Python runtime:

Platform
Binary
Notes
Linux	c2_server_linux(localhost)	Server, standard build
Linux	c2_server_linux - (upx-localhost)	Server, UPX-compressed
Linux	linux_client_gui(localhost)	GUI client, standard
Linux	linux_client_gui - (upx-localhost)	GUI client, UPX-compressed
Linux	linux_client_headless(localhost)	Headless client, standard
Linux	linux_client_headless - (upx-localhost)	Headless client, UPX-compressed
Windows	win_client(localhost-noprint-simple).exe	No console output, standard
Windows	win_client(localhost-noprint-upx).exe	No console output, UPX-compressed
Windows	win_client(localhost-print-upx).exe	With console output, UPX-compressed
All prebuilt binaries are configured with C2_SERVER = "localhost". To target a remote server, rebuild from source after editing settings.py.

The win_client.spec PyInstaller spec file configures the Windows build with console=False (no visible window) and upx=True:

exe = EXE(
    pyz, a.scripts, [],
    name='win_client',
    console=False,
    upx=True,
    ...
)
Sources: 
win_client.spec
#1-44
 
README.md
#538-550
 
README.md
#563-617

Building from Source
# Windows client (stealth, no console)
pyinstaller --onefile --noconsole --name win_client win_client.py
 
# Using the provided spec file
pyinstaller win_client.spec
 
# Linux server
pyinstaller --onefile c2_server_linux.py
 
# Linux headless client with UPX
pyinstaller --onefile --upx-dir=/usr/bin/upx linux_client_headless.py
Sources: 
README.md
#563-607

Troubleshooting Quick Reference
Problem
Cause
Solution
Client can't connect	Firewall blocking PORT	ufw allow 12921/tcp or netsh advfirewall rule
InvalidToken on decrypt	Mismatched KEY	Ensure settings.py KEY is identical on server and client
ModuleNotFoundError	Missing dependency	pip install -r requirements.txt --force-reinstall
AV flags .exe	Heuristic detection of pynput/subprocess	Add AV exclusion or rebuild with PyArmor
Session drops on cloud	Idle HTTP timeout	Set INPUT_TIMEOUT = 225 in settings.py
Keylogger not capturing	Insufficient privileges	Run client as root/Administrator
Screenshot fails on Linux	Missing scrot/grim	apt install python3-tk scrot
Sources: 
README.md
#668-761