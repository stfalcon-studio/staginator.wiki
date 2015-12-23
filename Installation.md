
* Install docker

```bash
apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
echo 'deb https://apt.dockerproject.org/repo debian-jessie main' > /etc/apt/sources.list.d/docker.list
aptitude update
aptitude install docker-engine
ln -s /usr/bin/docker /usr/local/bin/docker
mkdir /usr/share/stagings/
docker pull debian:jessie
docker pull jekakm/puppet-web-base-debian8
docker tag jekakm/puppet-web-base-debian8 puppet-web-base-debian8

docker pull jekakm/mysql-server-staginator
docker tag jekakm/mysql-server-staginator mysql-server
```

* RVM

```bash
aptitude install sudo
adduser staginator
usermod -a -G docker staginator
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
\curl -sSL https://get.rvm.io | bash -s stable
source /home/staginator/.rvm/scripts/rvm
echo 'source /home/staginator/.rvm/scripts/rvm' > ~/.bashrv
rvm install ruby-2.2.0
```

```bash
aptitude install nginx-extras phpmyadmin redis-server supervisor

apt-key adv --keyserver hkp://keyserver.ubuntu.com --recv EA312927
echo "deb http://repo.mongodb.org/apt/debian wheezy/mongodb-org/3.2 main" | tee /etc/apt/sources.list.d/mongodb-org-3.2.list
aptitude update
aptitude install mongodb-org
```

```bash
git clone https://github.com/stfalcon-studio/staginator.git
gem install bundle
bundle install
```

add to sudo:
```bash
staginator ALL=NOPASSWD:/usr/local/bin/create_new_container.sh
staginator ALL=NOPASSWD:/sbin/iptables
staginator ALL=NOPASSWD:/etc/init.d/nginx
staginator ALL=NOPASSWD:/usr/local/bin/remove_container.sh
```

```bash
cp /home/staginator/staginator/config_examples/create_new_container.sh /usr/local/bin/
chmod a+x /usr/local/bin/create_new_container.sh
cp /home/staginator/rebuild_staging/config_examples/remove_container.sh /usr/local/bin/
chmod a+x /usr/local/bin/remove_container.sh
cp /home/staginator/staginator/config_examples/nginx-staging-template.conf /etc/ (and edit it to your server config)

chmod 775 /etc/nginx/conf.d/
chgrp staginator /etc/nginx/conf.d/

chmod 775 /etc/phpmyadmin/conf.d/
chgrp docker /etc/phpmyadmin/conf.d/
```

nginx conf:
```nginx
server {
        listen 80;
        server_name staginator.coolcompany.com;

        access_log /var/log/nginx/staginator_access.log;
        error_log /var/log/nginx/staginator_error.log;

        rewrite ^/(.*)/$ /$1 permanent;

        location / {
                proxy_pass http://127.0.0.1:4567/;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                if_modified_since off;
                proxy_pass_header Last-Modified;
        }

        location ~* \.(css|js) {
                root /home/staginator/staginator/public/;
                gzip_static on; 
                gzip_disable Firefox/([0-2]\.|3\.0);
                gzip_disable Chrome/2;

                expires     10d;
                add_header  Cache-Control private;
        }

        location ~* ^.+\.(jpg|jpeg|gif|png|ico|zip|tgz|gz|rar|bz2|doc|xls|exe|pdf|ppt|txt|tar|wav|bmp|rtf|htc)$ {
                root /home/staginator/staginator/public/;
                expires     31d;
                add_header  Cache-Control private;
        }
}
```

phpmyadmin config.inc.php

