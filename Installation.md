Installation of IsThisLegit is divided into two parts:

* Installation of the Dashboard
* Installation of the Chrome Extension

This guide assumes you are an [administrator](https://support.google.com/a/answer/6208960?hl=en) of your organization using G Suite. Throughout this guide, we'll see how an organization, Example Org (example.com) would install IsThisLegit.

# Cloning the Repo

The first step to setting up the project is to clone the repo from Github. You can do this using the following command:

```
git clone https://github.com/duo-labs/isthislegit.git
```

This will clone the contents of the repo into a folder called `isthislegit`.

Next, you need to install the needed Python dependencies. It's recommended to install them to a local `lib/` folder so that Google App Engine can use them when the project is uploaded. You can do that with this command after you `cd` into the `isthislegit` folder:

```
pip install -r requirements.txt -t lib/
```

# Installing the Dashboard

The IsThisLegit dashboard is a web application that is responsible for collecting phishing reports. It is also the analyst's window into collected reports, allowing them to view, respond, and categorize reports.

## Setting up the GAE Project

### Creating the Project
The dashboard is deployed as a Google App Engine project. This means that a new GAE project will need to be created to host your instance of IsThisLegit. You can find instructions on how to do this [here](https://developers.google.com/identity/sign-in/web/devconsole-project), but we repeat them below.

To create a new project, navigate to the [Google Cloud Console](https://console.cloud.google.com).

From the project drop-down, create a new project by selecting *Create a new project.* You can call this project whatever you want, such as "isthislegit". The project ID will be provided to you.

## Deploying the Project

It's recommended to deploy the project using the Google Cloud SDK. You can do this using the `gcloud` tool available for your platform.

When the tool is installed and the SDK is setup, setup a new configuration using the following commands:

```
gcloud config configurations create isthislegit-dev
gcloud config configurations activate isthislegit-dev
gcloud config set project isthislegit-XXXXXX
```

To deploy the app, you will need to authorize `gcloud` to use your Google Account. It's very likely you did this when setting up the `gcloud` tool the first time, but if you haven't done this before you can authorize an account by running `gcloud auth`.

Next you need to deploy the application to GAE. You can do this using the command `gcloud app deploy app.yaml index.yaml`

The project should be active! You can navigate to the project using `gcloud app browse`.

**Note: It takes a few minutes for GAE to setup the Datastore indexes used by IsThisLegit. If you get HTTP 500 errors, give it a few minutes and try again.**

## Creating a Service Account
We're almost done! The last step is to setup is to setup the service account which is used to fetch email, and more.

After deploying your app to GAE, a built-in service account was created. We need to delegate this account to have access to certain user data in G Suite. You can find more information about G Suite Domain-Wide Delegation of Authority [here.](https://developers.google.com/admin-sdk/directory/v1/guides/delegation). The relevant steps are:

In the Google Cloud Console, navigate to *IAM & Admin > Service Accounts* and locate the "App Engine default service account". Edit this account and click "Enable G Suite Domain-wide Delegation".

You'll also need to create a key pair for the service account so it can hit Google API's. *This key pair shouldn't be shared with anyone.* You can create this key pair by selecting "Create key" in the navigation that appears when hovering over your service account. Select "JSON" as the type and click "Create".

This downloaded file should be renamed to `service_account_key.json` and moved into the root of the `isthislegit` repo folder.

You can find more information about service accounts and how to create key pairs [here](https://developers.google.com/identity/protocols/OAuth2ServiceAccount).

To setup the domain wide delegation, we'll need the client ID for the client that was just created for use with the service account. Back on the service account app engine page, click the link for "View Client ID" under the "Options" column.

Back in your G Suite admin console, perform the following steps:

1. Select Security from the list of controls. If you don't see Security listed, select More controls from the gray bar at the bottom of the page, then select Security from the list of controls.
2. Select Advanced settings from the list of options.
3. Select Manage API client access in the Authentication section.
4. In the Client name field enter the service account's Client ID that we copied earlier.
5. In the One or More API Scopes field enter the following: `https://www.googleapis.com/auth/gmail.readonly`
6. Click the Authorize button.

# Testing Everything