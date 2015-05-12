# Install the `gcloud` command line tool

## Mac/Linux
1. Download and install Google Cloud SDK by running the following command in your shell or Terminal:
`curl https://sdk.cloud.google.com | bash`
2. Restart your shell or Terminal

## Windows
1. Download the SDK
2. Launch the downloaded GoogleCloudSDKInstaller.exe installer and follow the prompts
3. When the installation finishes, open a command prompt (cmd.exe) or the Google Cloud SDK Shell from Desktop or Start Menu

# Spin up a VM on Google Compute Engine (GCE)
1. Create an instance with following specs:

    ```
	Machine Type: n1-standard-1 (1 vCPU, 3.75 GB Memory)
	image:	ubuntu-1404-trusty-v20150316
	network: jenkins
    ```
1. Set up the following environment variables for your terminal:

    ```
    export YOUR_PROJECT_ID=<fill it in>
    export YOUR_ZONE=<fill it in>
    ```
  1. To see a list of all available zones:

    ```
$ gcloud compute zones list
NAME           REGION       STATUS NEXT_MAINTENANCE TURNDOWN_DATE
asia-east1-b   asia-east1   UP
asia-east1-c   asia-east1   UP
asia-east1-a   asia-east1   UP
europe-west1-d europe-west1 UP
europe-west1-b europe-west1 UP
europe-west1-c europe-west1 UP
us-central1-a  us-central1  UP
us-central1-b  us-central1  UP
us-central1-c  us-central1  UP
us-central1-f  us-central1  UP
```
1. @faisalrabbani - TODO: please add a sample command that folks can copy/edit/paste

    ```
    gcloud ...
    ```

# Connect to your VM instance

1. In your local terminal run `gcloud auth login` which will kick off your browser and take you through an interactive login process
2. Set your default project, and then all your commands will run in context of that project, moving forward: `gcloud config set project $YOUR_PROJECT_ID`
3. Use `ssh` to connect directly with the VM instance you created earlier: `gcloud compute ssh jenkins --zone $YOUR_ZONE`

## Install Basic Packages
1. On bare metal we will need some basic packages to start us off:

    ```
    sudo apt-get install curl 
    sudo apt-get install git
    ```

## Install `gcloud` on your VM

Use `ssh` to connect directly with the VM instance
1. Install gcloud:
  * `export CLOUDSDK_PYTHON_SITEPACKAGES=1; export CLOUDSDK_CORE_DISABLE_PROMPTS=1; curl -s https://sdk.cloud.google.com | bash`
2. Reload the shell session:
  * `source ~/.bashrc`
3. Make sure the tool was installed:
  * `which gcloud`
4. Setup authentication and provide the VM's gcloud tool with the proper permissions
  * `gcloud auth login –no-launch-browser`
    1. This will pause and give you a code which you can copy
    1. Paste it into a browser on your local machine and perform the authentication there
    1. Copy the final string from your browser back and paste it into the paused screen on the VM and then hit enter ... your authentication is done.
    1. Once authenticated in this way, the machine keeps the credentials until you change them.
## Setup Jenkins
  * If worried about losing the info from the above process (can’t think of a reason right now) ... then once the steps are done, save these files from the VM: `~/.config/gcloud/properties` and `~/.config/gcloud/credentials` locally. Then those can reused later as needed.
    * For example, if you are using `Codeship` instead of `Jenkins`, then those files can be created on every build via a one-line echo command in the setup part of the workflow.

      ```
echo '{ "data": [...], "file_version": 1}' > ~/.config/gcloud/credentials
cat ~/.config/gcloud/credentials # proof that this was done right
echo -e '[core]\naccount = pulkitsinghal@gmail.com' > ~/.config/gcloud/properties
cat ~/.config/gcloud/properties # proof that this was done right
      ```
5. Verify credentials setup
  * gcloud compute instances list --project $YOUR_PROJECT_ID
  * it should show some results if you've setup the credentials properly
6. @faisalrabbani - TODO: What do use to copy the bits from jenkins machine to another one? Do you use `gcloud` or `scp`? Whichever one you use, create a separate section with instructions on how to move the bits to another machine in the sections below. Don't overwrite existing instructions though.

1. Install

    ```
wget -q -O - http://pkg.jenkins-ci.org/debian/jenkins-ci.org.key | sudo apt-key add -
sudo sh -c 'echo deb http://pkg.jenkins-ci.org/debian binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install jenkins
    ```
