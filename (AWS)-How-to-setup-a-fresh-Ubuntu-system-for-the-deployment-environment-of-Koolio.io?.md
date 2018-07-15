# How To Deploy a Rails App with Unicorn and Nginx on Ubuntu 14.04/16.04

## Introduction

When you are ready to deploy your Ruby on Rails application, there are many valid setups to consider. This tutorial will help you deploy the production environment of your Ruby on Rails application, with **PostgreSQL** as the database, using **Unicorn** and **Nginx** on _Ubuntu 14.04_, or _Ubuntu 16.04_.

Unicorn is an application server, like Passenger or Puma, that enables your Rails application to process requests concurrently. As Unicorn is not designed to be accessed by users directly, we will use Nginx as a reverse proxy that will buffer requests and responses between users and your Rails application.
Prerequisites

This tutorial assumes that you have an Ubuntu 14.04 server with the following software installed, on the user that will deploy the application:
* Ruby on Rails, using rbenv [link](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-on-rails-with-rbenv-on-ubuntu-14-04)
* PostgreSQL with Rails [link](https://www.digitalocean.com/community/tutorials/how-to-use-postgresql-with-your-ruby-on-rails-application-on-ubuntu-14-04)

If you do not have that set up already, follow the tutorials that are linked above. We will assume that your user is called **deploy**. Also, this tutorial does not cover how to set up your development or test environments. If you need help with that, follow the example in the PostgreSQL with Rails tutorial.

#### Excerpt from the tutorial for Ruby on Rails installation using rbenv:
Follow the following steps to install rbenv
```shell
$ cd
$ git clone git://github.com/sstephenson/rbenv.git .rbenv
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
$ echo 'eval "$(rbenv init -)"' >> ~/.bashrc

$ git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
$ echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc
$ source ~/.bashrc
```
Install ruby. Pick a version (e.g. 2.3.7):
```
rbenv install -v 2.3.7
```
Select that version
```
rbenv global 2.3.7
```
(**new tip**) Now `.rbenv/shims/ruby` should point to the ruby 2.3.7.
Make sure that `.rbenv/shims` is in `$PATH`. If not, append to `.bashrc`:
```shell
export PATH="$HOME/.rbenv/shims:$PATH"
```
Install bundler
```
gem install bundler
```
Install rails
```
gem install rails
```
(**new tip**) Remember to **rehash**! Otherwise you may get an error about `bad interpreter` with a path to some ruby binary.
```
rbenv rehash
```
(**new tip**) Try now if you can run the `bundle` command, both with and without `sudo`. If you get `sudo: unable to execute /usr/local/bin/bundle: No such file or directory` in sudo but not otherwise, then the `$PATH` for your sudo commands is different and does not include the `bundle` executable. According to [this](https://stackoverflow.com/questions/22456998/why-is-sudo-bundle-command-not-found), you can run:
```
$ echo 'echo $PATH' | sh
$ echo 'echo $PATH' | sudo sh
```
to check if there is any difference. To resolve this, the simplest way is to add an alias for `sudo` in `.bashrc` as follows:
```
alias sudo='sudo env PATH=$PATH'
```
Another approach is to add the specific paths you want to add into root `$PATH` by logging in as the root and then edit its own `.bashrc` file:
```
$ sudo su
root$ emacs .bashrc
```
Append these lines (USER is the user who installed rbenv):
```
export PATH="/home/USER/.rbenv/bin:/home/USER/.rbenv/shims:$PATH"
eval "$(rbenv init -)"
export PATH="/home/USER/.rbenv/plugins/ruby-build/bin:$PATH"
```
Also, if not yet, run `rbenv rehash` as the root user. Otherwise `bundle` or `rails` may fail due to a `bad interpreter` error as mentioned above.

## Create Rails Application

Ideally, you already have a Rails application that you want to deploy. If this is the case, you may skip this section, and make the appropriate substitutions while following along. If not, the first step is to create a new Rails application that uses PostgreSQL as its database.

This command will create a new Rails application, named "appname" that will use PostgreSQL as the database. Feel free to substitute the highlighted "appname" with something else:
```
rails new appname -d postgresql
```
Then change into the application directory:
```
cd appname
```
Let's take a moment to create the PostgreSQL user that will be used by the production environment of your Rails application.

## Create Production Database User

To keep things simple, let's name the production database user the same as your application name. For example, if your application is called "appname", you should create a PostgreSQL user like this:
```
sudo -u postgres createuser -s appname
```
We want to set the database user's password, so enter the PostgreSQL console like this:
```
sudo -u postgres psql
```
Then set the password for the database user, "appname" in the example, like this:
```
\password appname
```
Enter your desired password and confirm it.

Exit the PostgreSQL console with this command:
```
\q
```
Now we're ready to configure the your application with the proper database connection information.

## Configure Database Connection

Ensure that you are in your application's root directory (`cd ~/appname`).

Open your application's database configuration file in your favorite text editor. We'll use emacs:
```
emacs config/database.yml
```
Under the default section, find the line that says "pool: 5" and add the following line under it (if it doesn't already exist):
```
  host: localhost
```
If you scroll to the bottom of the file, you will notice that the `production` section is set the following:
```
  username: appname
  password: <%= ENV['APPNAME_DATABASE_PASSWORD'] %>
```
If your production username doesn't match the database user that you created earlier, set it now.

Note that the database password is configured to be read by an environment variable, `{APPNAME}_DATABASE_PASSWORD`. **It is considered best practice to keep production passwords and secrets outside of your application codebase**, as they can easily be exposed if you are using a distributed version control system such as Git. We will go over how to set up the database authentication with environment variables next.

## Install rbenv-vars Plugin

Before deploying a production Rails application, you should set the production secret key and database password using environment variables. An easy way to manage environment variables, which we can use to load passwords and secrets into our application at runtime, is to use the rbenv-vars plugin.

To install the `rbenv-vars` plugin, simply change to the `.rbenv/plugins` directory and clone it from GitHub. For example, if `rbenv` is installed in your home directory, run these commands:
```
cd ~/.rbenv/plugins
git clone https://github.com/sstephenson/rbenv-vars.git
```

## Set Environment Variables

Now that the rbenv-vars plugin is installed, let's set up the required environment variables.

First, generate the secret key, which will be used to verify the integrity of signed cookies:
```
cd ~/appname
rake secret
```
Copy the secret key that is generated, then open the `.rbenv-varsfile` with your favorite editor. We will use emacs:
```
emacs .rbenv-vars
```
Any environment variables that you set here can be read by your Rails application.

First, set the `SECRET_KEY_BASE` variable like this (replace the highlighted text with the secret that you just generated and copied):
```
SECRET_KEY_BASE=your_generated_secret
```
Next, set the `{APPNAME}_DATABASE_PASSWORD` variable like this (replace the highlighted "APPNAME" with your your application name, and "prod_db_pass" with your production database user password):
```
{APPNAME}_DATABASE_PASSWORD=prod_db_pass
```
Save and exit.

You may view which environment variables are set for your application with the rbenv-vars plugin by running this command:
```
rbenv vars
```
If you change your secret or database password, update your `.rbenv-vars` file. Be careful to keep this file private, and don't include it any public code repositories.

## Create Production Database

Now that your application is configured to talk to your PostgreSQL database, let's create the production database:
```
RAILS_ENV=production rake db:create
```

## Generate a Controller

If you are following along with the example, we will generate a scaffold controller so our application will have something to look at:
```
rails generate scaffold Task title:string note:text
```
Now run this command to update the production database:
```
RAILS_ENV=production rake db:migrate
```

## Precompile Assets

At this point, the application should work but you will need to precompile its assets so that any images, CSS, and scripts will load. To do so, run this command:
```
RAILS_ENV=production rake assets:precompile
```

## Test Application

To test out if your application works, you can run the production environment, and bind it to the public IP address of your server (substitute your server's public IP address):
```
RAILS_ENV=production rails server --binding=server_public_IP
```
**Note** The above command failed with an error `EADDRNOTAVAIL`, even though I used the public IP address of my AWS EC2 instance. What worked is to use 0.0.0.0 instead. The IP address 0.0.0.0 means (according to [StackExchange](https://superuser.com/questions/949428/whats-the-difference-between-127-0-0-1-and-0-0-0-0)):
> In the context of a route entry, 0.0.0.0 usually means the default route.
> In the context of servers, 0.0.0.0 means "all IPv4 addresses on the local machine". If a host has two ip addresses, 192.168.1.1 and 10.1.2.1, and a server running on the host listens on 0.0.0.0, it will be reachable at both of those IPs.
So what worked was:
```
RAILS_ENV=production rails server -b 0.0.0.0
```
Make sure that in the Security Group of the EC2 instance, there is an entry:
* Type: Custom TCP Rule
* Protocol: TCP
* Port Range: 3000
* Source: (Custom IP, or Anywhere).

Now visit this URL in a web browser:
```
http://server_public_IP:3000/tasks
```

**Note** I notice that the assets (stylesheets and scripts) are not loaded.

Go back to your Rails server, and press `Ctrl-c` to stop the application.

## Install Unicorn

Now we are ready to install Unicorn.

An easy way to do this is to add it to your application's `Gemfile`. Open the Gemfile in your favorite editor (make sure you are in your application's root directory):
```
emacs Gemfile
```
At the end of the file, add the Unicorn gem with this line:
```
gem 'unicorn'
```
Save and exit.

To install Unicorn, and any outstanding dependencies, run Bundler:
```
bundle
```
Unicorn is now installed, but we need to configure it.

## Configure Unicorn

Let's add our Unicorn configuration to `config/unicorn.rb`. Open the file in a text editor:
```
vi config/unicorn.rb
```
Copy and paste this configuration into the file:
```
# set path to application
app_dir = File.expand_path("../..", __FILE__)
shared_dir = "#{app_dir}/shared"
working_directory app_dir


# Set unicorn options
worker_processes 2
preload_app true
timeout 30

# Set up socket location
listen "#{shared_dir}/sockets/unicorn.sock", :backlog => 64

# Logging
stderr_path "#{shared_dir}/log/unicorn.stderr.log"
stdout_path "#{shared_dir}/log/unicorn.stdout.log"

# Set master PID location
pid "#{shared_dir}/pids/unicorn.pid"
```
Save and exit. This configures Unicorn with the location of your application, and the location of its socket, logs, and PIDs. Feel free to modify the file, or add any other options that you require.

Now create the directories that were referred to in the configuration file:
```
mkdir -p shared/pids shared/sockets shared/log
```

## Create Unicorn Init Script

Let's create an init script so we can easily start and stop Unicorn, and ensure that it will start on boot.
Create a script and open it for editing with this command (replace the highlighted part with your application name, if you wish):
```
sudo emacs /etc/init.d/unicorn_appname
```
Copy and paste the following code block into it, and be sure to substitute USER and APP_NAME (highlighted) with the appropriate values:
```bash
#!/bin/sh

### BEGIN INIT INFO
# Provides:          unicorn
# Required-Start:    $all
# Required-Stop:     $all
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: starts the unicorn app server
# Description:       starts unicorn using start-stop-daemon
### END INIT INFO

set -e

USAGE="Usage: $0 <start|stop|restart|upgrade|rotate|force-stop>"

# app settings
USER="deploy"
APP_NAME="appname"
APP_ROOT="/home/$USER/$APP_NAME"
ENV="production"

# environment settings
PATH="/home/$USER/.rbenv/shims:/home/$USER/.rbenv/bin:$PATH"
CMD="export PATH=$PATH && cd $APP_ROOT && bundle exec unicorn -c config/unicorn.rb -E $ENV -D"
PID="$APP_ROOT/shared/pids/unicorn.pid"
OLD_PID="$PID.oldbin"

# make sure the app exists
cd $APP_ROOT || exit 1

sig () {
  test -s "$PID" && kill -$1 `cat $PID`
}

oldsig () {
  test -s $OLD_PID && kill -$1 `cat $OLD_PID`
}

case $1 in
  start)
    sig 0 && echo >&2 "Already running" && exit 0
    echo "Starting $APP_NAME"
    su - $USER -c "$CMD"
    ;;
  stop)
    echo "Stopping $APP_NAME"
    sig QUIT && exit 0
    echo >&2 "Not running"
    ;;
  force-stop)
    echo "Force stopping $APP_NAME"
    sig TERM && exit 0
    echo >&2 "Not running"
    ;;
  restart|reload|upgrade)
    sig USR2 && echo "reloaded $APP_NAME" && exit 0
    echo >&2 "Couldn't reload, starting '$CMD' instead"
    $CMD
    ;;
  rotate)
    sig USR1 && echo rotated logs OK && exit 0
    echo >&2 "Couldn't rotate logs" && exit 1
    ;;
  *)
    echo >&2 $USAGE
    exit 1
    ;;
esac
```
Save and exit. This will allow you to use service `unicorn_appname` to start and stop your Unicorn and your Rails application.

**Note** In the previous version of the above init script, `export PATH=$PATH` was not there for `CMD`. However, I found that if we don't set the `PATH` in that way, `su - $USER -c "$CMD"` in the start option will for some reason disregard the setting of any `$PATH` (in the `.bashrc` of both root and user), which will lead to the old problem of `bad interpreter` since the path for `bundle` is not pointing to the one in `.rbenv/shims`.

Update the script's permissions and enable Unicorn to start on boot:
```
sudo chmod 755 /etc/init.d/unicorn_appname
sudo update-rc.d unicorn_appname defaults
```
Let's start it now:
```
sudo service unicorn_appname start
```
Now your Rails application's production environment is running under Unicorn, and it's listening on the `shared/sockets/unicorn.socksocket`. Before your application will be accessible to an outside user, you must set up the Nginx reverse proxy.

## Install and Configure Nginx

Install Nginx using apt-get:
```
sudo apt-get install nginx
```
Now open the default server block with a text editor:
```
sudo emacs /etc/nginx/sites-available/default
```
Replace the contents of the file with the following code block. Be sure to replace the the highlighted parts (DEPLY and APPNAME) with the appropriate username and application name:

```
upstream app {
    # Path to Unicorn SOCK file, as defined previously
    server unix:/home/DEPLY/APPNAME/shared/sockets/unicorn.sock fail_timeout=0;
}

server {
    listen 80;
    server_name localhost;

    root /home/DEPLY/APPNAME/public;

    try_files $uri/index.html $uri @app;

    location @app {
        proxy_pass http://app;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_redirect off;
    }

    error_page 500 502 503 504 /500.html;
    client_max_body_size 4G;
    keepalive_timeout 10;
}
```

Save and exit. This configures Nginx as a reverse proxy, so HTTP requests get forwarded to the Unicorn application server via a Unix socket. Feel free to make any changes as you see fit.

Restart Nginx to put the changes into effect:
```
sudo service nginx restart
```
Now the production environment of your Rails application is accessible via your server's public IP address or FQDN. To access the Tasks controller that we created earlier, visit your application server in a web browser:
```
http://server_public_IP/tasks
```
You should see the same page that you saw the first time you tested your application, but now it's being served through Nginx and Unicorn.

## Use AWS S3 for cloud storage
### Create Bucket
1. Go to AWS console
2. Go to S3
3. Create bucket. Follow the wizard (no special setting required). Name the bucket nicely.
4. Pay attention to the region. For a mapping from region name (e.g. US East (N. Virginia) to their zone name (e.g. us-east-1), see [here](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.RegionsAndAvailabilityZones.html).
### Obtain access key
1. Go to AWS console.
2. Go to [IAM](https://console.aws.amazon.com/iam/home?region=us-east-1#/home)
3. Go to Users in the left panel.
4. Click **Add User**
5. Enter username
6. Select **Programmatic access**
7. Click **Next, Permissions**
8. Select **Attach existing policies directly**
9. Select **AmazonS3FullAccess** policy
10. Click **Next, Review**. Then, click **Create user**
11. In the Success page, click **Download csv**. This file is important, and it will be provided only once. Access key id, secret access key are inside.
### Add configuration to the rails app
In `.rbenv-vars`, add the following environment variables:
```python
KOOLIO_AWS_ACCESS_KEY_ID=access_key_id
KOOLIO_AWS_SECRET_ACCESS_KEY=secret_access_key
KOOLIO_AWS_S3_BUCKET=bucket_name
KOOLIO_AWS_S3_BUCKET_REGION=region_name
```
In `config/local_env.yml`, copy and paste the following
```
AWS_ACCESS_KEY_ID: <%= ENV['KOOLIO_AWS_ACCESS_KEY_ID'] %>
AWS_SECRET_ACCESS_KEY: <%= ENV['KOOLIO_AWS_SECRET_ACCESS_KEY'] %>
AWS_S3_BUCKET: <%= ENV['KOOLIO_AWS_S3_BUCKET'] %>
AWS_S3_BUCKET_REGION: <%= ENV['KOOLIO_AWS_S3_BUCKET_REGION'] %>
```

## Use your domain

For Gandi, choose the domain that you want for Koolio ([koolio.io](koolio.io), of course). Go to the settings for **DNS Records**, where you see the configurations for the name server that hosts your domain. Replace the `IPv4` value in the `A` record with the Elastic IP (or public IP) associated with your EC2 instance.

Add `CNAME` records for `www` with `hostname` equal to your domain. The `CNAME` record acts as an alias and will direct `www.koolio.io` to `koolio.io`.

(subdomains are supported in the codebase but not in the DNS records, for now.)

## Employ HTTPS using Let's Encrypt
Follow these two tutorials from Digital Ocean:
* [Initial server setup with Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04)
* [How to secure Nginx with Let's Encrypt on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04)

The process was smooth. First I added OpenSSH and NginX Full to the allow list for `ufw` firewall,
```
$ sudo ufw allow OpenSSH
$ sudo ufw allow 'Nginx Full'
$ sudo ufw enable  # if not yet
$ sudo ufw status
Status: active

To                         Action      From
--                         ------      ----
OpenSSH                    ALLOW       Anywhere                  
Nginx Full                 ALLOW       Anywhere                  
OpenSSH (v6)               ALLOW       Anywhere (v6)             
Nginx Full (v6)            ALLOW       Anywhere (v6)
```

Then I installed Certbot 
```
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install python-certbot-nginx
```
Make a small change in the `/etc/nginx/sites-available/default` (Nginx configuration for koolio). Replace the `server_name` in the `server` block with the following:
```
server_name koolio.io www.koolio.io;
```
Reload Nginx by
```
sudo systemctl reload nginx
```
Now, to obtain SSL Certificate, run
```
sudo certbot --nginx -d koolio.io -d www.koolio.io
```
After going through an interactive process, I get:
```
-----------------------------------------------------------------------
Congratulations! You have successfully enabled https://koolio.io and
https://www.koolio.io

You should test your configuration at:
https://www.ssllabs.com/ssltest/analyze.html?d=koolio.io
https://www.ssllabs.com/ssltest/analyze.html?d=www.koolio.io
-----------------------------------------------------------------------

IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/koolio.io/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/koolio.io/privkey.pem
   Your cert will expire on 2018-10-13. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot again
   with the "certonly" option. To non-interactively renew *all* of
   your certificates, run "certbot renew"
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
   Donating to EFF:                    https://eff.org/donate-le
``` 
**Important:** Make sure to include a rule for `HTTPS` in the security group configuration for the EC2 instance.

## Conclusion

Congratulations! You have deployed the production environment of your Ruby on Rails application using Nginx and Unicorn.
If you are looking to improve your production Rails application deployment, you should check out our tutorial series on How To Use Capistrano to Automate Deployments. The series is based on CentOS, but it should still be helpful in automating your deployments.

# Troubleshooting
## "getaddrinfo: Name or service not known" when sending e-mail, or problem with uploading files to AWS S3
Make sure that the `config/local_env.yml` and `config/general.yml` are loaded as ERB, otherwise the environment variables stored in `~/.rbenv-vars` won't be loaded. To read them as ERB, in the `config/application.rb`, have the following lines:
```ruby
config.before_configuration do
  env_file = File.join(Rails.root, 'config', 'local_env.yml')
  if File.exists?(env_file)
    erb_obj = ERB.new(File.read(env_file))
    YAML.load(erb_obj.result).each do |key, value|
        ENV[key.to_s] = value
    end
  end

  env_file = File.join(Rails.root, 'config', 'general.yml')
  if File.exists?(env_file)
    erb_obj = ERB.new(File.read(env_file))
    YAML.load(erb_obj.result).each do |key, value|
        if key.to_s == "STORAGE_TYPE"
          if value != "fog" && value != "file"
            raise "STORAGE_TYPE must be fog or file. Given: #{value}"
          end
        end
        ENV[key.to_s] = value
    end
  end
end
```
