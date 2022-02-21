# Overview
There are many ways to structure your own instance of Torus in a production setting. This guide will outline a simple, single-app server method for getting a production instance of torus up-and-running on a linux environment of your choice. These instructions are geared specifically for and tested on Amazon Linux 2/RHEL 7 linux machine, but should be easily adaptable to other distros such as Debian or Ubuntu.

If this all seems a bit too technical and you just want to use or try out Torus without maintaining all the infrastructure, check out the Open Learning Initiative's production instance at [proton.oli.cmu.edu](https://proton.oli.cmu.edu) where you can easily get started by creating an authoring account for free.

# Prerequisites

Torus requires a few services that are necessary for it to run, the setup of which however is mostly outside the scope of this guide. The following list outlines these prerequisite services and how they should be configured for Torus:

1. VPS (e.g. AWS, Azure, DigitalOcean, Self-hosted) linux server with SSH access
   * Torus requires NodeJS 15+ to be installed on the deployment machine. If `node` is not available in the torus path, you can use the `NODE_PATH` environment variable to configure the path.
2. S3-Compliant bucket (e.g. AWS S3, Backblaze B2, Self-hosted MinIO), public read-accessible
   - Torus will need the **Access Key ID** and the **Secret Access Key** for writable access
   - Access: **Public**, Block *all* public access: **Off**
   - Bucket Policy: (replace `<bucket_name>` with the name of your bucket)
     ```
     {
         "Version": "2012-10-17",
         "Statement": [
             {
                 "Sid": "PublicRead",
                 "Effect": "Allow",
                 "Principal": "*",
                 "Action": "s3:GetObject",
                 "Resource": "arn:aws:s3:::<bucket_name>/*"
             }
         ]
     }
     ```
   - Cross-origin resource sharing (CORS):
     ```
     [
         {
             "AllowedHeaders": [
                 "*"
             ],
             "AllowedMethods": [
                 "GET"
             ],
             "AllowedOrigins": [
                 "*"
             ],
             "ExposeHeaders": []
         }
     ]
     ```
3. Postgres 9 or later, network accessible from the VPS/server
   - Torus will need a database **db_username** and **db_password** to access the database. In order to programmatically initialize the database this user should have database create permissions.


# Getting Started

## Torus User and Directory
Once you have provisioned a linux server, it is recommended you set up a specific user and directory from which to deploy Torus. This guide will assume a user `torus` and a directory `/torus` from where the app will be deployed.

## Configuration
Get started by opening an SSH session and configuring Torus env.

```
cd /torus
vim oli.env
```

