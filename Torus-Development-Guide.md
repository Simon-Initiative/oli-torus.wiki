## Setting up an LTI connection for torus development

When developing for torus, you may encounter a situation when you need to test a new feature in course delivery. Because torus relies on an LMS for the delivery of course content, we must use something like Canvas to access this part of the system.

**Prerequisites**:
* A running Canvas Instance
* A running local torus development instance
* ngrok account and command line client installed (https://ngrok.com/)

The following steps will guide you through the setup of a canvas course and LTI connection to your local development instance.

1. In torus, create an institution by signing in to an authoring account and going to the root path (https://localhost/), click "My Institutions" and click "Add Institution". (you may also use an existing institution). Take note of the consumer key and shared secret, these will be used in the following steps.
1. Use ngrok on your local development machine to tunnel localhost:4000 to a FQDN: `ngrok http 4000`. Take note of the generated https:// address in the console output, it will be used in the following steps.
1. Create an account on canvas, if you don't have one already. This account will need admin or instructor privileges (depending on your canvas configuration, admin privileges might be necessary when configuring an LTI connection).
1. Create a new course in canvas for development use with your local torus instance.
1. Create a new module in your course to hold the LTI link to torus
1. In Settings > Apps, click the "+ App" Button to configure a new LTI connection
1. Fill out the required fields, noting the following field values:
      * Name: OLI Torus Dev (this can be any value you want, but will be referred to as this in the remaining steps)
      * Consumer Key: [consumer key noted in step 1]
      *  Shared Secret: [shared secret noted in step 1]
      *  Launch URL: [using the ngrok address noted in step 2, concat "/lti/basic_launch". e.g. `https://dbb522d8.ngrok.io/lti/basic_launch`]
      *  Domain: Use hostname from ngrok address. e.g. `dbb522d8.ngrok.io`
      *  Privacy: Public
1. Return to your previously created module, and beneath View Progress / + Module, click the + button.
1. Change "Add Assignment..." to "Add External Tool" and select the app configured in the previous step (OLI Torus Dev). Then click "Add Item"
1. Click the link with your tool name (OLI Torus Dev) and verify the LTI launch succeeds. The tool configuration process is now complete and the remaining steps can be performed simply from an instructor's standpoint.
1. You will be presented with the course configuration page from your local torus instance. You can select any of the options here, but the most straight forward option is to click "Link Account" and login when prompted using your local torus authoring credentials.
1. Continue through the course section setup process by selecting the publication you wish to use. If you want to first publish some material from authoring, you can go to your project in the authoring view and publish your changes then when return to the configure section page from canvas (make sure you reload the page), you will now see your publish project as an option.
1. Once a section has been created you may now access the material by logging into canvas and accessing through the LTI app. Be sure to publish the course in canvas if you wish to view the content as a student.
