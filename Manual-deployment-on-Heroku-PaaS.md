# Deploying Staticd API and HTTP services on Heroku

## Prerequisites

You will need:
* an [Heroku](https://www.heroku.com/) account with the
  [heroku toolbelt](https://toolbelt.heroku.com/) installed and configured
* a domain name supporting
  [wildcard DNS records](https://en.wikipedia.org/wiki/Wildcard_DNS_record)
* a dedicated
  [S3 bucket](http://docs.aws.amazon.com/AmazonS3/latest/dev/UsingBucket.html)
  with the associed
  [Access Key ID and Secret Access Key](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSGettingStartedGuide/AWSCredentials.html)

_**Note**: You can look at
[this script](https://github.com/garnieretienne/s3build) to create a bucket and
a dedicated access ID and secret key using the `aws` tool from amazon._

## Cloning the Staticd repository

```
$ git clone https://github.com/garnieretienne/staticd.git
Cloning into 'staticd'...
remote: Counting objects: 1204, done.
remote: Compressing objects: 100% (103/103), done.
remote: Total 1204 (delta 47), reused 0 (delta 0)
Receiving objects: 100% (1204/1204), 207.26 KiB, done.
Resolving deltas: 100% (738/738), done.
$ cd staticd
```

## Creating a new Heroku app

```
$ heroku apps:create
Creating staticd-testing... done, stack is cedar-14
https://staticd-testing.herokuapp.com/ | https://git.heroku.com/staticd-testing.git
Git remote heroku added
```

## Configuring the new app

Configure the app:

```
$ heroku config:set STATICD_WILDCARD_DOMAIN=[YOUR_DOMAIN.TLD]
Setting config vars and restarting staticd-testing... done, v3
STATICD_WILDCARD_DOMAIN: staticd-testing.yuweb.fr
```

```
$ heroku config:set STATICD_HTTP_CACHE=/tmp/staticd/cache
Setting config vars and restarting staticd-testing... done, v4
STATICD_HTTP_CACHE: /tmp/staticd/cache
```

```
$ heroku config:set STATICD_ACCESS_ID=$RANDOM
Setting config vars and restarting staticd-testing... done, v5
STATICD_ACCESS_ID: 31121
```

```
$ heroku config:set STATICD_SECRET_KEY=$(cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 32 | head -n 1)
Setting config vars and restarting staticd-testing... done, v6
STATICD_SECRET_KEY: jUg6PBaFDqXW3s6b22CskrCATTJo1wK2
```

Configure the datastore:

```
$ heroku config:set DATASTORE_URL=s3://[YOUR_S3_BUCKET]
Setting config vars and restarting staticd-testing... done, v7
DATASTORE_URL: s3://xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

```
$ heroku config:set AWS_ACCESS_KEY_ID=[YOUR_AWS_ACCESS_KEY_ID]
Setting config vars and restarting staticd-testing... done, v8
AWS_ACCESS_KEY_ID: xxxxxxxxxxxxxxxxxxxx
```

```
$ heroku config:set AWS_SECRET_ACCESS_KEY=[YOUR_AWS_SECRET_ACCESS_KEY]
Setting config vars and restarting staticd-testing... done, v9
AWS_SECRET_ACCESS_KEY: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

The database is configured by the Heroku Postgres addon:

```
$ heroku addons:add heroku-postgresql
Adding heroku-postgresql on staticd-testing... done, v13 (free)
Attached as HEROKU_POSTGRESQL_CHARCOAL_URL
Database has been created and is available
 ! This database is empty. If upgrading, you can transfer
 ! data from another database with pgbackups:restore.
Use `heroku addons:docs heroku-postgresql` to view documentation.
```

## Adding your domain to heroku

```
$ heroku domains:add [YOUR_DOMAIN.TLD]
Adding staticd-testing.yuweb.fr to staticd-testing... done
```

```
$ heroku domains:add *.[YOUR_DOMAIN.TLD]
Adding *.staticd-testing.yuweb.fr to staticd-testing... done
```

## Deploying

```
$ git push heroku master
remote: Compressing source files... done.
remote: Building source:
remote:
remote: -----> Ruby app detected
remote: -----> Compiling Ruby/Rack
remote: -----> Using Ruby version: ruby-2.0.0
remote: -----> Installing dependencies using 1.6.3
remote:        Old bundler cache detected. Clearing bundler cache.
remote:        Running: bundle install --without development:test --path vendor/bundle --binstubs vendor/bundle/bin -j4 --deployment
remote:        Fetching gem metadata from https://rubygems.org/.......
remote:        Installing api-auth 1.2.6
remote:        Installing addressable 2.3.6
remote:        Installing rake 10.3.2
remote:        Installing mini_portile 0.6.1
remote:        Installing fastercsv 1.5.5
remote:        Installing json_pure 1.8.1
remote:        Installing multi_json 1.10.1
remote:        Installing stringex 1.5.1
remote:        Installing uuidtools 2.1.5
remote:        Installing gli 2.12.2
remote:        Installing tilt 1.4.1
remote:        Installing netrc 0.7.9
remote:        Installing rack 1.5.2
remote:        Installing json 1.8.1
remote:        Using bundler 1.6.3
remote:        Installing dm-core 1.2.1
remote:        Installing data_objects 0.10.14
remote:        Installing bcrypt 3.1.9
remote:        Installing haml 4.0.6
remote:        Installing sendfile 1.2.2
remote:        Installing rest_client 1.8.1
remote:        Installing rack-protection 1.5.3
remote:        Installing rack-test 0.6.2
remote:        Installing dm-aggregates 1.2.0
remote:        Installing dm-constraints 1.2.0
remote:        Installing dm-migrations 1.2.0
remote:        Installing dm-serializer 1.2.2
remote:        Installing dm-timestamps 1.2.0
remote:        Installing dm-transactions 1.2.0
remote:        Installing dm-validations 1.2.0
remote:        Installing dm-do-adapter 1.2.0
remote:        Installing puma 2.9.2
remote:        Installing bcrypt-ruby 3.1.5
remote:        Using staticdctl 0.0.1 from source at .
remote:        Installing sinatra 1.4.5
remote:        Installing dm-types 1.2.2
remote:        Installing data_mapper 1.2.0
remote:        Installing do_postgres 0.10.14
remote:        Installing dm-postgres-adapter 1.2.0
remote:        Installing nokogiri 1.6.5
remote:        Installing aws-sdk-v1 1.57.0
remote:        Installing aws-sdk 1.57.0
remote:        Using staticd 0.0.1 from source at .
remote:        Your bundle is complete!
remote:        Gems in the groups development and test were not installed.
remote:        It was installed into ./vendor/bundle
remote:        Post-install message from haml:
remote:        HEADS UP! Haml 4.0 has many improvements, but also has changes that may break
remote:        your application:
remote:        * Support for Ruby 1.8.6 dropped
remote:        * Support for Rails 2 dropped
remote:        * Sass filter now always outputs <style> tags
remote:        * Data attributes are now hyphenated, not underscored
remote:        * html2haml utility moved to the html2haml gem
remote:        * Textile and Maruku filters moved to the haml-contrib gem
remote:        For more info see:
remote:        http://rubydoc.info/github/haml/haml/file/CHANGELOG.md
remote:        Post-install message from bcrypt-ruby:
remote:        #######################################################
remote:        The bcrypt-ruby gem has changed its name to just bcrypt.  Instead of
remote:        installing `bcrypt-ruby`, you should install `bcrypt`.  Please update your
remote:        dependencies accordingly.
remote:        #######################################################
remote:        Bundle completed (54.12s)
remote:        Cleaning up the bundler cache.
remote:
remote: ###### WARNING:
remote:        You have not declared a Ruby version in your Gemfile.
remote:        To set your Ruby version add this line to your Gemfile:
remote:        ruby '2.0.0'
remote:        # See https://devcenter.heroku.com/articles/ruby-versions for more information.
remote:
remote: -----> Discovering process types
remote:        Procfile declares types -> web
remote:        Default types for Ruby  -> console, rake
remote:
remote: -----> Compressing... done, 20.7MB
remote: -----> Launching... done, v11
remote:        https://staticd-testing.herokuapp.com/ deployed to Heroku
remote:
remote: Verifying deploy... done.
To https://git.heroku.com/staticd-testing.git
 * [new branch]      master -> master
```

## Finish the setup

Finish the setup visiting the `http://[YOUR_DOMAIN.TLD]/api/welcome` page with
your browser. 

**Don't forget clicking the "I'm done!" button to hide the
sensitive informations present on this page.**

