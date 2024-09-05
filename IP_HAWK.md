IP_HAWK is a powerful OSINT investigation powershell script specifically created to identify web & ip targets (And a few extras). This tool is also designed to assist network admins in an IT enviornment.

Upon load up, this powershell script tells you what your public IP address is, as well as the ip address of your router. You're then presented with a prompt asking you to select one of 9 programs.

 1.) General DNS/Domain Lookup.
 2.) Whois Lookup.
 3.) GeoIP, locate IP address.
 4.) View live connections.
 5.) Test website Connectivity
 6.) Scan all common TCP ports.
 7.) Scan specific TCP ports.
 8.) Benchmark DNS
 9.) View Subdomains

All of these integrated programs call external APIs that take the information you entered, and spit out a clean print of your requeseted information. The objective was to take the most redundant and intricate parts of a network admin role and compile it into a clean command line interface that would be easy to read and use. The information it retrieves is much more detailed that most the tools I personally came across during my time as a network admin, and the information itself is much more reliable than the other web sources I found.

1.) General DNS Domain lookup: Shows you the public A(Address Record), NS (NAME SERVER), CNAME(Canonical Name), MX(Mail Exchange), TXT and DMARC (DMARC record). It also scans for records used by the following programs & protocals, and if a record returns you can be sure they are using that software/ program (very useful for OSINT reconnaissance); FTP, PARALLELS (Used to run remote connection & Virtual Apps), REMOTE CONNECTION, SIP (voice calls transmitted over a SIP-based VoIP).

