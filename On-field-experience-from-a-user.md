*This is a kind contribution from a supporting user, reporting his experience on the field. The way he setup the environment may or may not suit your needs, as per his disclaimers. Within emphasized text, I will try to introduce possible alternatives as well. Massimo.*

# So what’s the benefit of using the timesheet plugin?

The first thing to say is that the timesheet does not track attendance at work. You do not enter start, finish and break times.

It’s better to think of the timesheet as a time allocation tool where people can quickly allocate their time to different tasks and see their totals for the day and the week.

The timesheet allows people to see all the issues that they’ve allocated time to and then combine that with additional time for any activities not captured in the issues like training, meetings and management tasks.

When people see the total of the time they have entered for the day they generally realise that they have under-estimated the time that they have spent on each task. The timesheet plugin allows them to easily amend their time entries so that they can account for the whole day.

# Can you analyse data and make reports?
Redmine is great for data entry and terrible for analysis and reporting. Unfortunately the timesheet plugin does not remedy this. If tracking time is important to your business then you will need to export the data out of Redmine and into a separate tool like Excel or Adaptive.

Even with this limitation, I still use the timesheet plugin because it is important that people only enter their time once. At the organisation I support, [@infoxchange](https://github.com/infoxchange), we use Redmine for tracking all project tasks and customer support tickets and so it makes sense to track time against those tasks and tickets in Redmine and not make people duplicate the data entry in another system.

# Set a meaningful objective before configuring
All organisations are structured differently and all organisations use Redmine differently so there is no single way to configure the timesheet plugin. Before choosing a configuration, the main thing to consider is why do you want people to fill in a timesheet in the first place? Here are some things you may want to know:
* how much time people are contributing to a project
* how much time people are spending supporting a product
* how much time people are spending supporting different clients
* how much time people are spending on billable client projects vs non-billable tasks

The steps below provide an example of how to set up the timesheet for the first three use cases. The last use case can only be accomplished by extracting the data out of Redmine and analysing it in another tool. At [@infoxchange](https://github.com/infoxchange) we currently use Excel to do the final analysis and reporting.

# Configuration to allocate time to a project/product/client
This configuration will be necessary if you have:
* multiple teams who work on multiple projects/products/clients at the same time, 
* they have separate work queues (Redmine projects), and
* you want them to be able to assign their time to the same codes (orders)

(note: in these configuration steps the word ‘code’ is used interchangeably with the word ‘order’. The timesheet plugin uses the word order but I generally talk about codes)

(I should also point out that you can only link a time entry to one code at a time. So you need to carefully think about whether project, product or client is the most important or relevant to your situation. I use all three in multiple code sets because our support teams think predominately about clients or products but our developers and testers think mostly about projects.)

## Configuration

*The following uses a dedicated project to store orders (codes) using the "Is order" flag. This allows for control of the orders via Redmine roles assigned in the project. This kind of orders are named "local orders", and must be shared to intended projects as described below.
Another option is to use the Order Management application, where an admin can assign a different set of roles to specific orders (readonly, readwrite, readwrite to other people timesheet, admin). These orders are defined in the backing project that you assign in the plugin configuration page. Access to the Order Management app is defined in the Applications section of the Administration menu.
These latter orders are named "global orders", and can be used with no need to make them shared explicitly.*

*The choice between local and global orders mainly stands in whether you need the same codes both for development (as regular Redmine versions) and time management in a general way. Global Orders can be individually shared and used as development versions as well. You can also mix the use of local and global Orders.
Use local Orders if you want to use all of your codes for development as well, or if you want to let people manage Orders through the well known Redmine versions page and standard Redmine permissions; otherwise use global orders which have the advantage not to pollute your versions lists during development and can be managed through a clearer centralized interface. Massimo.*

Step 1. Create a new Redmine project, for example ‘Project Codes’ with these attributes:

* Not-public
* Select Issue Tracking Module (with any tracker)
* Select Time Tracking Module
* Assign the membership groups of who you want to have access to these codes with the role as manager (if you’re using the default Redmine permissions)
* In the Activities, create the appropriate activities and make them active (It is recommended to also create an activity called ‘Default’ and make it Default in the admin configuration because this saves a lot of time when assigning time to issues)

**You are only going to use this project to store codes. Do not create issues in this project!**

Step 2. Create a code, for example ‘Project 1’ as a Version in the new project with these attributes:

* Sharing: With All Projects (this makes the code visible in all Redmine projects and issues. You need to be a Redmine admin for this step)
* Is order: Yes (this option is added by the Timesheet plugin)

You can create as many different codes as you want by repeating step 2.

If you want to create different kinds of codes (e.g. clients instead of projects) and set different permissions for who you want to use them then repeat step 1 and then step 2.

## Using the codes
* When creating or editing an issue: Select the applicable code in the Target Version field of the issue.
* When viewing the timesheet: Add the applicable code from the ‘Add row’ Order selector.

## Note about permissions
When creating codes in this way, any Redmine user can assign this code to an issue (even if they are not a member from step 1). This is because by default in Redmine non-members are able to see shared versions. We needed to enable this sharing at step 2 so that the code was available across several unrelated Redmine work queues (projects). But it is not good to have codes visible to people who you don’t want to use them because:
* they see a long and potentially confusing list
* they might assign their time to codes not meant for them

There are two ways to solve this:

Option 1. If possible, only share versions ‘with project tree’ at step 2, this means that you need to structure your Redmine projects so that all teams that need access to the codes have their projects together in a hierarchy.

Option 2. Since it’s not always possible to have everyone’s projects together, the timesheet plugin provides the option to override the Redmine default behaviour and hide shared versions from non-members. This is done in the timesheet plugin configuration page.

At [@infoxchange](https://github.com/infoxchange) we use option 2 because there is no single hierarchy that suits all the different products, services and projects we work on.

## Contact
Hopefully this will be helpful to someone. If you have any questions about configuring Redmine to work with the timesheet plugin you can send me a message on twitter: @greyman888