_February 17th, 2021_

## Lecture

The main content for this weeks lecture covered core developer theory for DevOps and how to code like a developer.
 
Important to set up billing alerts so that we are not hit with any unwanted surprises.
Tip: Go for monthly.

AWS: Cost Management > Budgets > Create a budget
* Created Month Billing Budget of $30.

Azure: Cost Management + Billing > Cost management > Budgets > Add new budget
* Created Month Billing Budget of $30 with an alert at 90%.

Setting up Azure CLI and AWS CLI:
* Command line tools are needed for authentication to, and working with, both Azure and AWS from the local computer.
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

### Developer Theory

* Immutable:
  * Immutable == Unchangeable. State cannot be changed. 
  * You can sort of change the code.
  * Terraform - provides state for your resources.
* Mutable:
  * Mutable == Mutable objects can change. 
  * Change the code all you want and the environment stays the same. Ansible.
* Great vid explaining [Mutable vs Immutable Infrastructure](https://www.hashicorp.com/resources/what-is-mutable-vs-immutable-infrastructure)
		
* Declarative:
  * Describe the outcome.
  * Tell me what to do, not how to do it (Terraform, CloudFormation, Go).
* Imperative:
  * Explicit instructions.
  * Tell me how to do it (Java, C#, C++).
* Python is an example of a language that is both declarative and imperative.

Examples of Imperative and Declarative code:
 ![Imperative vs. Declarative](https://github.com/wayneforrester/cloudskills-cloudnative-devops-bootcamp/blob/main/docs/images/imparative-v-declarative.png)

* Object Oriented (OOP):
	* Defining classes, objects of those classes, and methods.
	* Structure software/code into reusable, simple pieces of code.
	* Like an architectural blueprint.
	* Class == definition of an object, has attributes.
* Functional programming:
  * Like a mathematical function.
	* Solution to a problem that’s easy to express in a function.
	* AI
	* Rules getting broken up into functions, PS functions, python functions, Go functions, etc.
	* Function performs an operation/calculation.
* Procedural programming:
	* A set of steps.
  * Divide a process into procedures.

* Idempotence:
  * Make the same call without the result changing.
  * Making multiple, identical request has the same effect as a single request.

* Testing Code - testing what you are doing is crucial!
  * Unit Tests:
	  * Test a specific unit of functionality e.g. in a function that adds 2 + 2, a unit test would check for output of 4.
  * Mock Tests:
	  * Approach to unit testing.
	  * Allows you to make assertions - checking variable types or correct outputs when setting a value/variable.
	  * Like a confirmation.
  * Regression Test:
	  * Test to confirm a recent change to code hasn’t affected existing features.
	  * Used a lot in QA scenarios.
  * Linting:
	  * Checking code for syntax correctness.
	  * Is a static code analysis tool used to flag programming errors, bugs, stylistic errors, and suspicious constructs.
  * PowerShell uses Pester for testing.
  * Python uses assertions with the unittest package.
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
  * [PowerShell Extension from Microsoft](https://marketplace.visualstudio.com/items?itemName=ms-vscode.PowerShell).
  * [Python Extension from Microsoft](https://marketplace.visualstudio.com/items?itemName=ms-python.python).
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
Once VS Code has the correct interpreter set, you can run PIP directly from the integrated terminal. PIP is the Python package manager.

To work with AWS from Python you need to install boto3 which is the AWS SDK for Python. Docs for boto can be found [here](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html).

The code written to create the AWS bucket:

```Python
import sys
import boto3

try:
    def main():
        create_s3bucket(bucket_name)

except Exception as e:
    print(e)

def create_s3bucket(bucket_name):
    s3_bucket=boto3.client(
        's3',
    )

    bucket = s3_bucket.create_bucket(
        Bucket=bucket_name,
        ACL='private',
    )

    print(bucket)

bucket_name = sys.argv[1]

if __name__ == '__main__':
    main()

```

Syntax to run the python code from the console to create a bucket resource:
```Pwsh
Python3 ./s3bucket.py cloudskills101
```

Note: If you have set your home AWS region to one that does not support the bucket resource type you will recieve an error. To resolve this re-set your default region to a compatable one (e.g. us-ease-1) with:
```Pwsh
    aws configure
```

### Project 3: Reusable and clean PowerShell code

In this lab we created a PowerShell script which creates a new resource group in Azure.

Key items included in the script were:
* Code wrapped in a function so script can be used as a cmdlet.
* Use of mandatory params to specify resource group and location.
* Splatting to pass multiple arguments to the New-AzResourcGroup cmdlet.

```Pwsh
function New-ResourceGroup {

    [CmdletBinding(SupportsShouldProcess)]
    param (
        [Parameter(Mandatory)]
        [string]$rgName,

        [Parameter(Mandatory)]
        [string]$location
    )

    $params = @{
        'Name' = $rgName
        'Location' = $location
    }

    if ($PSCmdlet.ShouldProcess('Location')) {
        New-AzResourceGroup @params
    }

}

```

To run code from your local machine you need to first authenticate to Azure from the CLI:
```Pwsh
Connect-AzAccount
```

Once authenticated to Azure, run the script from the console by calling the function and specify the mandatory parametes: 
```Pwsh
New-ResourceGroup -rgName 'cloudskills' -location 'eastus2'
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

PowerShell uses Pester for its testing framework. Need to install Pester on Mac from the PSGallery. It is recommended to upgrade the built in Pester 3.x which ships with Windows PowerShell.

To install the Pester 5 module:
```Pwsh
Install-Module -Name Pester
```

See the Pester quick start guide for further details on Pester 5 and its usage: [Pester Quick Start](https://pester.dev/docs/quick-start)

Describe = testing function
The `Should -Be` statement is like an equal operator(==).

For futher reference see [The Pester Book](https://leanpub.com/pesterbook) by Adam Bertram at Leanpub.

An examle of a basic Pester test in PowerShell:
```PowerShell
# To run the test:
# Invoke-Pester ./New-PesterTestExample.ps1

Describe "New-ResourceGroup" {

    It "Name should be cloudskillsbootcamp" {
        $name = 'cloudskillsbootcamp'
        $name | Should -Be 'cloudskillsbootcamp'
    }

    It "Location should be eastus2" {
        $location = 'eastus2'
        $location | Should -Be 'eastus2'
    }   
}

```

Python unit testing uses the unittest python package.
To use unittest in Python code you need to make this modlue available with:
```Import unittest```

It is good practice to test the data type.
Shouldn't be importing a test, need to just run the test as standalone.

An example of a very basic test using unittest in Python:
```Python
import unittest

class TestS3(unittest.TestCase):
    def test_bucket_name_value(self):
        bucket = 'cloudskills101'

        self.assertEqual(bucket, 'cloudskills101')

    def test_region_value(self):
        region = 'us-east-1'

        self.assertEqual(region, 'us-east-1')

    def test_bucket_name_is_string(self):
        bucket = 'cloudskills101'

        self.assertTrue(type(bucket), str)

    def test_region_is_string(self):
        region = 'us-east-1'

        self.assertTrue(type(region), str)

if __name__ == '__main__':
    unittest.main()

```
### Project 6: Documenting Code

Use the `Readme.md` for documentation of code and to details what is contained in your repo. This is Markdown file that used to create the content.

GitHub uses its own flovour of Markdown, for further help with this see [Mastering Markdown](https://guides.github.com/features/mastering-markdown/).

Some tips for creating your documention are:
* Give a good description and advise of the current status of the project.
* Explain what the code is used for and how it is used.
* Show some examples to let people know what is going on.
* Three backticks with code descriptor (eg: ```Pwsh) will code-ify the included code.
* It is also a good idea to include some testing.
* At the end of the document add the project contributor as it is important to know who is working on the code so people can reach out to them if needed.
