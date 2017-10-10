You can clone the compose file and related files you need to run the stack by

`$ git clone https://github.com/sgeorge/docker-compose-files.git`

Place your application files under **/var/data/**. 
In this case, the application files are in **/var/data/phpMyAdmin**. 
phpMyAdmin is available at 

`https://www.phpmyadmin.net/downloads/`

Now inside the cloned repository directory `~/docker-compose-files/alpine/nginx-php7-fpm-mariadb` type

`$ docker-compose up`

You will get a lot of messages about the status of your stack.

Finding out the IP address of your webserver

    siju@vms-1:~$ sudo docker ps
    CONTAINER ID        IMAGE                      COMMAND                  
    bd33b21b3d05        nginxphp7fpmmariadb_web    "/usr/sbin/run_par..." 
    a70d0c0be9c9        nginxphp7fpmmariadb_php    "/usr/sbin/php-fpm7"  
    b488161eef3b        broadtech/alpine-mariadb   "/usr/sbin/run_par..."


    siju@vms-1:~$ sudo docker inspect bd33b21b3d05 |grep IPAddress
                "SecondaryIPAddresses": null,
                "IPAddress": "",
                        "IPAddress": "172.18.0.4",

Now point your browser to `http://172.18.0.4/setup/index.php`

You have got phpMyAdmin working for you.

You can change the msql root password by editing the [docker-compose.yml](https://github.com/sgeorge/docker-compose-files/blob/master/alpine/nginx-php7-fpm-mariadb/docker-compose.yml) file