```php
<?php
/**
 * Debian local configuration file
 *
 * This file overrides the settings made by phpMyAdmin interactive setup
 * utility.
 *
 * For example configuration see
 *   /usr/share/doc/phpmyadmin/examples/config.sample.inc.php
 * or
 *   /usr/share/doc/phpmyadmin/examples/config.manyhosts.inc.php
 *
 * NOTE: do not add security sensitive data to this file (like passwords)
 * unless you really know what you're doing. If you do, any user that can
 * run PHP or CGI on your webserver will be able to read them. If you still
 * want to do this, make sure to properly secure the access to this file
 * (also on the filesystem level).
 */

if (!function_exists('check_file_access')) {
    function check_file_access($path)
    {
        if (is_readable($path)) {
            return true;
        } else {
            error_log(
                'phpmyadmin: Failed to load ' . $path
                . ' Check group www-data has read access and open_basedir restrictions.'
            );
            return false;
        }
    }
}

// Load secret generated on postinst
if (check_file_access('/var/lib/phpmyadmin/blowfish_secret.inc.php')) {
    require('/var/lib/phpmyadmin/blowfish_secret.inc.php');
}

// Load autoconf local config
if (check_file_access('/var/lib/phpmyadmin/config.inc.php')) {
    require('/var/lib/phpmyadmin/config.inc.php');
}

/**
 * Server(s) configuration
 */
$i = 0;
// The $cfg['Servers'] array starts with $cfg['Servers'][1].  Do not use $cfg['Servers'][0].
// You can disable a server config entry by setting host to ''.
$i++;

/**
 * Read configuration from dbconfig-common
 * You can regenerate it using: dpkg-reconfigure -plow phpmyadmin
 */
if (check_file_access('/etc/phpmyadmin/config-db.php')) {
    require('/etc/phpmyadmin/config-db.php');
}

/* Configure according to dbconfig-common if enabled */
if (!empty($dbname)) {
    /* Authentication type */
    $cfg['Servers'][$i]['auth_type'] = 'cookie';
    /* Server parameters */
    if (empty($dbserver)) $dbserver = 'localhost';
    $cfg['Servers'][$i]['host'] = $dbserver;

    if (!empty($dbport) || $dbserver != 'localhost') {
        $cfg['Servers'][$i]['connect_type'] = 'tcp';
        $cfg['Servers'][$i]['port'] = $dbport;
    }
    //$cfg['Servers'][$i]['compress'] = false;
    /* Select mysqli if your server has it */
    $cfg['Servers'][$i]['extension'] = 'mysqli';
    /* Optional: User for advanced features */
    $cfg['Servers'][$i]['controluser'] = $dbuser;
    $cfg['Servers'][$i]['controlpass'] = $dbpass;
    /* Optional: Advanced phpMyAdmin features */
    //$cfg['Servers'][$i]['pmadb'] = $dbname;
    //$cfg['Servers'][$i]['bookmarktable'] = 'pma__bookmark';
    //$cfg['Servers'][$i]['relation'] = 'pma__relation';
    //$cfg['Servers'][$i]['table_info'] = 'pma__table_info';
    //$cfg['Servers'][$i]['table_coords'] = 'pma__table_coords';
    //$cfg['Servers'][$i]['pdf_pages'] = 'pma__pdf_pages';
    //$cfg['Servers'][$i]['column_info'] = 'pma__column_info';
    //$cfg['Servers'][$i]['history'] = 'pma__history';
    //$cfg['Servers'][$i]['table_uiprefs'] = 'pma__table_uiprefs';
    //$cfg['Servers'][$i]['tracking'] = 'pma__tracking';
    //$cfg['Servers'][$i]['designer_coords'] = 'pma__designer_coords';
    //$cfg['Servers'][$i]['userconfig'] = 'pma__userconfig';
    //$cfg['Servers'][$i]['recent'] = 'pma__recent';
    //$cfg['Servers'][$i]['favorite'] = 'pma__favorite';
    //$cfg['Servers'][$i]['users'] = 'pma__users';
    //$cfg['Servers'][$i]['usergroups'] = 'pma__usergroups';
    //$cfg['Servers'][$i]['navigationhiding'] = 'pma__navigationhiding';
    //$cfg['Servers'][$i]['savedsearches'] = 'pma__savedsearches';

    /* Uncomment the following to enable logging in to passwordless accounts,
     * after taking note of the associated security risks. */
    // $cfg['Servers'][$i]['AllowNoPassword'] = TRUE;

    /* Advance to next server for rest of config */
    $i++;
}

/* Authentication type */
//$cfg['Servers'][$i]['auth_type'] = 'cookie';
/* Server parameters */
//$cfg['Servers'][$i]['host'] = 'localhost';
//$cfg['Servers'][$i]['connect_type'] = 'tcp';
//$cfg['Servers'][$i]['compress'] = false;
/* Select mysqli if your server has it */
//$cfg['Servers'][$i]['extension'] = 'mysql';
/* Optional: User for advanced features */
// $cfg['Servers'][$i]['controluser'] = 'pma';
// $cfg['Servers'][$i]['controlpass'] = 'pmapass';

/* Storage database and tables */
// $cfg['Servers'][$i]['pmadb'] = 'phpmyadmin';
// $cfg['Servers'][$i]['bookmarktable'] = 'pma__bookmark';
// $cfg['Servers'][$i]['relation'] = 'pma__relation';
// $cfg['Servers'][$i]['table_info'] = 'pma__table_info';
// $cfg['Servers'][$i]['table_coords'] = 'pma__table_coords';
// $cfg['Servers'][$i]['pdf_pages'] = 'pma__pdf_pages';
// $cfg['Servers'][$i]['column_info'] = 'pma__column_info';
// $cfg['Servers'][$i]['history'] = 'pma__history';
// $cfg['Servers'][$i]['table_uiprefs'] = 'pma__table_uiprefs';
// $cfg['Servers'][$i]['tracking'] = 'pma__tracking';
// $cfg['Servers'][$i]['designer_coords'] = 'pma__designer_coords';
// $cfg['Servers'][$i]['userconfig'] = 'pma__userconfig';
// $cfg['Servers'][$i]['recent'] = 'pma__recent';
// $cfg['Servers'][$i]['favorite'] = 'pma__favorite';
// $cfg['Servers'][$i]['users'] = 'pma__users';
// $cfg['Servers'][$i]['usergroups'] = 'pma__usergroups';
// $cfg['Servers'][$i]['navigationhiding'] = 'pma__navigationhiding';
// $cfg['Servers'][$i]['savedsearches'] = 'pma__savedsearches';
/* Uncomment the following to enable logging in to passwordless accounts,
 * after taking note of the associated security risks. */
// $cfg['Servers'][$i]['AllowNoPassword'] = TRUE;

/*
 * End of servers configuration
 */

/*
 * Directories for saving/loading files from server
 */
$cfg['UploadDir'] = '';
$cfg['SaveDir'] = '';

$i = 0;

/* Support additional configurations */
foreach (glob('/etc/phpmyadmin/conf.d/*.php') as $filename)
{
    include($filename);
}



```