2. Change Port: run `vim /etc/default/jenkins` and edit the file as follows:

    ```
    # port for HTTP connector (default 8080; disable with -1)
    HTTP_PORT=9090
    ````
3. Start Jenkins: run `sudo /etc/init.d/jenkins start`
4. Setting Security
  1. Go to the `Configure Global Security` screen (http://server/jenkins/configureSecurity/) and choose `enable security`. An alternate URL to try is http://server:8080/configureSecurity
  1. Select `Jenkins's own user database` as the security realm. 
  1. Place a check mark next to `Allow users to sign up`
  1. Select `Matrix-based security` as the authorization
  1. Give anonymous user the read access or uncheck all. 
  1. In the text box below the table, type in your user name (you'd be creating this later) and click "add"
  1. Give yourself a full access by checking the entire row for your user name
  1. Scroll all the way to the bottom, click `save`
  1. The configuration should look like the picture below:
    1. @faisalrabbani - TODO: add the image here
  1. At this point you will be take back to the top page, and Jenkins is successfully secured.
5. Restart Jenkins: run `service jenkins restart` or `/etc/init.d/jenkins start`
6. Now you need to create an user for yourself
  1. click `login` at the top right portion of the page
  1. Choose `create an account`
  1. Use the username you've used in the above step and fill in the rest
7. If everything works smoothly, you are now logged on as yourself with full permissions.

## Jenkins Plugins
1. Install a plugin so that we can publish Over SSH
  1. Find Plugin Publish over SSH and install it without restarting jenkins. ex: https://<jenkins-server>/pluginManager/available
2. Configuring SSH Servers
  1. `Jenkins > Configure System` ex: `https://<jenkins-server>.shoppinpal.com/configure`
  1. In `Publish Over SSH` add `SSH Server`
  1. Select server Name
  1. Hostname, IP, Domain
  1. User who will be running shell script
    1. @faisalrabbani - TODO: provide suggestions here on why it makes sense to run as `root` or someone else
  1. Leave remote directory blank we use it if are to move artifacts automatically. 
  1. In advanced setting check `Use password authentication, or use a different key` and give user password or key.
  1. Test Connection
  1. @faisalrabbani - TODO: add the image here - please make sure that any sensitive info is not displayed or is blurred out

# Setup NodeJS
1. Install PPA
  1. You need to install the PPA in order to get access to its contents:
    * `curl -sL https://deb.nodesource.com/setup | sudo bash -`
2. Install NodeJS:
  * `sudo apt-get install nodejs`
3. Install build-essential: `sudo apt-get install build-essential`
4.  Confirm Installation

    ```
    # Confirm node and npm installations
    node -v
    npm -v
    ```
5. Install `forever` module:
  * `npm install forever -g`

# Setup Ruby
1. Update packages:
  * `sudo apt-get update`
2. Install RVM:
  * `\curl -L https://get.rvm.io | bash -s stable`
3. Add GPG signature:

    ```
    sudo gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
    \curl -L https://get.rvm.io | bash -s stable
    source /etc/profile.d/rvm.sh
    rvm requirements
   ```
   @faisalrabbani - TODO: please review if the code block above is accurate, the syntax seems a bit off to me, but that's just a gut feeling
4. Install Ruby:
  * `rvm install ruby`
5. Set Default:
  * `rvm use ruby --default`
5. Install RubGems:
  * `rvm rubygems current`
5. Install Rails:
  * `gem install rails`

# Configure a build

## Create Jenkins Job

1. Create a new job. The link to get started looks something like: `https://<jenkins-server>/view/All/newJob`
1. Type: `free style`
1. Check `This build is parameterized`
  1. Add `String Parameter`
  2. Name: `VM_EXTERNAL_IP`
  3. Default Value: `<jenkins-server>`
    * ex: `jenkins-staging.shoppinpal.com`
1. In `Source Code Management` choose `Git`
  1. Repository URL: `https://github.com/ShoppinPal/warehouse`
  2. Branch: `develop`
  3. Repository Browser select `AUTO`
1. In `Build Triggers` check `Build when a change is pushed to GitHub`
1. In `Build` Add Build Step `Execute Shell` and give following commands as build steps
  1. @faisalrabbani - TODO: Is there a way to save the super long `echo` string as an environment variable and then spit it out like so: `echo -e $STAGING_CONFIG` in the build?
  1. @faisalrabbani - TODO: Is there some way to setup variable in Jenkins so that only the admin you created them can see the values but other jenkins users can still use them in their builds?
  1. @faisalrabbani - TODO: Please parameterize the following: `IW_STOCK_ORDER_WORKER_NAME, IW_OAUTH_TOKEN, IW_URL, VEND_CLIENT_ID, VEND_CLIENT_SECRET, VM_EXTERNAL_PORT` and update the `echo blah blah` string to make use of those variables ... both here in the docs and in the actual jenkins build

    ```
# sanity check VM_EXTERNAL_IP by spitting it out in the logs 
echo $VM_EXTERNAL_IP

# add a configuration file which should never be checked in to source
# rather it should be controlled by the build process, like we do here
echo '{ "restApiRoot": "/api", "host": "0.0.0.0", "port": 3000, "aclErrorStatus": 403, "remoting": { "json": { "limit": "50mb" } }, "site": { "baseUrl":"https://'"${VM_EXTERNAL_IP}"':3000", "proxyUrl": "" }, "logging": { "console": true, "file": false }, "prestashop":{ "apiKey":"" }, "vend":{ "auth_endpoint":"https://secure.vendhq.com/connect", "token_service":".vendhq.com/api/1.0/token", "client_id":"<secret>", "client_secret":"<secret>" }, "ironWorkersUrl":"https://worker-aws-us-east-1.iron.io:443/2/projects/<secret>/tasks/webhook", "ironWorkersOauthToken":"<secret>", "stockOrderWorker":"<secret>" }' > server/config.staging.json

# sanity check configuration by spitting it out in the logs
cat server/config.staging.json

# install dependencies
npm install
npm install grunt-cli
npm install bower
node_modules/bower/bin/bower install

# use the "grunt" tool to perform a build that prepares the bits,
# that may be deployed to a "staging" environment
node_modules/grunt-cli/bin/grunt deploy:staging
    ```
1. Add `Post-build Actions` as `Send build artifacts over ssh`
1. Select the ssh server where your application should be deployed
1. Provide the following `Exec Commands` and leave rest of the fields empty:

    ```
rm -r /apps/warehouse
cp -r /var/lib/jenkins/workspace/warehouse /apps
cp /data/seed.json /apps/warehouse/server/boot/
chown -R jenkins:jenkins /apps/
if forever list | grep '/apps/warehouse/server/server.js' ; then
    forever stop /apps/warehouse/server/server.js
fi
DEBUG=shoppinpal:*,boot:create-model-instances,boot:create-role-resolver,common:models:* forever start /apps/warehouse/server/server.js
    ```
1. Save Job