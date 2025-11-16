 
php artisan queue:table
php artisan migrate --path='./database/migrations/2021_06_25_144628_create_jobs_table.php'

php artisan make:job ProcessIGeocodingInserts

php artisan queue:failed-table
php artisan migrate --path='./database/migrations/2021_06_25_150058_create_failed_jobs_table.php'

sudo supervisorctl reread && supervisorctl update && supervisorctl start fyno-worker-dev:*
 
# list all the process
supervisorctl 

sudo supervisorctl reload && supervisorctl restart
ln -s ../conf-available.d/se-fyno-gateway.conf se-fyno-gateway.conf
 
php artisan make:model Subscription -mc

php artisan make:controller APIControllers/Registration --api --model=Registration

php artisan make:controller WebController/GenPlateController
php artisan make:controller APIControllers/IndustrialZoneController --api  

php vendor/bin/phpcs --standard=PSR12 --extensions=php --ignore=app/Support/helpers.php app
php vendor/bin/phpcbf --standard=PSR12 --extensions=php --ignore=app/Support/helpers.php app

php artisan ide-helper:generate
php artisan ide-helper:models -n

pgbadger /var/log/postgresql/postgresql-`date +\%Y-\%m-\%d`* -O /var/www/pg_reports -o /var/www/pg_reports/pg_report-`date +\%Y-\%m-\%d`.html

# ssh server setup :

# automate
# Make sure you're running as an Administrator
Set-Service ssh-agent -StartupType Automatic
Start-Service ssh-agent
Get-Service ssh-agent
# client
ssh-keygen -t rsa -b 4096 -f "$HOME\.ssh\id_rsa-remote-ssh"
export PUBKEYPATH="$HOME/.ssh/id_rsa-remote-ssh.pub"
export USER_AT_HOST="root@fyno.ma"
ssh-copy-id -i "$PUBKEYPATH" "$USER_AT_HOST"
# host
eval `ssh-agent -s`
ssh-add -K ~/.ssh/id_rsa-remote-ssh

# In VS Code, run Remote-SSH: Open Configuration File... in the Command Palette (F1), select an SSH config file, and add (or modify) a host entry as follows:

Host name-of-ssh-host-here
    User your-user-name-on-host
    HostName host-fqdn-or-ip-goes-here
    IdentityFile ~/.ssh/id_rsa-remote-ssh
# Tip: You can use / for Windows paths as well. If you use \ you will need to use two slashes. For example, C:\\path\\to\\my\\id_rsa.

# swool setup

# install swoole
sudo apt install php-dev
sudo apt-get install libcurl4-openssl-dev
pecl channel-update pecl.php.net
pecl install swoole / pecl install openswoole
php --ri swoole
php -r 'echo SWOOLE_VERSION . PHP_EOL;'

# activate swoole
tee /etc/php/8.1/mods-available/openswoole.ini <<EOF
; configuration for php openswoole module
; priority=20
extension=openswoole.so
EOF

sudo phpenmod openswoole

php --ri swoole



# systemd-udevd 100% CPU
sudo systemctl stop systemd-udevd systemd-udevd-kernel.socket systemd-udevd-control.socket
sudo systemctl start systemd-udevd systemd-udevd-kernel.socket systemd-udevd-control.socket


# crontab compress and remove

0 0 * * Sun find /LOG_DATA/prd_fyno_gateway/* -type f -name "gw_prd_fyno_$(date +\%Y)*.log*" -mmin +1501 -print0 | tar -zcvf  "gw_prd_fyno-$(date +%Y-%m-%d).tar.gz" --null --files-from - --remove-files

# fix deployer permissions 
setfacl -m u:fynodeployer:rwx fyno


fix docker 

sysctl net.bridge.bridge-nf-call-iptables=1
sysctl net.bridge.bridge-nf-call-ip6tables=1

find /LOG_DATA/prd_fyno_gateway/* -type f -name "gw_prd_fyno_$(date +\%Y -d "-1 years")*.log*" -mmin +1501 -print0 | tar -zcvf  "/LOG_DATA/prd_fyno_gateway/gw_prd_fyno-$(date +%Y-%m-%d -d "-1 years").tar.gz" --null -T - --remove-files


[program:dev_fyno_gateway]
process_name=%(program_name)s
command=php /SCRIPTS/dev_fyno_gateway/dev_fyno_gateway.php
autostart=true
autorestart=true
user=root
redirect_stderr=true
stdout_logfile=/SCRIPTS/dev_fyno_gateway/%(program_name)s.log
logfile_maxbytes=500MB
stopwaitsecs=3600


MAIL_MAILER=smtp
MAIL_HOST=smtppro.zoho.com
MAIL_PORT=465
MAIL_USERNAME=noreply@fynotec.com
MAIL_PASSWORD=6Bu3m2QKjuk9
MAIL_ENCRYPTION=SSL
MAIL_FROM_ADDRESS=noreply@fynotec.com
MAIL_FROM_NAME="${APP_NAME}"

MAIL_MAILER=smtp
MAIL_HOST=fyno.ma
MAIL_PORT=465
MAIL_USERNAME=noreply@fyno.ma
MAIL_PASSWORD=Fr34&ou6
MAIL_ENCRYPTION=SSL
MAIL_FROM_ADDRESS=noreply@fyno.ma
MAIL_FROM_NAME="${APP_NAME}"




php artisan lang:update

/***npm**/
sudo find ~/.nvm/ -type d -user root -exec sudo chown -R $USER: {} +


command=php -d xdebug.mode=profile -dxdebug.remote_enable=1 -dxdebug.remote_autostart=on -dxdebug.remote_port=9003 -dxdebug.start_with_request=yes -d xdebug.profiler_output_dir=/tmp/ -d xdebug.profiler_output_name=xdbg /var/www/vhosts/fyno.ma/dev.fyno.ma/artisan gateway:serve 


#OL bing map 

this).uu=r,e.cu=void 0!==n.culture?n.culture:"en-us",e.fu=void 0!==n.maxZoom?n.maxZoom:-1,e.hu=n.key,e.lu=n.imagerySet,of("https://dev.virtualearth.net/REST/v1/Imagery/Metadata/"+e.lu+"?uriScheme=https&include=ImageryProviders&key="+e.hu+"&mkt=ma-Ma&countryRegion=Morocco&ur=ma&c="+e.cu,e.


0 0 * * * find /var/log/postgresql/* -type f -name "postgresql-$(date +\%Y)*.log*" -mmin +2880 -print0 | tar -zcvf "/var/log/postgresql/postgresql-$(date +%Y-%m-%d-%H%M%S).tar.gz" --null -T - --remove-files


cd /LOG_DATA/dev_fyno_gateway && find /LOG_DATA/dev_fyno_gateway/* -type f -name "gw_dev_fyno_$(date +\%Y)*.log*" -mmin +1501 -print0 | tar -zcvf  "/LOG_DATA/dev_fyno_gateway/gw_dev_fyno-$(date +%Y-%m-%d-%H%M%S).tar.gz" --null -T - --remove-files

cd /LOG_DATA/prd_fyno_gateway && find /LOG_DATA/prd_fyno_gateway/* -type f -name "gw_prd_fyno_$(date +\%Y)*.log*" -mmin +1501 -print0 | tar -zcvf  "/LOG_DATA/prd_fyno_gateway/gw_prd_fyno-$(date +%Y-%m-%d-%H%M%S).tar.gz" --null -T - --remove-files

cd /var/log/postgresql && find /var/log/postgresql/* -type f -name "postgresql-$(date +\%Y)*.log*" -mmin +2880 -print0 | tar -zcvf "/var/log/postgresql/postgresql-$(date +%Y-%m-%d-%H%M%S).tar.gz" --null -T - --remove-files

grep 'Jul 11' /var/log/syslog


scp -rp /LOG_DATA root@176.9.104.143:/LOG_DATA/scp -rp /LOG_DATA root@176.9.104.143:/LOG_DATA/


scp -rp * root@176.9.104.143:/var/www/vhosts/mdinti.ma/fyno.mdinti.ma/


redis-cli FLUSHALL && redis-cli -p 6380 FLUSHALL
cd fyno
php artisan clockwork:clean &&
php artisan telescope:clear &&
php artisan telescope:prune &&
php artisan optimize:clear &&
php artisan optimize && 
php artisan config:cache &&
php artisan key:generate &&
npm run build  

adduser fynodev
usermod -aG sudo fynodev
sudo usermod -a -G fynodev fynodev

## stop/run postgresql
pg_lsclusters
pg_ctlcluster 17 main stop
pg_ctlcluster 16 main stop

## check postgis version  
SELECT ST_AsText(public.ST_ReducePrecision('POINT(1.412 19.323)', 0.1));
SELECT postgis_full_version();
SELECT * from pg_available_extensions where name like 'postgis%';
## update postgis
wget https://postgis.net/stuff/postgis-3.6.0dev.tar.gz
tar xvzf postgis-3.6.0dev.tar.gz
cd postgis-3.6.0dev/
./configure --with-pgconfig=/usr/lib/postgresql/16/bin/pg_config
make
make install
service postgresql restart

cd /usr/local/psa/var/modules/letsencrypt/etc/live/dev.fyno.ma/ 

cp privkey.pem /var/www/vhosts/fyno.ma/dev.fyno.ma/storage/certs/dev.fyno.ma/
cp cert.pem /var/www/vhosts/fyno.ma/dev.fyno.ma/storage/certs/dev.fyno.ma/# prd_fyno