```nginx
server {
        listen ip_addr:6789;
        server_name ip_addr;
        client_max_body_size 50M;

        location / {
                root /usr/share/phpmyadmin/;
                index index.php;
        }

        location ~ /phpmyadmin/setup/ {
                deny all;
        }

        location ~ \.php$ {                                                                                                                                             
                include             fastcgi_params;                                                                                                                     
                fastcgi_pass        unix:/var/run/php5-fpm.sock;                                                                                                        
                fastcgi_index       index.php;                                                                                                                          
                fastcgi_param       SCRIPT_FILENAME /usr/share/phpmyadmin$fastcgi_script_name;
        }
}
```


Edit config.yml in staginator project root:

```yaml
app_hostname: 'staginator.yourdomain.com'
session_secret: 'change_this'
terminal_secret: 'change_this'
webhook_secret: 'change_this'
gitlab_host: 'git.yourdomain.com'
gitlab_protocol: 'http'
gitlab_admin_private_token: 'change_this'
public_ip: '192.168.0.1'
stag_prefix: 'stag.yourdomain.com'
webhook_domain: 'staginator.yourdomain.com'
phpmyadmin_url: 'http://192.168.0.1:6789/'
docker_templates:  ['symfony-mysql-php56', 'generic-mysql-php56']
redis_host: '127.0.0.1'
redis_port: '6379'
redis_db: 'staginator_activity'
redis_ttl: 187200
container_ttl: 345600
container_max_ttl: 2592000
container_maxcpu: 1
container_maxmem: '1000m'
api_limit_ttl: 86400
api_request_limit: 20
```

supervisor conf:
```bash
[program:staginator]
command=/home/staginator/.rvm/wrappers/ruby-2.2.0/ruby init.rb -p 4567 -o 127.0.0.1 -e PRODUCTION
directory=/home/staginator/staginator
user=staginator
process_name=%(process_num)s
stdout_logfile=/var/log/staginator-stdout.log
stderr_logfile=/var/log/staginator-stderr.log
redirect_stderr=false
autostart=true
autorestart=true
startsecs=5
numprocs=1
```

```bash
supervisorctl update

supervisorctl status
staginator:0                     RUNNING    pid 4373, uptime 0:00:06
```