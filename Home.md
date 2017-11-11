# Welcome to the wp-in-a-box wiki!

## Tested hosts (alphabetic order)

- Amazon EC2 (including Lightsail)
- Azure
- DigitalOcean
- Google Compute Engine
- Linode
- Vultr

## Credentials

At the end of the installation, the following credentials would be provided...

+ SSH username / password (with sudo privilege).
+ SFTP username / password (with no access to SSH).
+ PhpMyAdmin username / password (see below for the PhpMyAdmin URL).

## PhpMyAdmin URL

PhpMyAdmin would be installed automatically on a domain name supplied by you, such as `pma_random_string.example.com` or at `example.com/pma_random_string`. Please update the DNS of this domain to point to the server and run the following command to set it up on the server...

`wpbox-install-phpmyadmin [--force] pma_random_string.example.com`

or 

`wpbox-install-phpmyadmin [--force] pma_random_string.example.com`

This command would do the following...

* Check the DNS (A record or CNAME record) of the provided domain with the IPv4 of the server.
* When both do not match, it will repeat the above check every 10 minutes.
* When DNS is updated throughout the internet, an SSL certificate will be automatically installed using CertBot and PhpMyAdmin would be served on the provided domain.
* The server will automatically update PhpMyAdmin when there is a new version.
* You may force installation of PhpMyAdmin by using the option `--force` (when there are multiple IPs attached to the server and the script doesn't find the correct IP address of the server or the supplied domain name).
* There is no way to force the installation of PhpMyAdmin on port 80.