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
1. @faisalrabbani - please add a sample command that folks can copy/edit/paste

    ```
    gcloud ...
    ```

# Connect to your VM instance

1. In your local terminal run `gcloud auth login` which will kick off your browser and take you through an interactive login process
2. Set your default project, and then all your commands will run in context of that project, moving forward: `gcloud config set project $YOUR_PROJECT_ID`
3. Use `ssh` to connect directly with the VM instance you created earlier: `gcloud compute ssh jenkins --zone $YOUR_ZONE`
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