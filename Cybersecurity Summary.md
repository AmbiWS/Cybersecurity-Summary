## Cybersecurity Summary

##### Processor Architecture

[amd64, x86-64, x64] AND [x86] - two related processor architectures. x64 is a 64-bit extension of x86. x86 uses 4-byte (32-bit) registers and x64 uses 8-byte (64-bit) registers. Registers are small cells inside the processor. A 64-bit Windows can run x86 programs, but a 32-bit Windows can't run x64 programs. Also, an x64 process can't load an x86 DLL, and an x86 process can't load an x64 DLL.

[amd64] - the same architecture for both Intel and AMD processors. AMD created it first, so the name stayed.

[arm64] - a separate architecture used in phones, Macs with Apple chips, and Raspberry Pi. It is not compatible with x64, so an arm64 image won't run in VMware on an Intel or AMD computer.

[Memory address] - the number of one byte in memory. A pointer is a variable that stores this number. A pointer takes 4 bytes in an x86 program and 8 bytes in an x64 program.

[4 GB limit] - a 32-bit address has 2^32 = 4,294,967,296 possible values. One address points to one byte, so an x86 program can address no more than 4 GB, even if the computer has more RAM. The limit applies to each process separately. When there are no free addresses left, the system refuses to allocate memory, and the program may crash if it doesn't handle this.

[WOW64] - the Windows layer that runs x86 programs on 64-bit Windows. The programs stay 32-bit inside it. By default an x86 program gets 2 GB of address space. With the LARGEADDRESSAWARE flag in its EXE header, it gets up to 4 GB on 64-bit Windows.

[FAT32] - a file system with a maximum file size of 4 GB minus 1 byte. The reason is similar: the file size is stored in a 32-bit field.

[SHA-256] - a hash function that turns any file into a 256-bit fingerprint. If the hash of a downloaded file matches the one on the official website, the file wasn't damaged or changed on the way. In PowerShell the hash is calculated with Get-FileHash.

##### Practice Lab

These applications are vulnerable on purpose. They run in Docker inside the Kali virtual machine and are used to practice attacks legally and safely.

[OWASP Juice Shop] - a modern online store built with JavaScript (Node.js and Angular). It has a scoreboard with tasks of different difficulty that cover the OWASP Top 10 and many other vulnerabilities. It is used to practice testing modern web applications, where the frontend communicates with the backend through an API.

[DVWA] - Damn Vulnerable Web Application, a classic web application written in PHP with a MariaDB database. Each vulnerability has its own page and four security levels: low, medium, high and impossible. The source code of every level can be viewed in the application. It is used to study one vulnerability at a time and to compare vulnerable code with its fixed version.

[OWASP crAPI] - Completely Ridiculous API, an application for car owners that consists of several microservices. It covers the main risks from the OWASP API Security Top 10, such as access to other users' data (BOLA). It is used to practice API security testing, which is also useful for mobile security, because most mobile apps work with a backend through an API.

##### General

[NAT] - Network Address Translation, a technology that replaces addresses in network packets, so several devices can access the internet through one address. A home router does this for all devices at home. In VMware NAT mode, Windows plays the role of the router for the virtual machine. The virtual machine has access to the internet and the home network, but other devices can't connect to it directly without port forwarding. NAT is not full isolation, so vulnerable apps should run in Host-only mode, where the virtual machine has no internet access.

[Host-only] - a VMware network mode where the virtual machine is connected only to the host and to other virtual machines in the same network. There is no route to the internet, so its requests never leave the computer. This protects other systems from mistakes during testing and doesn't let a compromised application contact the internet directly. It is not full isolation, because the virtual machine can still reach the host.

[NAT vs Host-only]

| | NAT | Host-only |
| --- | --- | --- |
| Internet access | Yes, through the host | No |
| Access to the home network | Yes | No |
| Access to the host | Yes | Yes |
| IP address visible to websites | Public IP address of the home network | None, requests don't reach the internet |
| When to use | Downloading tools, images and updates | Working with vulnerable applications |

[Docker] - a platform that runs applications in containers. A container is an isolated process that is packed together with everything the application needs. It is created from an image, which is a read-only template. Unlike a virtual machine, a container doesn't have its own kernel and uses the kernel of the host system, so it starts faster and takes less space, but its isolation is weaker. In a security lab, Docker helps to quickly run vulnerable applications, such as Juice Shop, and to recreate them from scratch after practice.
