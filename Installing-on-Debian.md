    <VirtualHost *:80>
      DocumentRoot /opt/dcimstack/
      ServerName  domain.com
      AllowEncodedSlashes On
      <Directory "/opt/dcimstack/">
        Require all granted
        AllowOverride All
        Options FollowSymLinks MultiViews
      </Directory>
    </VirtualHost> 