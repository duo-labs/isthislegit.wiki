# What is an "Action"?

You'll recall from the previous section that IsThisLegit has the concept of Rules that are matched against an email report once it's submitted. Rules have both conditions (what to match on) and actions (what to do when the condition matches).

Actions can do _anything_ - they're just Python code. IsThisLegit comes with a couple of helpful pre-built actions  but the real power comes from developing custom actions. This section will show how easy it is to create your own actions in IsThisLegit by creating a new action that submits all URLs found to VirusTotal and updates the report classification accordingly.

> _Note: There will be an official VirusTotal integration built into IsThisLegit soon._

# Creating the VirusTotal Action

The basic steps to create a new action are:

* Create actual action class
* Import the class

Custom actions live in the `actions/` directory. To create a new action, first create a new file in this folder called `virustotal.py`.

Every action should subclass the `BaseAction` class found in `actions/action.py`. To subclass `BaseAction`, you need to provide a few attributes (as shown below) and implement the `execute()` function, which has the following signature:

```def execute(report, options)```

The `report` argument is the actual `models.EmailReport` instance for the submitted email report. The `options` argument is a dict containing the options submitted to the action. For example, for our action that classifies reports, the options would include the new classification.

With that, let's start building our action.

We can start with some simple boilerplate code for our class:

```python
from actions.action import BaseAction

class VirusTotalAction(BaseAction):
    '''
    Coming soon
    '''

_Coming Soon_