1. Create a Virtual IP (VIP):
* Log in to the FortiGate web interface or use the command-line interface (CLI).
* In the web interface, go to Policy & Objects > Virtual IPs.
* Click on the Create New button.
* Configure the VIP settings as follows:
  - Name: Give your VIP a name (e.g., My_Port_Forwarding).
  - External Interface: Select the interface where the traffic will be coming in (e.g., WAN1).
  - Type: Select Static NAT.
  - External IP Address/Range: Enter the source IP you want to forward. (e.g., x.x.x.x). 
  - Mapped IP Address: Enter the destination IP (e.g., x.x.x.x). This is the IP address of the sensor
  - Port Forwarding: Enabled.
  - External Service Port: 5143 (the port logs are coming in on).
  - Mapped Port: 5143 (the port logs should be forwarded to on the internal device).
* Click OK to create the VIP.
2. Create a Firewall Policy:
* Now, you need to create a firewall policy to allow traffic from external IP address to the VIP.
* Go to the "Policy & Objects" menu and select "IPv4 Policy."
* Click on the "Create New" button to create a new policy.
* Configure the policy settings as follows:
  - Incoming Interface: Select the external interface (e.g., WAN).
  - Outgoing Interface: Select the internal interface where the internal device is connected.
  - Source: Set it to "Any" or specify the source address if needed.
  - Destination: Set it to the VIP you created (LogForwardingVIP).
  - Service: Choose "ALL" or specify the service as needed (in this case, 5143 for syslog).
  - Action: Allow.
* Click "OK" to save the policy.
* Apply and Save Configuration:
  - After creating the Virtual IP and firewall policy, make sure to apply and save the configuration changes. In the web interface, you can usually find these options in the top-right corner.

