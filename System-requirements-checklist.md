# `node_version`:

Cassette has dropped webpack from the server workflow. Since it uses async/await, cassette now requires node `v7.6.0` at least.

## Linux

### You are using `nvm` (recommended)

Run this in you SSH terminal:

```ssh
nvm install v7.9.0
nvm alias default 7.9.0
pm2 restart cassettte-www
```

### You are using OS package manager

We recommend to install `nvm`. Otherwise, do:

```sh
# Using Ubuntu
curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
sudo apt-get install -y nodejs

# Using Debian, as root
curl -sL https://deb.nodesource.com/setup_7.x | bash -
apt-get install -y nodejs
```
If you are on another distro, you will need to search google.

## Windows

Head to https://nodejs.org/. Then download version 7.9.0 (or higher) and install it. Restart cassette and you should be good.


# `ssl`

Please note this check hasn't been implemented yet, it will always return ok. We still recommend you fix this as without SSL, **anyone can see your username/password**, your **session token** or **tracker credentials** if set them up.

## You have your own domain name

This is the best approch. You can easily get a free signed certificate for your website thanks to Let's Encrypt, and secure your server. There are already really good tutorials to setup certificates:

 * Ubuntu/Nginx: https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-14-04 
 * Windows Server: https://weblog.west-wind.com/posts/2016/feb/22/using-lets-encrypt-with-iis-on-windows
 * CentOS/Nginx: https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-centos-7

Ubuntu tutorial should work for latest ubuntu and debian as well. I recommend to check digitalocean tutorials

## You don't have your own domain

This is either a less secure or more complex to setup. You can either:
 * Only create SSL certificate. This is simpler, traffic will be still encrypted and unreadable to simple middleman, though it is vulnerable to [Man-in-the-Middle attack](https://en.wikipedia.org/wiki/Man-in-the-middle_attack). Here is a good tutorial: https://www.digitalocean.com/community/tutorials/how-to-create-an-ssl-certificate-on-nginx-for-ubuntu-14-04
 * Self signed certificate: create your own Certificate Authority, and then add this CA to your clients (firefox, chrome...). This allows to secure your cassette instance from MITM attacks https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-nginx-in-ubuntu-16-04

# `rtorrent`

Cassette needs rTorrent to download new files. If this check fails, here is what you can look for:

* is rtorrent installed ? run `rtorrent`. To exit press <kbd>Ctrl</kbd> + <kbd>Q</kbd> to quit if it starts. If it says not found, you need to install it:
  * Debian-based: `sudo apt-get install rtorrent`
  * CentOS: `sudo yum install rtorrent`
  * Windows: follow https://rtwi.jmk.hu/wiki/rTorrentOnWindows
* is rtorrent started ?
  * unix based: run `ps aux | grep 'rtorrent'` and see if it's running
  * if it's not running, you need to start it in the background. https://unix.stackexchange.com/questions/83719/daemonize-rtorrent or you can use pm2
* is rtorrent configured to listen on a specified port? try to find `scgi_port` in `.rtorrent.rc` by running `cat ~/.rtorrent.rc | grep 'scgi_port'`. If the command returns a line, write down the port. Otherwise, you need to edit it and add `scgi_port = <scgi port>` (where `<scgi port>` is an available port, for instance `41337`.