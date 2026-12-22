502BadGateway Troubleshooting

1.Problem Description
Describe the website returned 502 Bad Gateway
2.environment
Rocky linux 9
Filesystem:XFS
Disk:/dev/sda
3.Symptoms
The website returned 502 Bad Gateway
4.Troubleshooting Procedure
Step1:Check The Nginx Error.log 
Tail -20 /var/log/nginx.error.log
Purpose: To identify if it is a Connection failed, Permission denied, or time out.
Assumption: The error log indicates a upstream connection faliure
Step2:
5.Root cause
6.Solution
7.Verification
8.Prevention



