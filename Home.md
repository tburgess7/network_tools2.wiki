Welcome to the network_tools2 wiki!

This project requires an external web server.

Recommendation: NGINX

configuration necessary to connect the front end web interface to the ntools2 backend 

/etc/nginx/conf.d/default.conf

    # Reverse proxy for second API requests (secondary network tools on port 18085)
    location /ntools2_api/ {
        proxy_pass http://127.0.0.1:18085/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }