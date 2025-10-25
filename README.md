1. Executive Summary 
This report presents the results of a Security Alert Monitoring and Incident Response 
exercise conducted within a simulated Security Operations Center (SOC) environment. The 
assessment utilized the Elastic Stack (Elasticsearch, Logstash, and Kibana) integrated with 
Kali Linux to analyze system logs, detect threats, and coordinate incident response 
activities. The investigation identified multiple high-severity malware events, failed login 
attempts, and connection anomalies, which were triaged and remediated based on their 
severity level. 
The goal of this project was to simulate real-world SOC operations and demonstrate the 
analyst’s ability to monitor, detect, and respond to cyber threats effectively. 
2. Objective and Scope 
The primary objective of this engagement was to perform continuous security monitoring, 
identify suspicious activities, and execute an appropriate incident response process. The 
analysis focused on understanding attack patterns, user behaviors, and system 
vulnerabilities by leveraging real-time log ingestion and visualization through Elastic Stack. 
Scope of Work: - In-scope: Elastic Stack (Kibana, Elasticsearch, Logstash) analysis, malware detection, 
brute-force tracking, and event correlation. - Out-of-scope: Network infrastructure and endpoint system-level forensics beyond log 
analysis. 
3. Tools and Environment 
The following tools and technologies were employed to perform the SOC analysis and 
incident response simulation: - **Elastic Stack (Kibana, Elasticsearch, Logstash):** For centralized log aggregation, 
indexing, and visualization. - **Kali Linux:** For running simulations of attacks and validating alert triggers. - **Sample Log Files:** Used to emulate user activity, malware infection, and connection 
attempts. - **MS Word:** For creating structured professional reporting of findings and actions taken. 
4. Key Features of the Analysis - Real-time log analysis using Kibana Discover for identifying anomalous behavior. - Detection of malware signatures including Trojan and Rootkit infections. - Tracking of repeated login failures to detect brute-force attempts. - Monitoring of unauthorized connection attempts from internal and external IPs. - Classification of alert severity to enable priority-based response. 
5. Incident Timeline Summary 
The table below summarizes notable security events detected during the monitoring period. 
Each alert includes timestamp, affected user, originating IP, detected threat, and severity 
classification. 
Timestamp 
08:30:14 
05:30:14 
07:18:14 
05:27:14 
08:31:14 
User 
bob 
alice 
bob 
charlie 
david 
IP Address 
10.0.0.5 
Action 
malware 
detected 
198.51.100.42 malware 
detected 
172.16.0.3 
login failed 
198.51.100.42 login failed 
10.0.0.5 
connection 
attempt 
6. Incident Response and Mitigation Actions 
Threat 
Trojan 
Detected 
Rootkit 
Signature - - - 
Severity 
High 
High 
Medium 
Medium 
Low 
Upon detection of high-severity threats, the SOC team initiated an incident response 
protocol consisting of the following phases: 
1. **Identification:** Malware alerts and suspicious login attempts were identified through 
Kibana dashboards and correlated with host logs. 
2. **Containment:** Infected hosts were immediately isolated from the network to prevent 
lateral movement. 
3. **Eradication:** Endpoint malware scans were executed using Kali Linux tools and 
antivirus utilities. 
4. **Recovery:** Clean backups were restored, and network monitoring resumed to ensure 
no residual threat activity. 
5. **Lessons Learned:** Incident summaries were documented for continuous improvement 
and refinement of SOC alert rules. 
7. Recommendations 
To strengthen the organization’s detection and response capabilities, the following 
recommendations are proposed: - Implement continuous log correlation to detect complex multi-stage attacks. - Schedule regular malware signature updates across all endpoints. - Enforce strong password policies and account lockout mechanisms. - Segment the network to limit access from compromised systems. 
- Automate SOC alert notifications for faster triage. - Integrate Elastic Stack with SIEM tools for centralized threat intelligence sharing. 
8. Notification and Escalation Plan 
The notification and escalation plan defines communication flow following detection of 
significant security incidents: - **Alert SOC Lead:** Immediate notification upon detection of high-severity alerts. - **Report to IT Security Manager:** Summary of incidents and containment measures. - **Disseminate Containment Instructions:** Share response protocols with network and 
endpoint teams. - **Conduct Post-Incident Review:** Document the timeline, impact, and remediation 
outcomes. 
9. Conclusion 
The Security Alert Monitoring & Incident Response project successfully demonstrated 
practical SOC operations, integrating real-time monitoring with effective incident handling. 
Through Elastic Stack visualization and Kali Linux-based validation, the analyst effectively 
detected and mitigated threats across multiple endpoints. The insights gained from this 
simulation reinforce the importance of proactive monitoring, timely response, and cross
team coordination to maintain organizational security resilience.
