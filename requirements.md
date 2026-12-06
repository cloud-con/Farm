#mongodb install commands

# add a key wget -qO - https://www.mongodb.org/static/pgp/server-5.0.asc | sudo apt-key add -

# create a list file echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/5.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-5.0.list

# If you follow these instructions and install MongoDB through the package manager, the /var/lib/mongodb data directory and the /var/log/mongodb log directory will be created during the installation.

# Start the mongod process using the systemctl process manager as follows:
<!--sudo systemctl start mongod-->

<!--sudo systemctl daemon-reload-->


<!--for setting up mongo atlas-->
We believe that the processes of signing up and setting up a MongoDB Atlas instance are very well documented on the site at https://www.mongodb.com/basics/mongodb-atlas-tutorial.
