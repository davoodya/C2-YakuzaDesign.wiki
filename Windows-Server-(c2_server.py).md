This page provides a detailed technical walkthrough of c2_server.py, the Windows-oriented C2 server component of the Yakuza framework. It covers the HTTP server architecture, request handler class, global state management, HTTP route dispatching, and the encrypted communication protocol between server and clients.

Module-Level Imports and Dependencies
c2_server.py relies on both standard library modules and third-party packages, plus two internal modules (encryption and settings).

Import
Source
Purpose
BaseHTTPRequestHandler, ThreadingHTTPServer	http.server	HTTP server infrastructure
path, mkdir, listdir, system	os	Filesystem operations and shell spawning
platform_system	platform.system	OS detection for shell selection
unquote_plus	urllib.parse	URL-decode POST data
datetime	datetime	Timestamping log entries
Fore	colorama	Colored terminal output
inputimeout, TimeoutOccurred	inputimeout	Timed input for keep-alive
AESZipFile, ZIP_LZMA, WZ_AES	pyzipper	AES-encrypted ZIP operations
cipher	encryption	Fernet encrypt/decrypt object
CMD_REQUEST, CWD_RESPONSE, FILE_REQUEST, RESPONSE, RESPONSE_KEY, INPUT_TIMEOUT, KEEP_ALIVE_CMD, BIND_ADDR, PORT, FILE_SEND, INCOMING, OUTGOING, ZIP_PASSWORD, SHELL_WINDOWS, SHELL_LINUX, SHELL, LOG	settings	All configurable constants
Sources: 
c2_server.py
#8-22
 
settings.py
#1-79
 
encryption.py
#1-16

Global State Variables
Five module-level global variables track the server's runtime state. They are declared at module scope and mutated via global statements inside C2Handler.do_GET and get_new_client.

Variable
Type
Initial Value
Purpose
activeClient	int	1	The pwnedId key of the currently active session
clientAccount	str	""	Account name extracted from the active client's identity token
clientHostname	str	""	Hostname extracted from the active client's identity token
pwnedId	int	0	Auto-incrementing counter assigned to each new client
pwnedDict	dict	{}	Maps pwnedId → "account@hostname@epoch" for all registered clients
cwd	str	"~"	Current working directory of the active client, updated via CWD_RESPONSE POSTs
Sources: 
c2_server.py
#454-471

Global State Relationship Diagram

















Sources: 
c2_server.py
#454-471
 
c2_server.py
#25-73

Server Bootstrap Sequence
After global state initialization, the module-level code performs three setup steps before entering the main loop:

Directory creation — Creates INCOMING and OUTGOING directories if they do not exist (
c2_server.py
#474-479
).
Server instantiation — Creates a ThreadingHTTPServer bound to (BIND_ADDR, PORT) with C2Handler as the request handler (
c2_server.py
#483
). BIND_ADDR defaults to "" (all interfaces) and PORT defaults to 12921 (
settings.py
#4
 
settings.py
#45
).
Main loop — Calls server.serve_forever() inside a try/except KeyboardInterrupt block. On Ctrl+C, the server calls server.shutdown() and exits (
c2_server.py
#488-493
).
ThreadingHTTPServer spawns a new thread for each incoming HTTP request, allowing the server to handle multiple client connections concurrently while the operator interacts with the active session prompt.

Sources: 
c2_server.py
#473-493
 
settings.py
#4
 
settings.py
#43-45

C2Handler Class
C2Handler extends BaseHTTPRequestHandler and overrides four methods: do_GET, do_POST, do_PUT, and log_request. It also provides two helper methods: http_response and handle_post_data.


















Sources: 
c2_server.py
#76-83
 
c2_server.py
#85-451

Server Masquerading
The handler sets server_version = "Apache/4.6.2" and sys_version = "(CentOS)" to make the HTTP Server response header appear as an Apache server on CentOS, disguising the C2 infrastructure.

