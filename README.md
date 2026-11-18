# Help Desk Lab: osTicket on Ubuntu Server

I built a virtual help desk from scratch in VirtualBox to practice the skills used in IT support roles. It has SLA plans, three simulated tickets that I worked from start to finish, and a knowledge base article.

## Objective
I wanted hands-on experience setting up a ticketing system, handling incidents, and documenting fixes.

## Environment
- Host: Ubuntu, 4 cores, 8 GB RAM
- Hypervisor: VirtualBox
- VM: Ubuntu Server LTS (1 to 2 GB RAM, 25 GB disk)
- Software: Apache2, PHP 8.5.4, MariaDB, osTicket v1.18.1
- Network: NAT with port forwarding limited to 127.0.0.1

## What I Did
1. Created the VM and installed Ubuntu Server.
2. Updated 50 packages and rebooted. The kernel after updating was 7.0.0-43.
3. Took VirtualBox snapshots at key points so I could roll back if something broke.
4. Installed Apache, PHP, and MariaDB, then secured MariaDB.
5. Created a separate database and user for osTicket with access to only that database.
6. Installed osTicket, then made the config file read-only and deleted the setup folder.
7. Created two SLA plans: Urgent (4 hours) and Standard (24 hours).
8. Submitted three tickets as a customer, then worked them as an agent.
9. Wrote a knowledge base article.

## Sample Incidents (simulated)
These tickets are practice scenarios I made up. They were not real users.

| Ticket | Root cause | What I did |
|--------|-----------|------------|
| Cannot log in to laptop (urgent) | Faulty keyboard with a stuck Caps Lock key | Identified the stuck key as the cause of the repeated wrong-password errors and resolved the ticket with a note |
| Cannot connect to Wi-Fi | The office PC has no Wi-Fi, and its Ethernet cable had come unplugged | Reinserted the cable and confirmed the connection |
| Printer would not print | Wrong printer settings caused a paper jam | Removed the jammed paper and reset the settings |

## Screenshots
<img width="838" height="539" alt="07-customer-home" src="https://github.com/user-attachments/assets/94f553e9-d835-4f55-85a5-fe22ef6f7044" />
<img width="1280" height="631" alt="06-kb-article" src="https://github.com/user-attachments/assets/3b257af8-e162-4825-872e-0274a4158ed7" />
<img width="1280" height="1810" alt="05-printer-ticket-resolved" src="https://github.com/user-attachments/assets/d8da8dd9-5ba1-4a2c-b4b0-d55c5dceb378" />
<img width="1280" height="1812" alt="04-wifi-ticket-resolved" src="https://github.com/user-attachments/assets/fd52b004-e434-4e3a-871f-78e69ee4c905" />
<img width="1280" height="1810" alt="03-urgent-ticket-resolved" src="https://github.com/user-attachments/assets/e7f29933-24b1-423a-aadb-13f526d4e378" />
<img width="1280" height="745" alt="02-urgent-sla-config" src="https://github.com/user-attachments/assets/55c238d8-3a77-4d3f-88ec-699f08ac5e69" />
<img width="1280" height="631" alt="01-sla-plans" src="https://github.com/user-attachments/assets/fe49085a-f32f-4de7-8941-1d89cfe616d4" />



## Challenges and Troubleshooting
- **VM install crashed twice.** I think my laptop ran out of RAM. The install finished after I closed other apps, turned off auto-suspend, and let it run overnight.
- **Apache and MariaDB were installed but not running.** I learned that "installed" and "running" are different, and fixed it with `systemctl start` and `systemctl enable`.
- **php-imap wasn't available** on this Ubuntu version, and it cancelled the whole PHP install. I reinstalled PHP without it.
- **The osTicket setup page showed raw PHP code.** Restarting Apache fixed it.
- **osTicket showed a mailer error** when tickets were created because I didn't set up a mail server. The tickets were still created, so I left email as a future improvement.

## Security Measures
- Secured MariaDB (removed anonymous users and the test database, blocked remote root login)
- Used a limited database user for osTicket instead of root
- Set the config file to read-only and removed the installer folder
- Limited port forwarding to my own computer (127.0.0.1)

## Help Desk Practices Applied
- **Incident handling:** I logged, prioritized, assigned, and resolved three tickets, and recorded the root cause in each one.
- **SLA setup:** I created plans with different response targets for urgent and standard tickets.
- **Knowledge base:** I turned a ticket fix into an article for others to use.

## Skills Demonstrated
Linux administration, LAMP stack, ticketing systems, SLA management, incident management, knowledge management, troubleshooting, technical documentation

## Limitations and What I'd Do Next
- The tickets are simulated.
- There is no email integration (no mail server and no IMAP).
- Next, I'd add a business-hours schedule and email-to-ticket.
