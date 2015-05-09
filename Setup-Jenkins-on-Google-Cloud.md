# Install the `gcloud` command line tool

## Mac/Linux
1. Download and install Google Cloud SDK by running the following command in your shell or Terminal:
`curl https://sdk.cloud.google.com | bash`
2. Restart your shell or Terminal

## Windows:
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
2. @faisalrabbani - please add a sample command that folks can copy/edit/paste