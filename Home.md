
# Debian 10 vorbereiten

Install debian 10, 64bit, Netinstall, nur ssh-server als Task ausgewählt

`# Pakete installieren `
`apt update`
`apt upgrade`
`apt install sudo`

`adduser jim`
`usermod -aG sudo jim`

`apt install build-essential -y`
`apt install software-properties-common -y`
`apt install dirmngr -y`
`apt-key adv --recv-keys --keyserver keyserver.ubuntu.com 0xF1656F24C74CD1D8    # ???`
`apt install curl -y`
`apt install mariadb-client mariadb-server -y`
`apt install emacs-nox mc`

`mysql -u root`
   `exit`

`mysql_secure_installation`
`mysqladmin -uroot password 'rasputin'`
`mysql -uroot -prasputin -Bse "GRANT ALL PRIVILEGES ON *.* TO 'root'@'192.168.%.%' IDENTIFIED BY 'rasputin' WITH GRANT OPTION;"`
`mysql -uroot -prasputin -Bse "GRANT ALL PRIVILEGES ON *.* TO 'root'@'127.%.%.%' IDENTIFIED BY 'rasputin' WITH GRANT OPTION;"`
`mysql -uroot -prasputin -Bse "GRANT ALL PRIVILEGES ON *.* TO 'root'@'localhost' IDENTIFIED BY 'rasputin' WITH GRANT OPTION;"`

