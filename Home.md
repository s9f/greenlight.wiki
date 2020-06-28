## Installation

`wget -qO- https://ubuntu.bigbluebutton.org/bbb-install.sh | bash -s -- -v xenial-22 -s bbb.kibichat.com -e info@kibicloud.de -w -g`

## Greenlight customize

`cd ~`

`mv greenlight/ greenlight-old/`

`git clone https://github.com/s9f/greenlight.git`

`cd greenlight`

`git status`

`git fetch upstream   # - evtl. Konflikte auflösen`


### Copy previously generated local production configs
`cp -r ~/greenlight-old/* .`
`cp -r ~/greenlight-old/.env .`

### Check docker installation
`docker-compose -v`

### Create docker image
`./scripts/image_build.sh kibichat-greenlight release-v2`


# Next, in the docker-compose.yml file, replace:

` services:`
   `app:`
     `entrypoint: [bin/start]`
     `image: bigbluebutton/greenlight:v2`

`services:`
  `app:`
    `entrypoint: [bin/start]`
    `image: kibichat-greenlight:release-v2`

### Restart containers:

`docker-compose down`
`docker-compose up -d`

### Apply changes in the custom repository by building the image:
`git pull`
`./scripts/image_build.sh kibichat-greenlight release-v2`

`docker-compose down`
`docker-compose up -d`

### create the administrator account:
`cd ~/greenlight`
`docker exec greenlight-v2 bundle exec rake user:create["Administrator","info@kibicloud.de","MVFdtneiI","admin"]`
e.g. admin user: info@meinsystem.de:MVFdtnei01D

### Create simple user:

`docker exec greenlight-v2 bundle exec rake user:create["name","email","password","user"]`


### add SMTP to .env 

`SMTP_SERVER=smtp.sendgrid.net`
`SMTP_PORT=587`
`SMTP_DOMAIN=kibichat.com`
`SMTP_USERNAME=mail@providerly.com`
`SMTP_PASSWORD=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`
`SMTP_AUTH=plain`
`SMTP_STARTTLS_AUTO=true`

## Customize ~/greenlight/.env

`HELP_URL=https://www.kibichat.com/help`
`DEFAULT_REGISTRATION=invite`

### Change default text in html5 client (Welcome screen etc.)
`vi /usr/share/bbb-web/WEB-INF/classes/bigluebutton.properties`
`defaultWelcomeMessage=<b>%%CONFNAME%%</b>`
`defaultWelcomeMessageFooter=<a href="https://www.kibichat.com/help" target="_blank">Hilfe</a>`

### then restart the HTML5 web service to apply the changes
`bbb-conf --restart`

## Change HTML5 settings:
`vi /usr/share/meteor/bundle/programs/server/assets/app/config/settings.yml`

### hide the user list and chat on the left side per default
`chat`
     `startClosed=true`

### further customising possibilities
https://docs.bigbluebutton.org/2.2/customize.html

### change default presentation and favicon of the HTML5 client
/var/www/bigbluebutton-default/default.pdf
/var/www/bigbluebutton-default/favicon.ico
(eg. download via wget from https://cdn.kibicloud.de/default.pdf)