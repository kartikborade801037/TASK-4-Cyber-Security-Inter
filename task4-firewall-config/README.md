# Task 4 – Setup and Use a Firewall

**Objective:** Configure and test basic firewall rules to allow or block traffic.

## Tools Used
- Windows Firewall (GUI or PowerShell)
- UFW (Uncomplicated Firewall) on Linux

## Steps Followed
1. Open firewall configuration tool (Windows Firewall or `ufw`).
2. List current firewall rules.
3. Add a rule to block inbound traffic on port 23 (Telnet).
4. Test the rule by attempting to connect to that port locally or remotely.
5. Allow SSH (port 22) if on Linux for remote management.
6. Remove the test block rule to restore original state.
7. Document commands or GUI steps used.

## Example Commands (Linux UFW)
```bash
# List rules
sudo ufw status verbose

# Block Telnet port
sudo ufw deny 23/tcp

# Allow SSH
sudo ufw allow 22/tcp

# Remove Telnet block
sudo ufw delete deny 23/tcp
```

## Sample Firewall Rules Table
| Action  | Port | Protocol | Description |
|---------|------|----------|-------------|
| ALLOW   | 22   | TCP      | SSH access |
| DENY    | 23   | TCP      | Block Telnet |
| ALLOW   | 80   | TCP      | HTTP web traffic |
| ALLOW   | 443  | TCP      | HTTPS secure traffic |

## Security Recommendations
- Block all unused ports.
- Allow only necessary inbound connections.
- Keep firewall rules simple and clear.
- Review rules regularly.

## Interview Questions & Answers
**Q:** What is a firewall?  
**A:** A network security device or software that filters traffic based on predefined rules.

**Q:** Difference between stateful and stateless firewall?  
**A:** Stateful tracks active connections; stateless filters packets individually.

**Q:** Why block port 23?  
**A:** Telnet transmits data unencrypted and is vulnerable to attacks.

**Q:** What is NAT in firewalls?  
**A:** Network Address Translation – maps private IPs to public IPs for internet communication.