Sources: 
c2_server.py
#82-83

log_request Override
The default BaseHTTPRequestHandler.log_request writes to stderr. C2Handler overrides it to return immediately, suppressing all per-request log output to the console.

Sources: 
c2_server.py
#447-451

http_response Helper
A thin wrapper that calls self.send_response(code) followed by self.end_headers(). Used throughout all handlers to send HTTP status codes back to clients.

Sources: 
c2_server.py
#441-445

HTTP Route Map
All communication between clients and the server uses obfuscated HTTP paths designed to resemble a bookstore web application. The routes are defined as constants in settings.py.

HTTP Method
Route Constant
Default Value
Purpose
GET	CMD_REQUEST	/book?isbn=	Client polls for commands; identity token appended
GET	FILE_REQUEST	/author?name=	Client requests a file download; encrypted filepath appended
POST	RESPONSE	/inventory	Client sends command output (stdout)
POST	CWD_RESPONSE	/title	Client sends current working directory
PUT	FILE_SEND	/reviews	Client uploads a file; encrypted filename in URL path
Sources: 
settings.py
#9-22

Request Routing Flowchart
























Sources: 
c2_server.py
#85-412
 
settings.py
#9-22

do_GET Handler — Detailed Walkthrough
The do_GET method is the most complex handler, responsible for both command polling and file serving. It branches on self.path.

Branch 1: Command Polling (CMD_REQUEST)
When self.path starts with CMD_REQUEST (/book?isbn=):

Extract & decrypt identity — The encrypted client identity token is split from the URL path and decrypted using cipher.decrypt() (
c2_server.py
#92-96
).
Parse client info — The decrypted string "account@hostname@epoch" is split to extract clientAccount and clientHostname. The client IP is obtained from self.client_address[0] (
c2_server.py
#99-105
).
New client registration — If the client identity is not in pwnedDict.values(), the server responds with HTTP 404 (to signal "registered but not active"), increments pwnedId, adds the client to pwnedDict, prints a "Pwned" message, and appends a timestamped entry to the LOG file (pwned.log) (
c2_server.py
#108-121
).
Active client prompt — If the client matches pwnedDict[activeClient], the operator is prompted for a command. If INPUT_TIMEOUT is set (for Azure hosting), inputimeout is used; on timeout, KEEP_ALIVE_CMD ("whoami") is sent automatically (
c2_server.py
#124-140
).
Server commands — Commands starting with "server " are handled locally (see 
Operator Console section
 below) and the client receives HTTP 204 (
c2_server.py
#142-295
).
Client commands — All other commands are encrypted with cipher.encrypt() and written to self.wfile with HTTP 200. On OSError, the server calls get_new_client(). After sending "client kill", the server also calls get_new_client() (
c2_server.py
#300-326
).
Inactive client — If the client is in pwnedDict but is not the active session, the server responds with HTTP 404, causing the client to sleep and retry (
c2_server.py
#328-331
).
Sources: 
c2_server.py
#85-331

Branch 2: File Download (FILE_REQUEST)
When self.path starts with FILE_REQUEST (/author?name=):

The encrypted filepath is extracted and decrypted (
c2_server.py
#337-340
).
The file is read from disk, encrypted with cipher.encrypt(), and streamed back with HTTP 200 (
c2_server.py
#347-349
).
On OSError, HTTP 404 is returned (
c2_server.py
#353-355
).
Sources: 
c2_server.py
#335-355

Branch 3: Unrecognized Path
Any GET request to an unrecognized path triggers a security warning printed to the operator console (
c2_server.py
#357-361
).

Sources: 
c2_server.py
#357-361

do_POST Handler
The do_POST method handles two routes:

Path
Action
RESPONSE (/inventory)	Calls handle_post_data() and prints the decrypted command output to the operator console (
c2_server.py
#367-369
)
CWD_RESPONSE (/title)	Calls handle_post_data() and assigns the result to the global cwd variable (
c2_server.py
#372-374
)
Unrecognized POST paths trigger a security warning (
c2_server.py
#377-381
).

