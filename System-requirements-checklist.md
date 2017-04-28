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
* is rtorrent port configured in `~/.cassette/config.json`? Otherwise set `scgiPort` to the above value in this file.

# `socketio_connected`

Socket.IO is required for real time updates such as downloads and updating without polling. Nginx needs to be configured with these value under the location group:

```nginx
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

If it's not working, check that your connection doesn't have a content filter that block WebSockets and that you have a modern browser.

# `write_access`

Folder under `~/.cassette` should be writable by cassette. Ensure that owner is the user that runs cassette and permissions are 755 (at least write for owner).

# `secret_entropy`

To manage login sessions and streaming sessions, cassette uses JSON Web Token which are basically data that can be signed by cassette. In order to sign it, it requires a large secret - the larger, the more secure. You need to write it in `~/.cassette/config.json`. 
```json
{
  "scgiPort": "4200",
  "jwtSecret": "<your secret>"
}
```
Replace `<your-secret>` by random characters (as many as you want). If it says entropy isn't high enough, just add some more!

# `ff_path`

To transcode music and read id3tags, cassette needs `ffmpeg` and `ffprobe` to be installed and in your path. If it says it cannot find it, try to run it in a SSH terminal:

```
ffmpeg
```

If it says `command not found`, you need to install ffmpeg (dont copy past all lines):

## Ubuntu 14.04

```
sudo add-apt-repository ppa:mc3man/trusty-media
sudo apt-get update
sudo apt-get dist-upgrade
sudo apt-get install ffmpeg
```

## Ubuntu 16.04

```
sudo add-apt-repository ppa:jonathonf/ffmpeg-3
sudo apt update && sudo apt install ffmpeg libav-tools x264 x265
```

## Debian

```
sudo apt-get update
sudo apt-get install ffmpeg
```

## CentOS 7

```
sudo rpm --import http://li.nux.ro/download/nux/RPM-GPG-KEY-nux.ro
sudo rpm -Uvh http://li.nux.ro/download/nux/dextop/el7/x86_64/nux-dextop-release-0-5.el7.nux.noarch.rpm
sudo yum install ffmpeg ffmpeg-devel -y
```

## CentOS 6

```
sudo rpm --import http://li.nux.ro/download/nux/RPM-GPG-KEY-nux.ro
sudo rpm -Uvh http://li.nux.ro/download/nux/dextop/el6/x86_64/nux-dextop-release-0-2.el6.nux.noarch.rpm
sudo yum install ffmpeg ffmpeg-devel -y
```

## Windows

Head over to http://ffmpeg.zeranoe.com/builds/