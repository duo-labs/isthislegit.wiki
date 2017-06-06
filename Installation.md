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

# Installing the Dashboard

The IsThisLegit dashboard is a web application that is responsible for collecting phishing reports. It is also the analyst's window into collected reports, allowing them to view, respond, and categorize reports.

## Setting up the GAE Project

### Creating the Project
The dashboard is deployed as a Google App Engine project. This means that a new GAE project will need to be created to host your instance of IsThisLegit. You can find instructions on how to do this [here](https://developers.google.com/identity/sign-in/web/devconsole-project), but we repeat them below.

To create a new project, navigate to the [Google Cloud Console](https://console.cloud.google.com).

From the project drop-down, create a new project by selecting *Create a new project.* You can call this project whatever you want, such as "isthislegit". The project ID will be provided to you.

### Setting up OAuth

### Creating a Service Account

### Deploying the Project

# Testing Everything