#This code was from the nginx site: https://www.nginx.com/resources/wiki/start/topics/recipes/omeka/
#A few changes had to be made to have it installing on my server: ubuntu 14.04 LEMP from Digitalocean
#Apart from domain name and local paths, look at the end of the file for more changes.

server {
		listen   80;
        server_name YourDomainName.com;
        root /var/www/YourDomainName.com/html;

        location = /favicon.ico {
                log_not_found off;
                access_log off;
        }

        location = /robots.txt {
                allow all;
                log_not_found off;
                access_log off;
        }

        location ~ \..*/.*\.php$ {
                return 403;
        }

        location / {
                try_files $uri /index.php?$args;
        }

        location /admin {
                try_files $uri /admin/index.php?$args;
        }

        location ~ \.php$ {
                fastcgi_split_path_info ^(.+\.php)(/.+)$;
                #NOTE: You should have "cgi.fix_pathinfo = 0;" in php.ini
                include fastcgi_params;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                fastcgi_intercept_errors on;
                fastcgi_pass unix:/var/run/php5-fpm.sock; #YourPath
        }




        location ~* \.(js|css|png|jpg|jpeg|gif|ico)$ {
                expires max;
                log_not_found off;
        }

        location /install {
                try_files $uri /install/install.php?$args;

                # This is an odd way to check that rewrites work...
                #location ~* /install/check-mod-rewrite([^/]*)\.html$ {
                #        rewrite ^ /install/mod-rewrite.php?enabled=true;
                #}
        }
}
