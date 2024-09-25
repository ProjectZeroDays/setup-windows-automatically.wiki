## My Personal Settings For Windows 10/11 & Kali Linux WSL

This wiki details the installation, usage, further development, and security information for the various tools included in this automated toolkit. 

**Table of Contents:**

* **Penetration Testing Tools**
    * [VirtualBox](#virtualbox)
        * [Downloads](#virtualbox-downloads)
        * [Latest Updates](#virtualbox-latest-updates)
        * [Nightly/Beta Releases](#virtualbox-nightly-beta)
    * [TeamViewer](#teamviewer)
        * [Downloads](#teamviewer-downloads)
        * [Latest Updates](#teamviewer-latest-updates)
        * [Nightly/Beta Releases](#teamviewer-nightly-beta)
    * [AnyDesk](#anydesk)
        * [Downloads](#anydesk-downloads)
        * [Latest Updates](#anydesk-latest-updates)
        * [Nightly/Beta Releases](#anydesk-nightly-beta)
    * [VLC](#vlc)
        * [Downloads](#vlc-downloads)
        * [Latest Updates](#vlc-latest-updates)
        * [Nightly/Beta Releases](#vlc-nightly-beta)
    * [Wget](#wget)
        * [Downloads](#wget-downloads)
        * [Latest Updates](#wget-latest-updates)
        * [Nightly/Beta Releases](#wget-nightly-beta)
    * [Curl](#curl)
        * [Downloads](#curl-downloads)
        * [Latest Updates](#curl-latest-updates)
        * [Nightly/Beta Releases](#curl-nightly-beta)
    * [Git](#git)
        * [Downloads](#git-downloads)
        * [Latest Updates](#git-latest-updates)
        * [Nightly/Beta Releases](#git-nightly-beta)
    * [Nmap](#nmap)
        * [Downloads](#nmap-downloads)
        * [Latest Updates](#nmap-latest-updates)
        * [Nightly/Beta Releases](#nmap-nightly-beta)
    * [Zenmap](#zenmap)
        * [Downloads](#zenmap-downloads)
        * [Latest Updates](#zenmap-latest-updates)
        * [Nightly/Beta Releases](#zenmap-nightly-beta)
    * [Ncat](#ncat)
        * [Downloads](#ncat-downloads)
        * [Latest Updates](#ncat-latest-updates)
        * [Nightly/Beta Releases](#ncat-nightly-beta)
    * [Hashcat](#hashcat)
        * [Downloads](#hashcat-downloads)
        * [Latest Updates](#hashcat-latest-updates)
        * [Nightly/Beta Releases](#hashcat-nightly-beta)
    * [Wifite3](#wifite3)
        * [Downloads](#wifite3-downloads)
        * [Latest Updates](#wifite3-latest-updates)
        * [Nightly/Beta Releases](#wifite3-nightly-beta)
    * [Metasploit Framework](#metasploit-framework)
        * [Downloads](#metasploit-framework-downloads)
        * [Latest Updates](#metasploit-framework-latest-updates)
        * [Nightly/Beta Releases](#metasploit-framework-nightly-beta)
    * [Armitage](#armitage)
        * [Downloads](#armitage-downloads)
        * [Latest Updates](#armitage-latest-updates)
        * [Nightly/Beta Releases](#armitage-nightly-beta)
    * [FileZilla](#filezilla)
        * [Downloads](#filezilla-downloads)
        * [Latest Updates](#filezilla-latest-updates)
        * [Nightly/Beta Releases](#filezilla-nightly-beta)
    * [OpenVPN](#openvpn)
        * [Downloads](#openvpn-downloads)
        * [Latest Updates](#openvpn-latest-updates)
        * [Nightly/Beta Releases](#openvpn-nightly-beta)
    * [Kali Linux](#kali-linux)
* **AI Tools**
    - [Gemini](#gemini)
    - [CoPilot](#copilot)
    - [ChatGPT](#chatgpt) 
    - [Claude](#claude) 
    - [Piece OS AI Browser Extension](#pieces-os-ai-browser-extension)
    - [EXA Search AI Browser Extension](#exa-search-ai-browser-extension)
* **General Information & Security**
    - [Bug Reporting](#bug-reporting)
    - [Vulnerability Disclosure](#vulnerability-disclosure)
    - [Security Disclosures](#security-disclosures)


**Penetration Testing Tools**

### VirtualBox

**Website:** [https://www.virtualbox.org/](https://www.virtualbox.org/)

**Downloads:** [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

**Manual:** [https://www.virtualbox.org/manual/](https://www.virtualbox.org/manual/)

**Contact:** [https://www.virtualbox.org/wiki/Contact](https://www.virtualbox.org/wiki/Contact)

**Description:** Oracle VM VirtualBox is a powerful x86 and AMD64/Intel64 virtualization software that allows users to run guest operating systems in a virtualized environment. It is widely used for penetration testing, system administration, and software development.

**Usage:**

1. Launch VirtualBox.
2. Click on the "New" button to create a new virtual machine.
3. Choose the guest operating system you want to install.
4. Follow the on-screen instructions to configure the virtual machine's settings.
5. Start the virtual machine and install the guest operating system.

**Installation:**

1. Download the VirtualBox installer from the official website.
2. Run the installer and follow the on-screen instructions.

**Further Development:**

* VirtualBox is an open-source project and contributions are welcome. 
* You can find the source code on [https://github.com/oracle/virtualbox](https://github.com/oracle/virtualbox)
* Contribute through bug fixes, new features, or documentation improvements.

**Vulnerability Disclosure:**

* To report a vulnerability in VirtualBox, follow the instructions provided at: [https://www.virtualbox.org/wiki/Vulnerability_Disclosure](https://www.virtualbox.org/wiki/Vulnerability_Disclosure).
* Be sure to include detailed information about the vulnerability and how it can be exploited.

**Security:**

* VirtualBox has a robust security model that includes features such as:
    * Virtualization-based security (VBS)
    * Hypervisor-protected code integrity (HVCI)
    * Memory protection keys (MPKs)

**Additional Information:**

* **Extension Pack:** VirtualBox Extension Pack is a separate package that provides additional features, such as USB 3.0 support, Remote Desktop Protocol (RDP) access to guest VMs, and more. You can download and install the Extension Pack from within the VirtualBox interface.

**Downloads:**

* **Latest Version:** [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)
* **Nightly/Beta Releases:** [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

### TeamViewer

**Website:** [https://www.teamviewer.com/](https://www.teamviewer.com/)

**Downloads:** [https://www.teamviewer.com/en/download/](https://www.teamviewer.com/en/download/)

**Manual:** [https://community.teamviewer.com/](https://community.teamviewer.com/)

**Contact:** [https://www.teamviewer.com/en/company/contact/](https://www.teamviewer.com/en/company/contact/)

**Description:** TeamViewer is a remote control and desktop sharing application that allows users to access and control remote computers over the internet. It is widely used for remote support, collaboration, and penetration testing.

**Usage:**

1. Launch TeamViewer.
2. Enter the ID and password of the remote computer you want to access.
3. Click on the "Connect" button.
4. You will be able to control the remote computer as if you were sitting in front of it.

**Installation:**

1. Download the TeamViewer installer from the official website.
2. Run the installer and follow the on-screen instructions.

**Further Development:**

* TeamViewer is a proprietary application and contributions are not currently supported. 

**Vulnerability Disclosure:**

* To report a vulnerability in TeamViewer, visit [https://www.teamviewer.com/en/company/security/](https://www.teamviewer.com/en/company/security/) and follow the instructions.

**Security:**

* TeamViewer uses end-to-end encryption to secure communication between the client and the remote computer.
* It also offers features such as:
    * Two-factor authentication
    * Session recording
    * Remote device management

**Additional Information:**

* TeamViewer can be used for both remote support and collaboration.
* It also offers a mobile app that allows you to access and control remote computers from your smartphone or tablet.

**Downloads:**

* **Latest Version:** [https://www.teamviewer.com/en/download/](https://www.teamviewer.com/en/download/)
* **Nightly/Beta Releases:** Not available.

### AnyDesk

**Website:** [https://anydesk.com/](https://anydesk.com/)

**Downloads:** [https://anydesk.com/en/downloads](https://anydesk.com/en/downloads)

**Manual:** [https://anydesk.com/en/help](https://anydesk.com/en/help)

**Contact:** [https://anydesk.com/en/contact](https://anydesk.com/en/contact)

**Description:** AnyDesk is a remote desktop software that allows users to access and control other computers remotely. It is known for its high performance, ease of use, and cross-platform compatibility.

**Usage:**

1. Download and install AnyDesk on both the host and the client computers.
2.  On the host computer, launch AnyDesk and note the AnyDesk ID. 
3.  On the client computer, launch AnyDesk and enter the AnyDesk ID of the host computer.
4.  Click "Connect" to establish a remote connection.

**Installation:**

1. Download the AnyDesk installer from the official website.
2. Run the installer and follow the on-screen instructions.

**Further Development:**

* AnyDesk is a proprietary software, and contributions are not currently supported.

**Vulnerability Disclosure:**

* To report a vulnerability in AnyDesk, contact their security team through [https://anydesk.com/en/contact](https://anydesk.com/en/contact).

**Security:**

* AnyDesk uses end-to-end encryption to secure communication between the client and the host computer. 
*  It offers features such as:
    *  Two-factor authentication
    *  Session recording
    *  Remote device management

**Additional Information:**

* AnyDesk is available for Windows, macOS, Linux, Android, and iOS.
* It offers a free version for personal use and paid plans for professional use.

**Downloads:**

* **Latest Version:** [https://anydesk.com/en/downloads](https://anydesk.com/en/downloads)
* **Nightly/Beta Releases:** Not available.

### VLC

**Website:** [https://www.videolan.org/](https://www.videolan.org/)

**Downloads:** [https://www.videolan.org/vlc/](https://www.videolan.org/vlc/)

**Manual:** [https://www.videolan.org/vlc/documentation.html](https://www.videolan.org/vlc/documentation.html)

**Contact:** [https://www.videolan.org/contact.html](https://www.videolan.org/contact.html)

**Description:** VLC media player is a powerful, cross-platform multimedia player that can play almost any audio or video format. It is widely used for media playback, streaming, and penetration testing.

**Usage:**

1. Launch VLC media player.
2. Open the media file you want to play.
3. Use the controls to play, pause, rewind, and fast-forward the media.

**Installation:**

1. Download the VLC installer from the official website.
2. Run the installer and follow the on-screen instructions.

**Further Development:**

* VLC is an open-source project and contributions are welcome. 
* You can find the source code on [https://github.com/videolan/vlc](https://github.com/videolan/vlc).
* Contribute through bug fixes, new features, or documentation improvements.

**Vulnerability Disclosure:**

* To report a vulnerability in VLC, visit [https://www.videolan.org/security/](https://www.videolan.org/security/) and follow the instructions.

**Security:**

* VLC is known for its robust security model that includes features such as:
    *  Support for secure communication protocols, such as HTTPS and FTPS.
    *  Robust handling of multimedia files to prevent malicious code execution.

**Additional Information:**

* VLC offers a wide range of features, including:
    *  Support for streaming media from the internet and local networks.
    *  Ability to convert multimedia files to different formats.

**Downloads:**

* **Latest Version:** [https://www.videolan.org/vlc/](https://www.videolan.org/vlc/)
* **Nightly/Beta Releases:** [https://www.videolan.org/vlc/download.html](https://www.videolan.org/vlc/download.html)

### Wget

**Website:** [https://www.gnu.org/software/wget/](https://www.gnu.org/software/wget/www/)

**Downloads:** [https://ftp.gnu.org/gnu/wget/](https://ftp.gnu.org/gnu/wget/)

**Manual:** [https://www.gnu.org/software/wget/manual/wget.html](https://www.gnu.org/software/wget/manual/wget.html)

**Contact:** [https://www.gnu.org/software/wget/](https://www.gnu.org/software/wget/www/)

**Description:** Wget is a free, non-interactive command-line utility for retrieving files from the web. It supports HTTP, HTTPS, FTP, and other protocols and is widely used for automating downloads and penetration testing.

**Usage:**

```bash
wget [options] [URL]
```

**Common Options:**

* `-O <file>`: Save the downloaded file to a specific file.
* `-c`: Resume an interrupted download.
* `-q`:  Quiet mode (suppress output).
* `-nv`: Non-verbose mode (suppress informational output).
* `-r`:  Download recursively (follow links).
* `-p`: Download all dependencies for HTML and other files.
* `-k`: Convert links to local for offline browsing. 

**Example:**

```bash
wget -O my_file.zip https://example.com/my_file.zip 
```

**Installation:**

1. Download the Wget source code from the official website.
2. Extract the archive and run the following commands:

```bash
./configure
make
sudo make install 
```

**Further Development:**

* Wget is an open-source project and contributions are welcome. 
* You can find the source code on [https://github.com/gnuwget/wget](https://github.com/gnuwget/wget).
* Contribute through bug fixes, new features, or documentation improvements.

**Vulnerability Disclosure:**

* To report a vulnerability in Wget, visit the official website: [https://www.gnu.org/software/wget/](https://www.gnu.org/software/wget/www/).

**Security:**

* Wget can be used to download files securely using HTTPS.
* It is important to verify the authenticity of the downloaded files to prevent malicious code execution.

**Additional Information:**

* Wget can be used with scripting languages to automate download processes. 
* It supports various download protocols, including HTTP, HTTPS, FTP, and more.

**Downloads:**

* **Latest Version:** [https://ftp.gnu.org/gnu/wget/](https://ftp.gnu.org/gnu/wget/)
* **Nightly/Beta Releases:** Not available.

### Curl

**Website:** [https://curl.se/](https://curl.se/)

**Downloads:** [https://curl.se/download.html](https://curl.se/download.html)

**Manual:** [https://curl.se/docs/](https://curl.se/docs/)

**Contact:** [https://curl.se/contact.html](https://curl.se/contact.html)

**Description:** Curl is a command-line tool and library for transferring data using various protocols. It supports HTTP, HTTPS, FTP, and more. It's widely used for web development, testing, and penetration testing.

**Usage:**

```bash
curl [options] [URL]
```

**Common Options:**

* `-O <file>`: Save the downloaded file to a specific file.
* `-o <file>`:  Write output to a file. 
* `-s`:  Silent mode (suppress output).
* `-v`:  Verbose mode (show all communication details).
* `-I`:  Perform a HEAD request (only retrieve headers).
* `-L`:  Follow redirects.
* `-X <method>`:  Specify HTTP method (GET, POST, PUT, etc.).
* `-d <data>`: Send data to the server (POST request).
* `-u <username:password>`:  Provide authentication credentials.

**Example:**

```bash
curl -O my_file.zip https://example.com/my_file.zip 
```

**Installation:**

1. Download the Curl source code from the official website.
2. Extract the archive and run the following commands:

```bash
./configure
make
sudo make install
```

**Further Development:**

* Curl is an open-source project and contributions are welcome. 
* You can find the source code on [https://github.com/curl/curl](https://github.com/curl/curl).
* Contribute through bug fixes, new features, or documentation improvements.

**Vulnerability Disclosure:**

* To report a vulnerability in Curl, visit the official website: [https://curl.se/](https://curl.se/).

**Security:**

* Curl can be used to transfer data securely using HTTPS.
* It's important to be aware of potential security vulnerabilities and use Curl appropriately.

**Additional Information:**

* Curl is a very versatile tool with a vast number of options and capabilities. 
*  It's widely used in scripting and automation.

**Downloads:**

* **Latest Version:** [https://curl.se/download.html](https://curl.se/download.html)
* **Nightly/Beta Releases:** [https://curl.se/download.html](https://curl.se/download.html)

### Git

**Website:** [https://git-scm.com/](https://git-scm.com/)

**Downloads:** [https://git-scm.com/downloads](https://git-scm.com/downloads)

**Manual:** [https://git-scm.com/book/en/v2](https://git-scm.com/book/en/v2)

**Contact:** [https://git-scm.com/about](https://git-scm.com/about)

**Description:** Git is a free and open-source distributed version control system designed to handle everything from small to very large projects with speed and efficiency. It is widely used for software development and penetration testing.

**Usage:**

**Basic Commands:**

* **`git clone <URL>`:** Clone a repository from a remote server.
* **`git status`:**  Show the status of the working directory.
* **`git add <file>`:**  Add a file to the staging area.
* **`git commit -m "commit message"`:** Commit changes to the local repository.
* **`git push origin <branch>`:** Push changes to the remote repository.
* **`git pull origin <branch>`:** Pull changes from the remote repository.
* **`git branch`:** List local branches.
* **`git checkout <branch>`:** Switch to a different branch.
* **`git log`:** Show the commit history.

**Installation:**

1. Download the Git installer from the official website.
2. Run the installer and follow the on-screen instructions.

**Further Development:**

* Git is an open-source project and contributions are welcome.
* You can find the source code on [https://github.com/git/git](https://github.com/git/git).
* Contribute through bug fixes, new features, or documentation improvements.

**Vulnerability Disclosure:**

* To report a vulnerability in Git, visit the official website: [https://git-scm.com/](https://git-scm.com/).

**Security:**

* Git is a secure version control system that uses various security measures to protect data. 
*  It's important to use Git securely and to be aware of potential vulnerabilities.

**Additional Information:**

* Git offers a variety of features for managing source code, including:
    *  Branching and merging.
    *  Remote repositories.
    *  Collaboration tools.

**Downloads:**

* **Latest Version:** [https://git-scm.com/downloads](https://git-scm.com/downloads)
* **Nightly/Beta Releases:** Not available.

### Nmap

**Website:** [https://nmap.org/](https://nmap.org/)

**Downloads:** [https://nmap.org/download.html](https://nmap.org/download.html)

**Manual:** [https://nmap.org/book/](https://nmap.org/book/)

**Contact:** [https://nmap.org/contact.html](https://nmap.org/contact.html)

**Description:** Nmap (Network Mapper) is a free and open-source utility for network discovery and security auditing. It is widely used for penetration testing, system administration, and network monitoring.

**Usage:**

```bash
nmap [scan type] [target]
```

**Common Scan Types:**

* **`-sS` (SYN Scan):**  Tells Nmap to perform a SYN stealth scan.
* **`-sU` (UDP Scan):**  Tells Nmap to scan UDP ports.
* **`-sT` (TCP Connect Scan):** Tells Nmap to perform a TCP connect scan.
* **`-p <port list>`:** Specify a list of ports to scan.
* **`-A`:**  Enable all aggressive options (OS detection, version detection, script scanning).
* **`-O`:**  Perform OS detection.
* **`-v`:**  Verbose mode (show more details).
* **`-oN <output file>`:** Save the output to a file in normal format.
* **`-oX <output file>`:** Save the output to a file in XML format.

**Examples:**

```bash
# Scan all ports on a target host
nmap -sS -A -v -oN results.txt 192.168.1.100 

# Scan ports 80 and 443 on a target host
nmap -sS -p 80,443 -oN results.txt 192.168.1.100

# Perform an OS detection scan
nmap -O -v -oN results.txt 192.168.1.100 
```

**Installation:**

1. Download the Nmap installer from the official website.
2. Run the installer and follow the on-screen instructions.

**Further Development:**

* Nmap is an open-source project and contributions are welcome. 
* You can find the source code on [https://github.com/nmap/nmap](https://github.com/nmap/nmap).
* Contribute through bug fixes, new features, or documentation improvements.

**Vulnerability Disclosure:**

* To report a vulnerability in Nmap, visit the official website: [https://nmap.org/](https://nmap.org/).

**Security:**

* Nmap is a powerful tool that can be used for both ethical and malicious purposes. 
* It's important to use it responsibly and ethically.

**Additional Information:**

* Nmap offers many features for network discovery, including:
    *  Port scanning.
    *  Host discovery.
    *  OS detection.
    *  Service detection.
    *  Version detection.
    *  Script scanning.

**Downloads:**

* **Latest Version:** [https://nmap.org/download.html](https://nmap.org/download.html)
* **Nightly/Beta Releases:** Not available.

### Zenmap

**Website:** [https://nmap.org/](https://nmap.org/)

**Downloads:** [https://nmap.org/download.html](https://nmap.org/download.html)

**Manual:** [https://nmap.org/book/](https://nmap.org/book/)

**Contact:** [https://nmap.org/contact.html](https://nmap.org/contact.html)

**Description:** Zenmap is the official graphical user interface for Nmap. It provides a user-friendly way to perform network scans, analyze results, and manage Nmap scans.

**Usage:**

1. Launch Zenmap.
2.  Click on the "New Scan" button to create a new scan.
3.  Configure the scan options, such as target host, port range, scan type, and more.
4.  Click "Scan" to start the scan.

**Installation:**

* Zenmap is usually installed along with Nmap. You can download and install Nmap from the official website.

**Further Development:**

* Zenmap is an open-source project and contributions are welcome. 
* You can find the source code on [https://github.com/nmap/zenmap](https://github.com/nmap/zenmap).
* Contribute through bug fixes, new features, or documentation improvements.

**Vulnerability Disclosure:**

* To report a vulnerability in Zenmap, visit the official website: [https://nmap.org/](https://nmap.org/).

**Security:**

* Zenmap is a graphical interface for Nmap. It's important to use Nmap and Zenmap responsibly and ethically.

**Additional Information:**

* Zenmap offers features like:
    *  Visual representation of scan results.
    *  Export of scan results to various formats.
    *  Management of Nmap scripts.

**Downloads:**

* **Latest Version:** [https://nmap.org/download.html](https://nmap.org/download.html)
* **Nightly/Beta Releases:** Not available.

### Ncat

**Website:** [https://nmap.org/](https://nmap.org/)

**Downloads:** [https://nmap.org/download.html](https://nmap.org/download.html)

**Manual:** [https://nmap.org/book/](https://nmap.org/book/)

**Contact:** [https://nmap.org/contact.html](https://nmap.org/contact.html)

**Description:** Ncat (netcat) is a network utility for reading and writing data across network connections. It's used for establishing connections, listening on ports, transferring data, and more. It's widely used in penetration testing, system administration, and network troubleshooting.

**Usage:**

```bash
ncat [options] [host] [port]
```

**Common Options:**

* `-l`:  Listen on a port (server mode).
* `-v`: Verbose mode (show more details).
* `-u`:  Use UDP protocol.
* `-p <port>`:  Specify the port to listen on or connect to.
* `-c <command>`:  Execute a command after establishing a connection.

**Examples:**

```bash
#  Listen on port 80
ncat -l -v -p 80

# Connect to a remote host on port 22
ncat -v 192.168.1.100 22

# Connect to a remote host and run the 'ls' command
ncat 192.168.1.100 22 -c "ls"
```

**Installation:**

* Ncat is usually installed along with Nmap. You can download and install Nmap from the official website.

**Further Development:**

* Ncat is an open-source project and contributions are welcome. 
* You can find the source code on [https://github.com/nmap/ncat](https://github.com/nmap/ncat).
* Contribute through bug fixes, new features, or documentation improvements.

**Vulnerability Disclosure:**

* To report a vulnerability in Ncat, visit the official website: [https://nmap.org/](https://nmap.org/).

**Security:**

* Ncat is a powerful tool that can be used for both ethical and malicious purposes. 
* It's important to use it responsibly and ethically.

**Additional Information:**

* Ncat is a multi-purpose utility that supports various network protocols.

**Downloads:**

* **Latest Version:** [https://nmap.org/download.html](https://nmap.org/download.html)
* **Nightly/Beta Releases:** Not available.

### Hashcat

**Website:** [https://hashcat.net/](https://hashcat.net/)

**Downloads:** [https://hashcat.net/hashcat-downloads/](https://hashcat.net/hashcat-downloads/)

**Manual:** [https://hashcat.net/hashcat-manual/](https://hashcat.net/hashcat-manual/)

**Contact:** [https://hashcat.net/about.html](https://hashcat.net/about.html)

**Description:** Hashcat is a password recovery and cracking tool that supports a wide range of hash algorithms and attack modes. It's used to crack passwords stored in hashes, commonly found in security breaches.

**Usage:**

```bash
hashcat [options] [hash file] [wordlist]
```

**Common Options:**

* **`-m <mode>`:**  Specify the hash algorithm mode (see the Hashcat manual for a list of modes).
* **`-a <attack mode>`:**  Specify the attack mode (dictionary, brute-force, rule-based, etc.).
* **`-o <output file>`:**  Save the cracked passwords to a file.
* **`-w <wordlist file>`:**  Specify the wordlist file to use for the attack.
* **`-r <rule file>`:**  Specify a rule file to use for rule-based attacks. 

**Examples:**

```bash
#  Crack MD5 hashes from a file using a wordlist
hashcat -m 0 -a 0 hashes.txt wordlist.txt

#  Crack SHA-1 hashes from a file using a rule-based attack
hashcat -m 100 -a 1 hashes.txt wordlist.txt -r rules.txt
```

**Installation:**

1. Download the Hashcat installer from the official website.
2. Run the installer and follow the on-screen instructions.

**Further Development:**

* Hashcat is an open-source project and contributions are welcome.
* You can find the source code on [https://github.com/hashcat/hashcat](https://github.com/hashcat/hashcat).
* Contribute through bug fixes, new features, or documentation improvements.

**Vulnerability Disclosure:**

* To report a vulnerability in Hashcat, visit the official website: [https://hashcat.net/](https://hashcat.net/).

**Security:**

* Hashcat is a powerful tool and should be used responsibly and ethically. 
* It's important to only use it for authorized purposes and to comply with local laws. 

**Additional Information:**

* Hashcat is a highly specialized tool with many advanced options. 
* It's critical to study the Hashcat manual and learn its features thoroughly before using it.

**Downloads:**

* **Latest Version:** [https://hashcat.net/hashcat-downloads/](https://hashcat.net/hashcat-downloads/)
* **Nightly/Beta Releases:** [https://hashcat.net/hashcat-downloads/](https://hashcat.net/hashcat-downloads/)

### Wifite3

**Website:** [https://github.com/derv82/wifite](https://github.com/derv82/wifite)

**Downloads:** [https://github.com/derv82/wifite/releases](https://github.com/derv82/wifite/releases)

**Manual:** [https://github.com/derv82/wifite/wiki/Wifite-Tutorial](https://github.com/derv82/wifite/wiki/Wifite-Tutorial)

**Contact:** [https://github.com/derv82/wifite/issues](https://github.com/derv82/wifite/issues)

**Description:** Wifite is a wireless network auditing tool designed to automate various tasks, including:

* Access point and client discovery
*  WPA/WPA2 handshake capture
*  PIN attacks
*  Rogue access point creation
*  Evil twin attacks 

**Usage:**

```bash
wifite [options]
```

**Common Options:**

* **`-h, --help`:** Show help information.
* **`-d, --deauth`:** Deauth clients from the targeted access point.
* **`-e, --evil-twin`:**  Create a rogue access point with the same SSID as the targeted access point.
* **`-i, --interface`:**  Specify the network interface to use.
* **`-r, --rogue`:** Create a rogue access point with a custom SSID.
* **`-p, --pin`:**  Perform a PIN attack. 

**Examples:**

```bash
#  Scan for wireless networks and capture handshakes
wifite

# Create a rogue access point with the SSID "MyNetwork"
wifite -r -i wlan0 -n "MyNetwork"

# Perform a PIN attack on the network "MyNetwork"
wifite -p "MyNetwork"
```

**Installation:**

1. Install `wifite` using `pip`: `pip install wifite`

**Further Development:**

* Wifite is an open-source project, and contributions are welcome.
* You can find the source code on [https://github.com/derv82/wifite](https://github.com/derv82/wifite).
* Contribute through bug fixes, new features, or documentation improvements.

**Vulnerability Disclosure:**

*  To report a vulnerability in Wifite, use the GitHub issue tracker: [https://github.com/derv82/wifite/issues](https://github.com/derv82/wifite/issues).

**Security:**

* Wifite is a powerful tool that can be used for both ethical and malicious purposes.
* It's important to use it responsibly and ethically and to comply with local laws. 

**Additional Information:**

* Wifite is designed for educational purposes and can be helpful in learning about wireless network security.

**Downloads:**

* **Latest Version:** [https://github.com/derv82/wifite/releases](https://github.com/derv82/wifite/releases)
* **Nightly/Beta Releases:** Not available.

### Metasploit Framework

**Website:** [https://www.metasploit.com/](https://www.metasploit.com/)

**How to Run the Scripts:**

1.  **Save the Scripts:** Save both scripts (`new-pwsh.ps1` and `setup-kali.sh`) in the appropriate locations.
2.  **Make `setup-kali.sh` Executable:** Open a WSL terminal, navigate to the directory where you saved `setup-kali.sh`, and run: `chmod +x ./setup-kali.sh`
3.  **Run the Windows Script:** Open a PowerShell window as administrator and run `.\new-pwsh.ps1` 

**Explanation:**

* **Windows Script:** This script handles all the installations and configurations for your Windows system, including:
   * PowerShell 7
   * Chocolatey 
   * Go
   * Gemini CLI tools
   * Piece OS AI Browser Extension and EXA Search AI Browser Extension
   * ADB and Fastboot
   * Ghidra
   * Wireshark
   * Ncat
   * Pcap tools
   * Hashcat
   * Wifite3
   * TrackView
   * VirtualBox
   * OpenAI's ChatGPT CLI and GUI
   * Microsoft CoPilot AI CLI and GUI
   * Claude AI CLI
   * Download all the application binaries
* **Kali Linux Script:** This script handles the setup and configuration for Kali Linux, including:
    * Installing packages
    * Configuring SSH, DNS, and VNC
    * Setting the terminal prompt
    * Creating the Nmap scripts
    * Installing VirtualBox on Kali
    * Setting up No-IP DDNS
* **Execution:** The Windows script will launch a separate WSL session for Kali and run the `setup-kali.sh` script.

**Important:**

*   **Permissions:** Make sure you run the Windows script as an administrator.
*   **Firewall:**  Disable or exclude your antivirus from interfering with the installations. 
*   **Network:** Make sure you have a stable internet connection.

This should address the errors and provide you with a much more robust and functional setup for your environment! 

* **Save the Scripts:**
    * Save these corrected scripts in the appropriate locations:
      	- armitage_import.ps1 on the Windows Desktop
    	- armitage_import.ps1 in the /root/ directory of your Kali Linux WSL instance
        - metasploit_import.ps1 on the Windows Desktop
        - metasploit_import.ps1 in the /root/ directory of your Kali Linux WSL instance
* **Make Scripts Executable:** 
    * Make sure the scripts for Kali Linux are marked as executable:

### In a terminal, run the following commands:

    chmod +x ./armitage_import.ps1 
    chmod +x ./metasploit_import.ps1

### Use code with caution.

* **Run the Scripts:**
    * To execute these scripts, you would then use the following commands:

#### For Windows:

    .\armitage_import.ps1 <target_ip>
    .\metasploit_import.ps1 <target_ip>
    Use code with caution.
    Powershell
	
#### For Kali Linux (WSL):

    wsl -d kali-linux -u root -- ./armitage_import.ps1 <target_ip>
    wsl -d kali-linux -u root -- ./metasploit_import.ps1 <target_ip>