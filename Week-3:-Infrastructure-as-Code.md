_February 24th, 2021_

## Lecture

### Theory of Infrastructure as Code

Defining your infra with code and managing it like a software developer.

DevOps Culture: IaC supports the effort to bridge gaps and improve collaboration.

What's changed:
* Considerably less effort to deploy an env.
* Env is defined in code so software dev tools like linting and source control can be applied to infra. Can tie infra changes to a single git commit for better change tracking.

Benefits of IaC:
* Reduce the risks of change.
* Faster iteration.
* More reliable systems.
* Faster DR (disaster recovery).
* Improved speed of troubleshooting.
* Governance and Security.

Self Service Infrastructure:
* Businesses what users to be able to get their own infra/servers without having to engage with ops.

There is a big cost upfront for time to write the IaC but payoff comes after in the long-run.
	
Core Practices of IaC:
* Define everything as Code:
  * Reusability - allow more people to use your tools to deploy infrastructure.
  * Consistency
  * Transparency - give other read access to they can see what your infrastructure looks like.
* Validate and Test:
  * Treat infra like a software application.
* Small Simple Pieces that you can change independently:
  * Modularize your infra/code to make it easy to test and track changes.
  * Being simple brings the ability to innovate more.

Types of Test:
* Static Analysis - Testing code without running it. Hope to catch most bugs here.
* Unit Testing - Testing a single unit.
* Integration Testing - Testing the functionally between two or more units.
* End-to-End Testing - Testing an entire application infrastructure from the ground up.

## Labs

### Project 1: Building an ARM template for Virtual Machine deployment in Azure

ARM templates are written in JSON, but add some additional functionality.

The basic ARM template structure is broken down as:
* $schema: sets the schema used in the template.
* Parameters: Allows customisation of input to pass thourgh to the ATM template to make them more dynamic.
* Functions: Used to define custom functions which can be used in the template. This is a more advanced topic not covered in this lab.
* Variables: Temporary storage for values used in the template.
* Resource: Main part of the ARM template. Where we define that resources that are to me deployed to Azure.
* Outputs: Allows output of values once the template has deployed or after a resource is created.

Type key: specifies the resource being deployed

In a prod environment you should customise all resources and their names according to company naming standards.

ARM has built in functions to perform certain actions.

Make use of the ARM snippets in VS Code as these will accelerate development of templates.

### Project 2: Building a Terraform module to create a virtual network in AWS

Terraform is an IaC tool like ARM templates but it is platrofm agnostic. Can be used in a renage of scenarios, e.g. Azure, AWS, GCP, Vmware, Hyper-V. Not only for cloud, can be used on-premises too. It is a very powerful and popular skillset to have.