Sources: 
c2_server.py
#363-381

handle_post_data Helper
This method processes all incoming POST data through a consistent pipeline:

Sends HTTP 200 response (
c2_server.py
#418
)
Reads Content-Length bytes from self.rfile (
c2_server.py
#421-424
)
Decodes the raw bytes to string (
c2_server.py
#427
)
Strips the RESPONSE_KEY= prefix (i.e., "index=") (
c2_server.py
#430
)
URL-decodes with unquote_plus() to translate + to spaces (
c2_server.py
#433
)
Decrypts via cipher.decrypt() and returns the plaintext string (
c2_server.py
#436
)
Sources: 
c2_server.py
#414-439

do_PUT Handler
The do_PUT method handles file uploads from clients:

Matches paths starting with FILE_SEND + "/" (/reviews/) (
c2_server.py
#386
)
Extracts and decrypts the filename from the URL path (
c2_server.py
#390-393
)
Constructs the destination path as INCOMING/filename (
c2_server.py
#396
)
Reads Content-Length bytes, decrypts them, and writes to disk (
c2_server.py
#400-405
)
Unrecognized PUT paths trigger a security warning (
c2_server.py
#409-412
).

Sources: 
c2_server.py
#383-412

Client-Server Communication Lifecycle
The following diagram shows the complete request-response lifecycle for a single command execution cycle between the client (win_client.py) and the server (c2_server.py).

Sources: 
c2_server.py
#85-331
 
c2_server.py
#363-381
 
win_client.py
#110-174
 
win_client.py
#41-54

File Transfer Flows
Download (Server → Client)
Sources: 
c2_server.py
#335-355
 
win_client.py
#207-243

Upload (Client → Server)
Sources: 
c2_server.py
#383-407
 
win_client.py
#248-279

Server Command Dispatch
When the operator enters a command starting with "server ", it is handled locally without being forwarded to the client. The client receives HTTP 204 (No Content) and immediately re-polls.

Command
Handler Logic
Lines
server show clients	Iterates pwnedDict, prints all sessions, highlights activeClient	
c2_server.py
#144-155
server control PWNED_ID	Validates the ID exists in pwnedDict, sets activeClient	
c2_server.py
#158-170
server zip FILENAME	Creates AES-encrypted ZIP in OUTGOING/ using pyzipper with ZIP_PASSWORD	
c2_server.py
#172-193
server unzip FILENAME	Extracts AES-encrypted ZIP from INCOMING/ using ZIP_PASSWORD	
c2_server.py
#197-215
server list [DIRECTORY]	Calls os.listdir() on the specified (or current) directory	
c2_server.py
#218-228
server shell	Detects OS via platform_system(), spawns SHELL_WINDOWS, SHELL_LINUX, or SHELL	
c2_server.py
#236-255
server exit	Prints shutdown message, calls server.shutdown()	
c2_server.py
#230-234
server help	Prints full help text for both client and server commands	
c2_server.py
#257-292
Sources: 
c2_server.py
#142-295

get_new_client Function
get_new_client() is called when the active session is lost (e.g., OSError during command send) or when the operator issues client kill. It manages session recovery.













Key behaviors:

Resets cwd to "~" at entry (
c2_server.py
#35
)
When only one client remains (the lost one), all state is reinitialized (
c2_server.py
#38-44
)
When multiple clients exist, the operator selects a new active session from the remaining entries; the old active session is deleted from pwnedDict (
c2_server.py
#49-73
)
Sources: 
c2_server.py
#25-73

Encryption Pipeline
All data exchanged between server and client passes through the cipher object, a Fernet instance created in encryption.py. The key is padded to 32 characters by pad_key(), then base64-encoded.

