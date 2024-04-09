Steps to add a page, this will probably change when google domains changes... sad day

## DDclient and subdomain DNS management

1. Create a subdomain from google domain page:

> Domains > DNS > Show Advanced Settings > Manage Dynamic DNS > Create new Record

After you create the subdomain record click `save`

2. Acquire the username and password 

> Down arrow under `dynamic dns` > view credentials
copy username and password, these are needed for ddclient

3. Edit `/etc/ddclient.conf` at this point I just copy and paste another record and edit the `subdomain`, `username`, and `password` fields.

4. run `sudo ddclient` to run the new instance 

## Creating a program 
1. figure out how the crap the docker compose file is supposed to be configured, pay attention to the port
2. when you know that it is working, edit the caddy file: `/etc/caddy/Caddyfile`
3. reload caddy file: `caddy reload --config /etc/caddy/Caddyfile`

