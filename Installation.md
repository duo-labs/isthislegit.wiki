IsThisLegit contains two parts: the client and the dashboard. These install docs will help you get up and running with both parts of IsThisLegit.

> Note: You don't have to install the IsThisLegit dashboard to use the extension. You can simply setup the extension to forward emails to a predefined inbox if you don't want to setup the dashboard.

<p align="center">
<img src="https://i.imgur.com/imUNYn9.png" width="400">
</p>

# Installation

There are two parts to installing the extension - deploying the extension to the webstore and pushing the extension out to your users.

## Cloning the Repo

The first step to setting up the project is to clone the repo from Github. You can do this using the following command:

```
git clone https://github.com/duo-labs/isthislegit.git
```

This will clone the contents of the repo into a folder called `isthislegit`.

Next, you need to install the needed Python dependencies. It's recommended to install them to a local `lib/` folder so that Google App Engine can use them when the project is uploaded. You can do that with this command after you `cd` into the `isthislegit` folder:

```
pip install -r requirements.txt -t lib/
```

## Installing the Dashboard

The IsThisLegit dashboard is a web application that is responsible for collecting phishing reports. It is also the analyst's window into collected reports, allowing them to view, respond, and categorize reports.

### Setting up the GAE Project

#### Creating the Project

The dashboard is deployed as a Google App Engine project. This means that a new GAE project will need to be created to host your instance of IsThisLegit. You can find instructions on how to do this [here](https://developers.google.com/identity/sign-in/web/devconsole-project), but we repeat them below.

To create a new project, navigate to the [Google Cloud Console](https://console.cloud.google.com/).

From the project drop-down, create a new project by selecting _Create a new project_. You can call this project whatever you want, such as "isthislegit". The project ID will be provided to you.

#### Deploying the Project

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

## Installing the Extension

The client's job is to make it easy for users to report phishing emails to administrators. This means giving easy usability and sending the email where admins want it to go, whether that's the IsThisLegit dashboard or a mailbox managed by the security team.

For this initial release, IsThisLegit is integrated with Gmail through a Chrome Extension. One of our highest priority next steps is to create and release clients for other major mail providers like Office 365 and Outlook.

The IsThisLegit Chrome extension simply adds a button to Gmail that, when clicked, gets the email content using the Gmail API and sends it to either the IsThisLegit dashboard or an inbox of your choice.

### Deploying to the Webstore

For the initial release, you'll need to deploy the extension to the webstore. This may seem like a pain, but we promise it's for good reason.

Since the extension uses the Gmail API to fetch the email from the user's inbox, there has to be an OAuth app created that the user authenticates to. We _could_ setup a single application, share the client details and have everyone authenticate to that app, but that could introduce a single point of failure, and wouldn't let you control all aspects of the extension.

So, you'll first need to get your app up and running in the webstore.

<coming soon>

After you have your client ID setup, you'll need to add the OAuth details to your manifest. Simply open up the `manifest.json` file in a text editor and add the following to the end (don't forget to put a comma after the `permissions` block!):

```
"oauth": {
    "client_id": "YOUR CLIENT ID",
    "scopes": [
        "https://www.googleapis.com/auth/gmail.modify",
        "https://www.googleapis.com/auth/gmail.send"
    ]
}
```

Then, zip up the extension and re-upload to the webstore and you should be good to go!