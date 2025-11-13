<h1>Network Packet Sniffer</h1> <p> This project is a simple yet powerful <strong>Network Packet Sniffer</strong> built using the <strong>Scapy</strong> library in Python. The application captures, handles, and analyzes network traffic flowing through a selected network interface on the user's system. </p> <p> The user has complete flexibility to: </p> <ul> <li>Select the network interface to sniff packets from</li> <li>Specify the number of packets to capture (or capture infinitely)</li> <li>Set the time duration for which the sniffer should run</li> <li>Choose a specific protocol to filter (ARP, BOOTP/DHCP, ICMP) or capture ALL protocols</li> <li>Provide a filename in which the captured packet information will be logged</li> </ul> <p> The function <strong>packet_log()</strong> filters packets based on the selected protocol and writes detailed packet information into the log file. The stored data includes essential details such as timestamp, protocol, source MAC address, and destination MAC address, enabling the user to analyze the network behavior accurately. </p>

Logical Flow Diagram:
![Logical Flow](image.png)
![Information Flow](information.png)
![Sample Output](output.png)