In order to work with Teraform need to download and install the CLI: [Terraform Download](https://www.terraform.io/downloads.html)

Detailed install instructions from HashiCorp can be found here: [Install Terraform CLI](https://learn.hashicorp.com/tutorials/terraform/install-cli)

Download the zip and extract the terraform.exe. On Mac, place this in the '/usr/local/bin/' folder as this should be in the $PATH statement which will allow the system to find the executable when running it from the terminal.

To validate its working, from the terminal run:
```
Terraform -version
```

Install the [Terraform VS Code Extension](https://marketplace.visualstudio.com/items?itemName=HashiCorp.terraform)

Terraform files have a .tf extension and uses the HashiCorp Configuration Language (HCL)

Typical naming convention, but not a hard requirement:
* main.tf - File that is used to deploy resources.
* variables.tf - File used to contain variables. 
* outputs.tf - File used to contain all outputs. 

Terraform uses providers to interact with different products and cloud providers. The provider is the middle man and does the heavy lifting in talking to the various APIs. Providers are doing the magic when building the resources.

How to build a [AWS EC2 instance](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance)  

Aws_security_group reference: [security_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group)

NB: Always refer to Terraform docs when deploying a resource as they give good examples .

Tips:
* Each resource is captured in a resource block.
* First block label is the resource type eg "aws_instance".
* Second block label is just a name, can be anything.
* Interpolation: practice of referencing another resource with dot (.) notation.
* Each resource block is made up of arguments (required and optional) inside the block.

In our EC2 example we create an Ubuntu vm and create a basic web page which served on port 8080. In order for this to work we need to allow inbound traffic on 8080 to reach the page so we need an AWS Security Group (like a firewall) with an ingress rule to allow tcp traffic on port 8080 

Cidir_block = ["0.0.0.0/0"] means to allow any IP address in.

Varables.tf:
Declare variables with "variable" statement.
To use variable in main.tf: var.<variablename>

Terraform modules are designed to be called/referenced from another Terraform configuration. They are not meant to be used standalone so need to create a Terraform config to call the module. 

We need to setup the AWS provider to tell Terraform what we are going to be using.
Terraform {} block is used with the required_providors {} block inside. This is used to specify the configuration that you want for Terraform itself.

Before deploying Terraform config to AWS, we need to authenticate to AWS.
Common way to do this is with the AWS CLI:
```aws configure``` 

Before deploying we need to initialize the Terraform directory with: 
```terraform init```
This will create ".terraform" folder with "providers" folder with the required providers (executables).

Then we can run: 
```terraform plan```

This is like a -whatif and tells you what will happen if you deploy and apply the config.

To deploy Terraform configuration with resources run:
```terraform apply```

This runs a plan with an additional prompt to confirm resource creation.

To delete all resources created with the Terraform config:
```terraform destroy```

This give a destroy plan and shows what will happen if you confirm

### Project 3: Testing infrastructure-as-code

It is very important to have tests to validate your code is creating the infrastructure are intended and that any new code does not break existing code/infra. When making changes to code, you need to be able to test and validate the changes quickly.

Tests can be run on a schedule (e.g. daily) to ensure code is still good.

Note: these test deploy the actual resource, run the specified test, and then delete the resources once doen.

In this lab we created a test for the Terraform module created in the previous lab. This test is written in Go (GoLang).

Go is a language create by Google. It is gaining a lot of traction and popularity in the infrastructure as code community.

To install Go see: [Installing Go](https://golang.org/doc/install)

Install the Go VS Code extension and related tools that you wil get prompted to install: [Go VS Code Extension](https://marketplace.visualstudio.com/items?itemName=golang.go)

Tests are written with the Terratest Go library.

Name of the folder that contains the Go module for the Terraform test needs to have a specific name:
<has to start with word terraform>-<provider name>-<name of module>
e.g. terraform-aws-webserver

This naming format is important if the code is going to be stored in git.

The test will deploy the module and perform some validation that is working as intended, and then destroy the infrastructure it created to run the test.

To run the test we need an example Terraform configuration that can be executed to test the module.
Create folder to store the example terra config:
Examples > webserver

Tips:
* All Go scripts which contain tests need to end with "_test.go"
* All functions in Go have to have TitleCasing eg TestTerraformWebserverExample
* All testing in Go need to start with a " Test"

#### GOPATH and Module-Aware modes
Go currently supports different ways of loading extensions: GOPATH mode and Module-Aware mode. Module-Aware mode is the recommend way to manage modules as from Go 1.17 GOPATH mode support is getting dropped: [Go1.16 MOdule Changes](https://blog.golang.org/go116-module-changes)

Using GOPATH Mode:

By default after installing Go and the VS Code extension, GO111MODULE go env was set to "". 

* To use GOPATH mode we need to:
Disable the Go VS Code extension.
* Set the GO111MODULE Go Variable to support auto loading with command:
```
go env -w GO111MODULE=auto
```
* Download all listed libraries used in code (in import statement), run from inside test folder:
```
cd test
Go get -t -v
```
* To run the tests, authenticate to cloud provider then:
```
Go test -v
``` 
OR optioanlly specify teh file name:
```
go test -v ./webserver_test.go
```

Using Module-Aware mode:

Since this is the preferred method of using modules with Go going forward this is what I used for my lab.

See [Setting up your project](https://terratest.gruntwork.io/docs/getting-started/quick-start/#setting-up-your-project)

Steps to setup up project in module-aware mode and configure dependencies:
* Change to directory containing the Go project/module:
```
cd ./terraform-aws-webserver
```
* Initialize a new module for tracking dependencies in the root of the project directory:
```
go mod init "<name of module your code will be in>"
```
So in our example: 
```
go mod init terraform-aws-webserver
```
This creates a go.mod file in the root of the module folder. 
* Add missing and remove unused modules. This will fetch any modules under the import statement:
```
go mod tidy
```
This creates a go.sum file in the module root folder which list all dependencies.
* To run the tests, authenticate to cloud provider then:
```
cd test
go test -v -timeout 30m
```

Notes -v == verbose. Default timeout for a Go test is 10 mins so advise setting this param so that the test is not killed at 10 min, which could leave provisioned infra in the environment behind as the cleanup code (destroy) would not be run yet, see: [Timeouts and logging](https://terratest.gruntwork.io/docs/testing-best-practices/timeouts-and-logging/)

### Project 4: Intro to Azure Bicep

Bicep is a new Domain Specific Language (DSL) from Microsoft which compiles down to ARM templates.

See the Bicep repo here for getting started and install instructions: [Bicep](https://github.com/Azure/bicep)

Use the VS Code snippets and shortcuts to generate the resources:
Ctrl + spacebar for list of snippets etc.

Workflow for Bicep:
1. Write code in main.bicep
1. Compile to ARM:
```Pwsh bicep build main.bicep```
1. Deploy resulting ARM template:
```Pwsh
Az deployment group create --resource-group rg-arm-demo --template-file ./main.json
```

Note: As of March 2 2021, Bicep files can now supports deploying directly to Azure via the Az CLI or PowerShell Az module. This new functionality requires Az CLI version 2.20.0+ or PowerShell Az module version 5.6.0+.

Example of deploying Bicep file with PowerShell:
```Pwsh
New-AzResourceGroupDeployment -TemplateFile ./main.bicep -ResourceGroupName my-rg
```
