 JetBrains TeamCity Incident Investigation

 Overview

This project documents a hands-on network forensics investigation of a
compromised JetBrains TeamCity server using a PCAP provided as part of a
CyberDefenders training lab.

The objective was to reconstruct the intrusion from network evidence,
identify the attacker's activity, determine how the vulnerable service
was exploited, and trace post-exploitation actions including account
creation, web-shell deployment, credential manipulation, and an
attempted container escape.

> **Training disclosure:** The evidence and scenario originate from the
> CyberDefenders JetBrains training lab. The analysis, investigation
> notes, and conclusions documented here represent my own hands-on
> investigation.

 Investigation Objectives

-   Identify the attacker and affected web service.
-   Determine the exposed TeamCity version and exploited vulnerability.
-   Analyze malicious HTTP requests and post-exploitation activity.
-   Identify account creation and web-shell deployment.
-   Reconstruct command execution through the web shell.
-   Analyze credential-file manipulation.
-   Identify the attempted container escape.
-   Map relevant attacker behavior to MITRE ATT&CK.

 Tools & Techniques

-   Wireshark
-   PCAP analysis
-   HTTP request/response analysis
-   TCP stream reconstruction
-   Wireshark display filters
-   URL decoding
-   MITRE ATT&CK
-   Basic vulnerability research

 Investigation

 1. Attacker Identification

I began by reviewing IPv4 endpoints and HTTP traffic in Wireshark.
Rather than relying only on packet volume, I isolated traffic
interacting with the exposed TeamCity service and examined the HTTP
behavior associated with suspicious external hosts.

This allowed me to distinguish the malicious source from unrelated
traffic and identify the attacker based on observed activity against the
web application.

**Evidence screenshot:**

![Evidence 1](screenshots/01-attacker-traffic.png)

 2. Service and Version Identification

I inspected HTTP responses from the target server and identified
JetBrains TeamCity as the exposed application. Response content revealed
the specific TeamCity version running on the server.

Identifying the version provided the information needed to correlate the
observed requests with known TeamCity vulnerabilities.

**Evidence screenshot:**

![Evidence 2](screenshots/02-teamcity-version.png)

 3. Exploitation Analysis

Suspicious HTTP requests showed the attacker interacting with protected
TeamCity REST endpoints through specially crafted request paths.

The traffic was consistent with exploitation of **CVE-2024-27198**, an
authentication-bypass vulnerability affecting vulnerable TeamCity
installations.

The attacker subsequently used this access to create a privileged
account, demonstrating successful compromise of the application.

 4. Malicious Plugin and Web-Shell Deployment

Further analysis identified an HTTP request to the TeamCity plugin
upload functionality.

Following the relevant TCP stream revealed that the attacker uploaded a
malicious ZIP archive. Inspection of the transferred content showed that
the archive contained a JSP web shell under the plugin resources
directory.

This provided the attacker with a persistent web-accessible mechanism
for executing operating-system commands on the compromised server.

**Evidence screenshot:**

![Evidence 3](screenshots/03-webshell-upload.png)

 5. Web-Shell Command Execution

After deployment, HTTP POST requests were sent to the JSP web shell with
commands supplied through a `cmd` parameter.

The earliest observed command was a basic directory-listing command.
Additional requests showed the attacker performing further enumeration
and post-exploitation activity.

By following the relevant HTTP/TCP streams, I was able to reconstruct
the commands from the network capture.

**Evidence screenshot:**

![Evidence 4](screenshots/04-command-execution.png)

 6. Stored Credential Manipulation

Later in the intrusion, the attacker sent a URL-encoded shell command
that used `echo` and output redirection to overwrite credential
information stored in a text file.

After decoding the request, the activity was identified as deliberate
manipulation of stored data.

This behavior maps to:

**MITRE ATT&CK T1565.001 --- Stored Data Manipulation**

 7. Container Escape Attempt

The attacker later attempted to expand access beyond the compromised
container.

Network evidence showed a Docker command that attempted to mount the
host filesystem into a container and use `chroot` to access the mounted
host environment. According to the investigation scenario, the escape
attempt was unsuccessful.

**Evidence screenshot:**

![Evidence 5](screenshots/05-container-escape.png)

 Attack Timeline

  -----------------------------------------------------------------------
  Stage                               Observed Activity
  ----------------------------------- -----------------------------------
  Initial investigation               Suspicious external traffic
                                      interacted with the exposed
                                      TeamCity service.

  Service discovery                   The TeamCity application and
                                      vulnerable version were identified
                                      from HTTP traffic.

  Exploitation                        Crafted requests were used to
                                      bypass authentication and access
                                      protected functionality.

  Privileged access                   A privileged TeamCity user account
                                      was created.

  Persistence / execution             A malicious plugin archive
                                      containing a JSP web shell was
                                      uploaded.

  Command execution                   Commands were executed through HTTP
                                      POST requests to the web shell.

  Data manipulation                   Stored credential information was
                                      overwritten.

  Escape attempt                      Docker functionality was abused in
                                      an unsuccessful attempt to access
                                      the host environment.
  -----------------------------------------------------------------------

 MITRE ATT&CK Mapping

  -----------------------------------------------------------------------
  Observed Behavior                   MITRE ATT&CK
  ----------------------------------- -----------------------------------
  Stored credential-file modification T1565.001 --- Stored Data
                                      Manipulation

  Web shell usage                     Server Software Component: Web
                                      Shell

  Command execution through           Command and Scripting Interpreter
  compromised web application         
  -----------------------------------------------------------------------

 Skills Demonstrated

-   Network forensic investigation
-   Wireshark traffic analysis
-   Identification of suspicious source activity
-   HTTP request and response analysis
-   TCP stream reconstruction
-   Web-shell detection
-   Analysis of malicious file uploads
-   URL-encoded command interpretation
-   Attack timeline reconstruction
-   Vulnerability correlation
-   MITRE ATT&CK mapping
-   Post-exploitation analysis

 Key Takeaways

This investigation demonstrated how a PCAP can be used to reconstruct a
multi-stage web-server compromise even without direct access to endpoint
logs.

A major lesson was the importance of validating conclusions with
multiple pieces of evidence. Packet volume alone was not sufficient to
identify the attacker; HTTP behavior, request paths, TCP streams, and
application responses provided the context needed to reach defensible
conclusions.

The investigation also demonstrated how an initial application
compromise can progress into privileged account creation, malicious
plugin deployment, web-shell command execution, stored-data
manipulation, and attempted container escape.

 Evidence & Privacy Notes

-   The original PCAP and lab artifacts are **not included** in this
    repository.
-   Sensitive training answers and credentials are intentionally omitted
    where they are not necessary to demonstrate the investigation
    methodology.
-   Screenshots should be limited to evidence that supports the analysis
    and should not expose unnecessary credentials or challenge answers.

 Source

Training scenario and evidence: **CyberDefenders --- JetBrains Lab**

This repository contains my independent analysis and documentation of
the training investigation.
