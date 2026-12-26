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
Step2:Check if the php-fpm is running
Systemctl status php-fpm
Purpose: Usual cause is the php-fpm is not running at all.
Step3:check if the socket file exists.
ls -l /run/php-fpm/www.sock
Purpose: Make sure the socket file exist.
Step3:Compare the fastcgi_pass in nginx is the same as the listen in php-fpm.
Grep -R "fastcgi_pass" /etc/nginx/
Grep -n "^listen" /etc/php-fpm.d/www.conf
Purpose: Check if the socket file equipted.
Step4: Check SE linux blocking.
Getenforce
Purpose: Check if it is SE linux blocking.
5.Root cause
Php-fpm is not running.
6.Solution
Systemctl start php-fpm.
7.Verification
Back to the website, the website recovered.
8.Prevention
Monitor Nginx and php-fpm service status.



