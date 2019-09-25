# Introduction
Hello and thank you for taking interest into becoming a new XLAB Steampunk employee! Below please find a small exercise that will give you the taste of the actual work you'd be doing if you decide to join the team. Opening a PR with correct (or at least partially correct) solution grants you job interview at XLAB Steampunk!

# The big picture
XLAB Steampunk is a Go-To Partner for Integrations into Red Hat CloudForms. In essence, CloudForms is a Ruby on Rails server that connects to different hybrid cloud providers (OpenStack, Amazon AWS, Microsfot Azure etc.) to offer single pane of glass for management and automation, for example to:

- "Provision a new VM on OpenStack", 
- "Deny provisioning if quota per user has been achieved",
- "Execute Ansible Playbook after VM has been started",
- "Collect inventory of all VMs over all providers and display it on the UI".

CloudForms bases on its opensource counterpart project, ManageIQ, which is publicly accessible on GitHub: https://github.com/manageiq/manageiq. All the development done for ManageIQ is included in CloudForms which means that if you wanted to modify anything in CloudForms, you would actually need to contribute to ManageIQ (in a form of a Pull-Request) and wait for next CloudForms version to get released.

As you may have already guessed: XLAB Steampunk is an active contributor to ManageIQ. Most of the time we develop plugins for those hybrid cloud providers, currently we work on [Microsoft Azure Stack](https://github.com/manageiq/manageiq-providers-azure_stack) and [DMTF Redfish](https://github.com/manageiq/manageiq-providers-redfish) providers. We upstream our development by means of Pull-Requests which RedHat guys review and merge. Once merged, they are set to be included within the next release of CloudForms.

# The ManageIQ source code
ManageIQ is a single Ruby on Rails server with source code having split over [two dozens](https://github.com/ManageIQ) of GitHub repositories, just to list a few:

- [manageiq](https://github.com/manageiq/manageiq) (central repo aka. "core" repo). All other repos are listed as required gems of this core repo
- [manageiq-ui-classic](https://github.com/manageiq/manageiq-ui-classic). UI of the ManageIQ application resides here. UI is partially developed in Rails, partially Angular, and partially React.js
- [manageiq-api](https://github.com/manageiq/manageiq-api). REST API of the ManageIQ.
- [manageiq-providers-openstack](https://github.com/manageiq/manageiq-providers-openstack). The OpenStack provider plugin.
- [manageiq-providers-azure_stack](https://github.com/manageiq/manageiq-providers-azure_stack). The Microsoft Azure Stack provider plugin.
- [manageiq-providers-redfish](https://github.com/manageiq/manageiq-providers-redfish). The DMTF Redfish provider plugin.
- ... 

Repositories named `manageiq-providers-*` are so called "provider" repositories because each of them covers all the functionality for a specific provider. By provider functionality we usually refer to following list:

- **Authentication**. Each provider implements its own functions to access the actual provider. For example AzureStack uses [azure-sdk-for-ruby](https://github.com/azure/azure-sdk-for-ruby) gem to connect to the Azure Stack management endpoint. [Here](https://github.com/ManageIQ/manageiq-providers-azure_stack/blob/master/app/models/manageiq/providers/azure_stack/manager_mixin.rb#L7-L28) is the function to connect to Azure Stack, to be concrete.

- **Inventory**. Each provider iterates over entities on the actual provider, e.g. virtual machines on the Azure Stack, and stores them into the Rails database. UI plugin is then able to display those inventoried entities to the user.

- **Event Timelines**. Each provider is synchronized with management events emitted by the actual provider which means ManageIQ is able to display a timeline to determine when VM was provisioned -> started -> stopped -> deprovisioned etc.

- **Provisioning**. Each provider contains functions that take care of resource provisioning e.g. to provision a new virtual machine out of template.

# The exercise

***

_Your exercise is to enhance Azure Stack provider. Specifically, we kindly ask you to enhance inventory scripts so that the inventorying process will now, among other entities that are already fetched, also fetch and store public IP addresses (aka. floating IP addresses) for the Azure Stack provider._

***

We expect your solution in a form of a GitHub Pull-Request against XLAB Steampunk's fork of the ManageIQ: https://github.com/xlab-si/manageiq-providers-azure_stack/tree/new-employee. We have already prepared unit tests for you, all you have to do is to implement the actual functionality so that all the tests will turn green.

## Some guidelines
- Follow http://manageiq.org/docs/guides/developer_setup to setup your environment.
- Also git clone the manageiq-providers-azure_stack and hook it to the core repository as described in http://manageiq.org/docs/guides/developer_setup/plugins
- When you have everything set up, run the inventory test using rspec. Expect it all green on `master` branch:

```bash
cd /your/path/to/manageiq-providers-azure_stack
git checkout master
bundle exec rspec spec/models/manageiq/providers/azure_stack/cloud_manager/vcr_specs/refresher_spec.rb
```

- Then checkout branch `new-employee` and run the tests again. They should fail because tests expect FloatingIps being inventoried but they aren't yet. It's your exercise to enhance the plugin to make it green, have fun :)
- You probably don't have access to the AzureStack. Don't worry, you don't need it. The unit tests that we have prepared for you contain VCR cassettes that will intercept all your HTTP traffic and return pre-recorded responses.
- It's probably good idea to first figure out how to connect to AzureStack using the azure-sdk-for-ruby gem. Well, since you don't have access to the actual Azure Stack, it's only fair that we help you out:

```ruby
azure_network.public_ipaddresses.list_all
```
([`.list_all` Documentation](https://github.com/Azure/azure-sdk-for-ruby/blob/master/management/azure_mgmt_network/lib/2017-10-01/generated/azure_mgmt_network/public_ipaddresses.rb#L251-L262))

This function returns a list of `PublicIPAddress` instances that hold the data from the Azure Stack.

([`PublicIPAddress` Documentation](https://github.com/Azure/azure-sdk-for-ruby/blob/master/management/azure_mgmt_network/lib/2017-10-01/generated/azure_mgmt_network/models/public_ipaddress.rb#L11-L55))

- Then you need to understand how inventory process works in CloudForms. There are three components to inventorying ([link](https://github.com/ManageIQ/manageiq-providers-azure_stack/tree/master/app/models/manageiq/providers/azure_stack/inventory)), you'll need to slightly enhance each:

    * **Collector**. Accesses the Azure Stack REST API and returns a list of remote entities (like `[PublicIPAddress]`)
    * **Parser**. Extracts data from remote entites (obtained by the Collector) and stores them to the ManageIQ's database (using the Persister)
    * **Persister**. Stores data (provided by the Parser) into the ManageIQ's database