This file will define the necessary configs for torus to run and can also be used to modify various other aspects of the system. Make sure to replace any values in `<brackets>` below. At a minimum, this file should contain:
```
## default administrator
ADMIN_EMAIL=<admin@example.edu>
ADMIN_PASSWORD=<admin password>

## public host name
HOST=<torus.example.edu>

## Used to specify which port to expose the http server on, but doesnt affect the public url.
## useful for when you are using a proxy and need to run torus on a specific port without changing the
## public url
HTTP_PORT=80

## Database url with credentials
DATABASE_URL=ecto://<db_username>:<db_password>@postgres/oli

## Email sending
EMAIL_FROM_NAME="OLI Torus"
EMAIL_FROM_ADDRESS="no-reply@example.edu"
EMAIL_REPLY_TO=<admin@example.edu>

## Amazon AWS S3 and SES email services
AWS_ACCESS_KEY_ID=<your_aws_access_key>
AWS_SECRET_ACCESS_KEY=<your_aws_secret_access_key>
AWS_REGION=<your_aws_region>

## S3 storage service config used for storing and serving media
S3_MEDIA_BUCKET_NAME=<your_s3_media_bucket_name>
MEDIA_URL=<your_s3_media_bucket_url.s3.amazonaws.com>

## Google recaptcha key and secret
RECAPTCHA_SITE_KEY=<your_recaptcha_site_key>
RECAPTCHA_PRIVATE_KEY=<your_recaptcha_private_key>

## Secret key base
## A random 64 byte string. You can generate one by calling: mix phx.gen.secret
# SECRET_KEY_BASE=<your_secret_key_base>

## Live view salt
## A random 64 byte string. You can generate one by calling: mix phx.gen.secret
# LIVE_VIEW_SALT=<your_liveview_salt>

```
For more configuration variables, see [oli.example.env](https://github.com/Simon-Initiative/oli-torus/blob/master/oli.example.env).

# Deploying a Torus Release

Torus releases are built automatically on each new commit to master. These prebuilt releases are created specifically for Amazon Linux 2, but Torus can also be built for any other platform using the [Building Releases and Production Deployments](https://github.com/Simon-Initiative/oli-torus/wiki/Building-Releases-and-Production-Deployments) guide and continuing at Step 2.

## Using a Prebuilt Release with Amazon Linux 2/RHEL (Recommended)
1. Download a prebuilt release by first identifying the version number and first 7 digits of the release SHA you wish to deploy. These can be found on the [releases page](https://github.com/Simon-Initiative/oli-torus/releases) on the left side of each release (recommended), or alternatively for unstable bleeding-edge builds the [master commit history](https://github.com/Simon-Initiative/oli-torus/commits/master) can be used in combination with whichever version is set in mix.exs for that particular commit.
```
RELEASE_VERSION=0.18.3
RELEASE_SHA=c9d615b

# fetch the release package from the official torus builds S3 bucket
curl --fail -L https://oli-torus-releases.s3.amazonaws.com/oli-${RELEASE_VERSION}-${RELEASE_SHA}.zip -o 
oli-${RELEASE_VERSION}-${RELEASE_SHA}.zip

# unzip release
unzip $BUILD_NAME.zip -d oli
chmod -R +x ./oli

# cleanup release zip
rm -rf ./$BUILD_NAME.zip
```

2. Import configs
```
set -a; source ./oli.env
```

3. Initialize the Database
```
./oli/bin/oli eval "Oli.ReleaseTasks.setup()"
```

4. Start Torus
```
./oli/bin/oli start
```

# HAProxy Configuration and SSL

Torus can either be configured to terminate SSL certificates using `SSL_CERT_PATH ` and `SSL_KEY_PATH ` or can be hosted behind a proxy. The most flexible and straightforward solution is to configure Torus behind a proxy using the `HTTP_PORT` config set to whichever port you intend to point to from your proxy. You can also [setup LetsEncrypt certbot](https://www.digitalocean.com/community/tutorials/how-to-secure-haproxy-with-let-s-encrypt-on-centos-7) to automatically renew SSL certificates before they expire. For example, with `HTTP_PORT=8080` set in `oli.env`, your HAProxy `haproxy.cfg` might look something like this:

```
global
    # SSL options
    ssl-default-bind-ciphers AES256+EECDH:AES256+EDH:!aNULL;
    tune.ssl.default-dh-param 4096

defaults
    mode http
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms
    option forwardfor

    # never fail on address resolution
    default-server init-addr last,libc,none

frontend http
    bind *:80
    mode http

    # if this is an ACME request to proof the domain owner, then redirect to certbot server
    acl is_acme_challenge path_beg -i /.well-known/acme-challenge/

    redirect scheme https code 301 if !is_acme_challenge !{ ssl_fc }

    use_backend letsencrypt if is_acme_challenge

frontend https
    bind *:443 ssl crt /etc/haproxy/certs/ no-sslv3 no-tls-tickets no-tlsv10 no-tlsv11
    http-response set-header Strict-Transport-Security "max-age=16000000; includeSubDomains; preload;"

    acl no_server nbsrv(www) lt 1
    use_backend maintenance if no_server

    default_backend www

backend letsencrypt
    server letsencrypt 127.0.0.1:54321

backend www
    server www 127.0.0.1:8080 check
    http-request add-header X-Forwarded-Proto https if { ssl_fc }

```

# Firewall Configuration

If your server has a firewall, be sure to open the necessary tcp ports. If using HAProxy, these will probably be 80/tcp and 443/tcp. If using a load balancer and you have `HTTP_PORT` configured, then that should be the port you expose.

For example, on Amazon Linux 2/RHEL 7
```
sudo firewall-cmd --zone=public --add-port=80/tcp --add-port=443/tcp --permanent 
sudo firewall-cmd --reload
```