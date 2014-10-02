** This was my process, may have been less than ideal **

## Setting up the Dev site

Create a new database (use 'utf-8' encoding) on Rogue

Create a new directory in `httpdocs/clients/` on Rogue
```
mkdir {new-site}
cd {new-site}
git clone https://github.com/bigtreecms/BigTree-CMS.git bigtree
```

Move install.php, bigtree.sql into root directory 
Create link to core from root directory
```
ln -s bigtree/core core
```
Go to http://dev.fastspot.com/clients/{new-site}/install.php

Fill out the information with the database you created, choose Advanced Routing (in most cases)

Create a new repository on Fastspot's GitHub 
Init a new git repo
```
git init
git add .
git commit -m 'message'
git remote add origin https://github.com/Fastspot/{New-Site}.git
cd bigtree
git submodule init
```

Create different environment files and link to environment.php 
Example for a dev site
```
cd custom
touch environment.dev.php
touch environment.live.php
ln -s environment.dev.php environment.php
```

If you want a different branch than master for BigTree
```
git checkout 4.2-devel
```

Set your .gitignore file up 
Example:
```
cache/*
core
custom/environment.php
custom/environment-local.php
site/files
site/node_cache
site/node_modules
.DS_Store
```

## Setting up your local copy

Create an empty directory. 
Clone your repository into that directory:
```
git clone https://github.com/Fastspot/{New-Site}.git .
cd bigtree
git submodule init
git submodule update
```

If you want a different branch than master for BigTree
```
git checkout 4.2-devel
```

Create local environment file and link to environment.php 
Example for a dev site
```
cd custom
touch environment.local.php
ln -s environment.local.php environment.php
```

Check and make sure you've got the following that may be ignored by .gitignore:

* cache (`chmod 777`)
* core (`ln -s bigtree/core core`)

If you're having additional issues, try adding the following to site/index.php to show errors. Be sure to remove once you've figured things out.
```
error_reporting(E_ALL);
ini_set('display_errors', '1');
```

## Getting Grunt working
Start here: http://gruntjs.com/getting-started 
Basics:

Install NPM 
Install Grunt command line 
```
npm install -g grunt-cli
```
Go to directory
```
cd {new-site}
npm install grunt
```

If you're doing this on Rogue for your dev site, user a super user:
```
su
  Password: {password}
npm install grunt
exit
```

Get what you need from the Fastspot Boilerplate repository (https://github.com/Fastspot/Boilerplate)
This will include a `GruntFile.js` and `package.json`
You'll update settings inside of `package.json`

## Getting Bower working
Install Bower if you haven't
```
npm install bower
```

Create a `.bowerrc` file inside of `site` and insert this:
```
{
    "directory": "components"
}
```

Install packages from inside `site` directory
```
bower install Roller
```

If on Rogue, use a super user and include `--allow-root` on end of command
```
su
  Password: {password}
bower install Roller --allow-root
```