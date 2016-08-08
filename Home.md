# CodeOnTap Quickstart

The purpose of this repo is to provide top-level documentation for the CodeOnTap framework. Each component within the framework has it's own documentation, which will be referenced from here as appropriate.

The first iteration of this document will be in the form of a "Quick Start", that walks a system integrator through the process of initiating a product in an environment, starting from scratch.

TODO: insert onion diagram, showing (Integrator(Tennant(Product(Environment)))) 

Use the right hand menu to walk yourself through the following steps:

 1. Pre requisites
 2. Establish yourself as an Integrator
 3. Establish the first Tenancy for an Integrator
 4. Establish the first Product for a Tennant
 5. Establish the first deployment Environment for a Product
 6. Iterate (new environments, new products, new tenants, etc)

## More information

The wiki pages will link to other codeontap components (with their own repositories) as required. Primarily, these will be:
 * gsgen3
 * gsgen3-jenkins
 * gsgen3-startup
 * various docker-xxx repos, for reusable service components you may or may not need in a given tenancy.

TODO: provide general high level explanation of these components and the sequence they will be utilised.

-----------

The what the directory tree looks like, what the scripts do.

this does the cloud formation stuff

GSGEN3 creates ALM accounts for AWS account.
Wants to have GSGEN3-Jenkins to set up root accounts.

GCSGEN-startup:
 * sets up ec2 stuff
 * does puppet stuff

Customer might want want to spin up ALM accounts (etc) for their client.