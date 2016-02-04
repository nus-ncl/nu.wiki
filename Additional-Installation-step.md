Environment setup for Ubuntu
============================
1 Get ruby from https://cache.ruby-lang.org/pub/ruby/2.1/ruby-2.1.3.tar.bz2
+ ./configure
+ make 
+ make install 


2 install rails 
+ gem install rails 


3 install bundler 
+ sudo apt-get install bundler
 
4 bundle install

5 Link it to resolve missing file 
+ sudo ln -s /usr/bin/ruby /usr/local/bin/ruby.

6 Go to config configuration, create a config file. Sample available

7 create an user deter with the password deter in postgres

8 change postgres authentication mode from peer to md5. The configuration file is located at /etc/postgresql/9.4/main/pg_hba.conf
+ before: local  all      all          peer
+ after: local  all      all          md5

9 Continue the steps mentioned on readme.md

Troubleshooting 
===============
If "An error occurred while installing pg (0.17.1), and Bundler cannot continue.
Make sure that `gem install pg -v '0.17.1'` succeeds before bundling." is encountered, 
+ sudo apt-get install libpq-dev
+ sudo gem install pg -v '0.17.1'

If "There was an error while trying to load the gem 'uglifier'. (Bundler::GemRequireError)"
+ sudo apt-get install nodejs
