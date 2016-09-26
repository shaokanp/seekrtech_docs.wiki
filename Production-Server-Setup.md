# Configure ssh login

On target server
```
# adduser deployer
```

On your relay machine
```
$ ssh-copy-id deployer@SERVER_IP
$ sudo vim /etc/ssh/sshd_config
```
> PermitRootLogin    no  
> PasswordAuthentication    no  
> AllowUsers    no

```
$ sudo systemctl restart sshd
```  

Configure Fail2ban & Firewall
```
$ sudo apt-get install fail2ban -y
$ sudo vim /etc/fail2ban/jail.d/seekr.conf
```
> [DEFAULT]  
> bantime = 3600  
> findtime= 3600  
> [sshd]  
> enabled = true  
> [sshd-ddos]  
> enabled = true  

```
$ sudo systemctl restart fail2ban
```

Configure ufw
```
$ sudo ufw enable
$ sudo ufw allow from 139.162.21.226 to any port 22
$ sudo ufw allow from 106.187.94.111 to any port 22
$ sudo ufw allow http  
$ sudo ufw allow https
$ sudo ufw default deny
$ sudo ufw reload

$ sudo vim /etc/sysctl.con
```
> net.ipv4.icmp_echo_ignore_all = 1
> net.ipv4.icmp_echo_ignore_broadcasts = 1

```
$ sudo sysctl -p
```

# Install Git
```
$ sudo apt-get install git -y
```

Configure public key for bitbucket   
```
$ ssh-keygen
$ cat ~/.ssh/id_rsa.pub  
```
// copy the content on the screen to bitbucket’s deployment keys

# Install sqlite3  
```
$ sudo apt-get install libsqlite3-dev
```

# Install Ruby
```
$ sudo apt-get install ruby ruby-dev -y
```
# Install Rails
```
$ sudo apt-get install rails -y
```
# Install Passenger
```
$ sudo apt-get install build-essential libssl-dev libcurl4-openssl-dev zlib1g-dev -y
$ sudo gem install passenger
$ sudo passenger-install-nginx-module
```
// Press enter till the end

```
$ sudo apt-get install nginx-common -y
```
# Configure Rails Project (on project server)
```
$ cd ~/workspace
$ rails new sleep-test
$ cd sleep-test
$ vim Gemfile
```

> gem ‘mina’
> gem ‘httparty’

> group :production do  
> &nbsp;&nbsp; gem 'pg'  
> &nbsp;&nbsp; gem 'activerecord-postgresql-adapter'  
> end

```
$ mina init
```
```
$ vim config/deploy.rb
```
> set :rails_env, 'production'  
> set :user, 'deployer'  
> set :domain, '139.162.42.19'  
> set :deploy_to, '/home/deployer/sleep-test'  
> set :repository, 'git@bitbucket.org:dabeniao/sleep-test.git'  
> set :branch, 'master'

> set :term_mode, :nil

> task :restart do  
> &nbsp;&nbsp;  queue 'sudo service nginx  restart'  
> end

// modify this line
> set :shared_paths, ['config/secrets.yml', 'config/database.yml', 'log']

```
$ mina setup
$ scp config/database.yml deployer@SERVER_IP:~/sleep-test/shared/config/
$ scp config/secrets.yml deployer@SERVER_IP:~/sleep-test/shared/config/
$ rake secret
```
// copy the generated token
```
$ ssh deployer@SERVER_IP
$ vim ~/sleep-test/shared/config/secrets.yml
```
> production:
> &nbsp;&nbsp; secret_key_base: TOKEN_GENERATED

```
$ vim ~/slee-test/shared/config/database.yml
```

> production:
> &nbsp;&nbsp; adapter: postgresql
> &nbsp;&nbsp; database: feedback_production
> &nbsp;&nbsp; pool: 5
> &nbsp;&nbsp; timeout: 5000




Deploy to Production Server
```
$ git commit -m ‘message’
$ git push
$ mina deploy
$ ssh deployer@SERVER_IP
$ mina restart
```

Multiple Passenger instance in Nginx Server
```
$ sudo vim /opt/nginx/conf/nginx.conf
```

> http {
> &nbsp;&nbsp;    // ...  
> &nbsp;&nbsp;    server {  
> &nbsp;&nbsp;&nbsp;&nbsp;        // ...  
> &nbsp;&nbsp;    }  
> &nbsp;&nbsp;    server {  
> &nbsp;&nbsp;&nbsp;&nbsp;            listen       80;    // another port (optional)  
> &nbsp;&nbsp;&nbsp;&nbsp;            server_name  sleep.dabeniao.com;  // another hostname (optional)  
> &nbsp;&nbsp;&nbsp;&nbsp;            passenger_enabled on;  
> &nbsp;&nbsp;&nbsp;&nbsp;            root /home/deployer/feedback-test/current/public; // the second target root  
>
>
> &nbsp;&nbsp;           error_page   500 502 503 504  /50x.html;  
> &nbsp;&nbsp;&nbsp;&nbsp;            location = /50x.html {  
> &nbsp;&nbsp;&nbsp;&nbsp;                    root   html;  
> &nbsp;&nbsp;&nbsp;&nbsp;            }  
> &nbsp;&nbsp;    }  
> }  

```
$ sudo service nginx restart
```

---
# FAQ
* deployer is not created as a user in postgresql on production server  
// on production server
```
$ sudo -u postgres createuser --superuser deployer
```
* db not created error  
// on development server, add the db creation command to mina config deploy section, **_REMEMBER TO REMOVE IT WHEN DONE_**
```
$ vim config/deploy.rb
```
> invoke :'rails:db:create'
