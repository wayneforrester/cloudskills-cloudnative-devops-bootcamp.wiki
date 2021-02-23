_February 17th, 2021_

## Lecture

The main content for this weeks lecture covered core developer theory for DevOps and how to code like a developer.
 
Important to set up billing alerts so that we are not hit with any unwanted surprises.
Tip: Go for monthly.

AWS: Cost Management > Budgets > Create a budget
* Created Month Billing Budget of $30.

Azure: Cost Management + Billing > Cost management > Budgets > Add new budget
* Created Month Billing Budget of $30 with an alert at 90%.

Setting up Azure CLI and AWS CLI
* Command line tools are needed for authentication to. and working with both Azure and AWS from the local computer.
* Azure CLI: 
  * [Install Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli)
  * To authenticate to Azure from the console: 
    ```Pwsh
    Connect-AzAccount
    ```
* AWS CLI:
  *	[Install AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html)
  *	To configure the ASW user account details and set your default region from the console: 
    ```Pwsh
    aws configure
    ```

Developer Theory

* Immutable
  * Immutable == Unchangeable. State cannot be changed. 
  * You can sort of change the code.
  * Terraform - provides state for your resources.
* Mutable
  * Mutable == Mutable objects can change. 
  * Change the code all you want and the environment stays the same. Ansible.
* Great vid going over Mutable v Immutable:
    [Mutable vs Immutable Infrastructure](https://www.hashicorp.com/resources/what-is-mutable-vs-immutable-infrastructure)
		
* Declarative
  * Describe the outcome.
  * Tell me what to do, not how to do it (Terraform, CloudFormation, Go).
* Imperative:
  * Explicit instructions.
  * Tell me how to do it (Java, C#, C++).
* Python is an example of a language that is both declarative and imperative.

* Examples of Imperative and Declarative code:
 ![Imperative vs. Declarative](https://github.com/wayneforrester/cloudskills-cloudnative-devops-bootcamp/blob/main/docs/images/imparative-v-declarative.png)

* Object Oriented (OOP)
	* Defining classes, objects of those classes, and methods.
	* Structure software/code into reusable, simple pieces of code.
	* Like an architectural blueprint.
	* Class = definition of an object, has attributes.
* Functional programming
  * Like a mathematical function.
	* Solution to a problem that’s easy to express in a function.
	* AI
	* Rules getting broken up into functions, PS functions, python functions, Go functions, etc.
	* Function performs an operation/calculation.
* Procedural programming
	* A set of steps.
  * Divide a process into procedures.

* Idempotence
  * Make the same call without the result changing.
  * Making multiple, identical request has the same effect as a single request.

* Testing Code - testing what you are doing is crucial!
  * Unit Tests:
	  * Test a specific unit of functionality e.g. a function that adds 2 + 2, unit test will check for output of 4.
  * Mock Tests:
	  * Approach to unit testing.
	  * Allows you to make assertions - checking variable types or correct outputs when setting a value/variable.
	  * Like a confirmation.
  * Regression Test:
	  * Test to confirm a recent change to code hasn’t affected existing features.
	  * Used a lot in QA scenario.
  * Linting:
	  * Checking code for syntax correctness.
	  * Is a static code analysis tool used to flag programming errors, bugs, stylistic errors, and suspicious constructs.
  * PowerShell uses Pester for testing
  * Python - assertions.
  * Always want to test the little things and the big things - test everything possible.
  * Test driven development:
	  * Write tests for code before the actual code.

## Labs

The the lab files and code notes for this weeks labs can be found at [Week 2 Scripting Like A Developer](https://github.com/wayneforrester/cloudskills-cloudnative-devops-bootcamp/tree/main/week-2-script-like-a-developer).

### Project 1: Setting up a dev environment

Install and setup VS Code - I already had VS Code setup for PowerShell and Python.

Getting started tips:
* Add VS Code to path during install.
* Key Extensions for this weeks labs:
  * PowerShell from Microsoft.
  * Python from Microsoft.
* VS Code Themes: 
  * Good resource for additional themes: [vscodethemes.com](https://vscodethemes.com/)
  * Or search Extensions in VS Code side bar.
  * Currently using: Winter is Coming (Dark Black).

GitHub Codespaces:
* Provides a cloud based instance of VS Code that is running in a Linux container.
* [Codespaces signup](https://github.com/features/codespaces/signup)
* Have previously requested access but still not enabled for my account.

### Project 2: Reusable and clean Python code

In this lab we wrote some reusable and clean python code to deploy an AWS 3S bucket. Buckets are containers for data stored in S3. 

It is important to configure VS Code to use the correct Python interpreter. A good turorial for setting up VS Code for Python can be found [here](https://code.visualstudio.com/docs/python/python-tutorial#_prerequisites).
Once VS Code has the correct interpreter set, you can run PIP directly form the integrated terminal. PIP is the Python package manager.

To work with AWS from Python you need to install boto3 which is the AWS SDK for Python. Docs for boto can be found [here](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html).

To run the python code to create a bucket resource:
```Pwsh
Python3 ./s3bucket.py cloudskills101
```

### Project 3: Reusable and clean PowerShell code

In this lab we created a PowerShell script which creates a new resource group in Azure.

Key items included in the script were:
* Code wrapped in a function so script can be used as a cmdlet.
* Use of mandatory params to specify resource group and location.
* Splatting to pass multiple arguments to the New-AzResourcGroup cmdlet.

To run code from your local machine you need to first authenticate to Azure from the CLI:
```Pwsh
Connect-AzAccount
```

### Project 4: Linting in PowerShell and Python

Linting is a process of confirming code meets best practice.

Pylint for python linting:
* Gives a score based on how your code matches up to best practice.

PowerShell uses PSScriptAnalyzer for linting:
* Can be run against a script/s to show rules that are not met.
* Get in the habit of running PSScriptAnalyzer against all scripts and fixing all issues detected.

### Project 5: Testing in PowerShell and Python

This lab focused on unit testing code.

PowerShell uses Pester for its testing framework. Need to install Pester on Mac from PSGallery. This will install Pester v5, it is recommended to also upgrate the built in version 3 of Peater which ships with Windows PowerShell:
```Pwsh
Install-Module -Name Pester
```

See the Pester quick start guide for further details on Pester 5 and its usage: [Pester Quick Start](https://pester.dev/docs/quick-start)

Describe = testing function
Should -Be like an equal (=)

For futher reference check [The Pester Book](https://leanpub.com/pesterbook) by Adam Bertram at Leanpub.

Python unit testing uses the unittest python package:
To use in Python code need to make this modlue available with:
Import unittest

Good practice to test the data type.
Shouldn't be importing a test, need to just the test as standalone.

### Project 6: Documenting Code

Use the Readme.md for documentation of code and what is contained in your repo. This is markdown file that used to create the content.

Some tips for creating your documention are:
* Give a good description and advise of the current status of the project.
* Explain what the code is used for and how it is used.
* Show some examples to let people know what is going on.
* Three backticks with code descriptor (eg: ```Pwsh) will code-ify the included code.
* It is also a good idea to include some testing.
* At the end of the document add the project contributor as it is important to know who is working on the code so people can reach out to them if needed.