Direction
Encryption Point
Decryption Point
Command (server → client)	cipher.encrypt(command.encode()) in do_GET (
c2_server.py
#308
)	cipher.decrypt(response.content) in client (
win_client.py
#148
)
Command output (client → server)	cipher.encrypt(message.encode()) in post_to_server (
win_client.py
#46
)	cipher.decrypt(clientData.encode()) in handle_post_data (
c2_server.py
#436
)
Client identity (client → server)	cipher.encrypt(client.encode()) at client startup (
win_client.py
#103
)	cipher.decrypt(client.encode()) in do_GET (
c2_server.py
#96
)
File download (server → client)	cipher.encrypt(fileHandle.read()) in do_GET (
c2_server.py
#349
)	cipher.decrypt(response.content) in client (
win_client.py
#231
)
File upload (client → server)	cipher.encrypt(fileHandle.read()) in client (
win_client.py
#266
)	cipher.decrypt(self.rfile.read(fileLength)) in do_PUT (
c2_server.py
#404
)
Sources: 
c2_server.py
#96
 
c2_server.py
#308
 
c2_server.py
#349
 
c2_server.py
#404
 
c2_server.py
#436
 
encryption.py
#1-16
 
win_client.py
#46
 
win_client.py
#103
 
win_client.py
#148

HTTP Status Code Semantics
The server uses HTTP status codes as a signaling mechanism beyond their standard meanings:

Code
Meaning in Yakuza C2
Where Used
200	Success — response body contains encrypted data	Command response, file transfers
204	Server-side command executed — client should re-poll immediately with no sleep	After server * commands (
c2_server.py
#295
)
404	Client registered but not active, or new registration — client should sleep and retry	New client registration (
c2_server.py
#110
), inactive client (
c2_server.py
#331
), file not found (
c2_server.py
#355
)
On the client side, receiving a 404 triggers raise exceptions.RequestException, which causes a sleep(delay) before the next poll (
win_client.py
#120-127
). Receiving a 204 causes an immediate continue with no sleep (
win_client.py
#142-145
).

Sources: 
c2_server.py
#110
 
c2_server.py
#295
 
c2_server.py
#305
 
c2_server.py
#331
 
win_client.py
#120-145

Keep-Alive Mechanism
When INPUT_TIMEOUT is set (e.g., 225 seconds for Azure deployments), the server uses inputimeout instead of standard input(). If the operator does not type a command within the timeout, a TimeoutOccurred exception is caught and KEEP_ALIVE_CMD (default: "whoami") is automatically sent to the client. This prevents cloud load balancers from killing idle HTTP connections.

# From c2_server.py lines 127-135
command = inputimeout(
    f"({clientIp}){clientAccount}@{clientHostname}:{cwd}$ ",
    timeout=INPUT_TIMEOUT
)
# On timeout:
command = KEEP_ALIVE_CMD  # "whoami"
When INPUT_TIMEOUT is None (the default), standard blocking input() is used instead (
c2_server.py
#137-140
).

Sources: 
c2_server.py
#126-140
 
settings.py
#47-49
 
settings.py
#60

Directory Structure at Runtime
C2 Server Working Directory
├── c2_server.py          # Main server script
├── encryption.py         # cipher object
├── settings.py           # Configuration constants
├── pwned.log             # LOG — audit trail of compromised clients
├── incoming/             # INCOMING — files uploaded by clients (do_PUT)
│   └── (uploaded files)
└── outgoing/             # OUTGOING — files staged for client download
    └── (staged files)
The incoming/ and outgoing/ directories are auto-created at server startup if they do not exist (
c2_server.py
#474-479
). The pwned.log file is appended to each time a new client registers (
c2_server.py
#120-121
).

Sources: 
c2_server.py
#474-479
 
c2_server.py
#120-121
 
settings.py
#51-54
 
settings.py
#66

Architecture Summary Diagram


























Sources: 
c2_server.py
#1-493
 
encryption.py
#1-16
 
settings.py
#1-79