## Setup an LTI connection for torus development

When developing for Torus, you may encounter a situation when you need to test a new feature in course delivery. Because Torus relies on an LMS for the delivery of course content, we must use a running instance of Canvas to access this part of the system. OLI has an instance of canvas running at canvas.oli.cmu.edu for this purpose.

**Prerequisites**:
* A running Canvas Instance
* A running local torus development instance
* ngrok account and command line client installed (https://ngrok.com/)

The following steps will guide you through the setup of a canvas course and LTI connection to your local development instance.

1. In torus, create an institution by signing in to an authoring account and going to the root path (https://localhost/), click "My Institutions" and click "Add Institution". (you may also use an existing institution). Note the consumer key and shared secret, as these will be used in the following steps.
1. Use ngrok on your local development machine to tunnel localhost:4000 to a FQDN: `ngrok http 4000`. Note the https:// generated address in the console output as it will be used in the following steps.
1. Create an account on canvas, if you don't have one already. This account needs admin or instructor privileges (necessary when configuring the LTI connection).
1. Create a new course in canvas for development use with you local torus instance.
1. Create a new module in your course to hold the LTI link to torus
1. In Settings > Apps, click the "+ App" Button to configure a new LTI connection
1. Fill out the required fields, noting the following field values:
      * Name: OLI Torus Dev (this can be anything you want)
      * Consumer Key: [consumer key noted in step 1]
      *  Shared Secret: [shared secret noted in step 1]
      *  Launch URL: [using the ngrok address created in the above step, concat "/lti/basic_launch". e.g.: `https://dbb522d8.ngrok.io/lti/basic_launch`]
      *  Domain: Use hostname from ngrok address. ex: dbb522d8.ngrok.io
      *  Privacy: Public

