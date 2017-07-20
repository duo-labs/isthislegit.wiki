# Introduction
The IsThisLegit Chrome extension simply adds a button to Gmail that, when clicked, gets the email content using the Gmail API and sends it to either the IsThisLegit dashboard or an inbox of your choice.

> Note: You don't have to install the IsThisLegit dashboard to use the extension. You can simply setup the extension to forward emails to a predefined inbox if you don't want to setup the dashboard.

# Installation

There are two parts to installing the extension - deploying the extension to the webstore and pushing the extension out to your users.

## Deploying to the Webstore

For the initial release, you'll need to deploy the extension to the webstore. This may seem like a pain, but we promise it's for good reason.

Since the extension uses the Gmail API to fetch the email from the user's inbox, there has to be an OAuth app created that the user authenticates to. We _could_ setup a single application, share the client details and have everyone authenticate to that app, but that could introduce a single point of failure, and wouldn't let you control all aspects of the extension.

So, you'll first need to get your app up and running in the webstore.