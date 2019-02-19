1. HTTP traffic from a PCAP file

   `tshark -Y ‘http’ -r HTTP_traffic.pcap`

2. Show the IP packets sent from IP address 192.168.252.128 to IP address 52.32.74.91?

   `tshark -r HTTP_traffic.pcap -Y "ip.src==192.168.252.128 && ip.dst==52.32.74.91"`

3. Only print packets containing GET requests?

   `tshark -r HTTP_traffic.pcap -Y "http.request.method==GET"`

4. Print only source IP and URL for all GET request packets?

   `tshark -r HTTP_traffic.pcap -Y "http.request.method==GET" -Tfields -e frame.time -e ip.src -e http.request.full_uri`

5. How many HTTP packets contain the "password" string?

   `tshark -r HTTP_traffic.pcap -Y "http contains password”`


6. Which IP address  was sent GET requests for New York Times (www.nytimes.com)?

   `tshark -r HTTP_traffic.pcap -Y "http.request.method==GET && http.host==www.nytimes.com" -Tfields -e ip.dst`

7. What is the session ID being used by 192.168.252.128 for Amazon India store (amazon.in)?

   `tshark -r HTTP_traffic.pcap -Y "ip contains amazon.in && ip.src==192.168.252.128" -Tfields -e ip.src -e http.cookie`


8. What type of OS the machine on IP address 192.168.252.128 is using (i.e. Windows/Linux/MacOS/Solaris/Unix/BSD)? Bonus: Can you also guess the distribution/flavor?

   `tshark -r HTTP_traffic.pcap -Y "ip.src==192.168.252.128 && http" -Tfields -e http.user_agent`

9. Only show SSL traffic?

    `tshark -Y ‘ssl’ -r HTTPS_traffic.pcap`

10. Only print the source IP and destination IP for all SSL handshake packets?

    `tshark -r HTTPS_traffic.pcap -Y "ssl.handshake" -Tfields -e ip.src -e ip.dst`

11. List issuer name for all SSL certificates exchanged?

    `tshark -r HTTPS_traffic.pcap -Y "ssl.handshake.certificate" -Tfields -e x509sat.printableString`

12. Print the IP addresses of all servers accessed over SSL?

    `tshark -r HTTPS_traffic.pcap -Y "ssl && ssl.handshake.type==1" -Tfields -e ip.dst`

13. IP addresses associated with Ask Ubuntu servers (askubuntu.com)?

    `tshark -r HTTPS_traffic.pcap -Y "ip contains askubuntu"`

14. IP address of the user who interacted with with Ask Ubuntu servers (askubuntu.com)?

    `tshark -r HTTPS_traffic.pcap -Y "ip.dst==151.101.1.69 || ip.dst==151.101.193.69 || ip.dst==151.101.129.69 || ip.dst==151.101.65.69" -Tfields -e ip.src`

15. DNS servers were used by the clients for domain name resolutions?

    `tshark -r HTTPS_traffic.pcap -Y "dns && dns.flags.response==0" -Tfields -e ip.dst`

16. Name of the antivirus solution? What are the IP addresses of the machines running this solution?

    `tshark -r HTTPS_traffic.pcap -Y "ip contains avast" -Tfields -e ip.src`
