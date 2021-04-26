# Introduction

This page details how to use the YADA web application, assuming you've already completed the steps described in [[Deploying|Deploying]] and [[Forking and Implementing|Forking and Implementing]].

# Table of Contents

- [Introduction](#introduction)
- [Table of Contents](#table-of-contents)
- [Onboarding](#onboarding)
  - [Requesting an account](#requesting-an-account)
  - [Contacting administrators](#contacting-administrators)
  - [Requesting password reset](#requesting-password-reset)
- [Dashboard](#dashboard)
- [Sites](#sites)
  - [Equipment](#equipment)
    - [Equipment Dashboard](#equipment-dashboard)
    - [Logger Tabs](#logger-tabs)
  - [Faults](#faults)
  - [Config](#config)
- [Channel Templates](#channel-templates)
  - [Adding a template](#adding-a-template)
  - [Adding a channel](#adding-a-channel)
- [User Management](#user-management)
- [Settings](#settings)
  - [Changing your password](#changing-your-password)

# Onboarding

The onboarding process for YADA is quite simple. If you already have an account, simply log in with your email and password in the spaces provided under **Sign In**.

![Onboard page](images/onboard_page.png)

## Requesting an account

If you do not have an account, you can request one from the administrators of your instance of YADA by clicking the **Request Account** link below the **Sign In** button. You will be directed to the page pictured below.

![Request Account page](images/request_account.png)

Here, you provide the email address for your new account and a message to the administrators (you should include your name, credentials, and other contact information for verification). Clicking the **Request Account** button sends this email and message to the administrators of your YADA instance, who can then create an account for you. You will then be redirected to the [Onboard Page](#onboarding).

## Contacting administrators

If you simply wish to contact the administrators, click the **Contact Us** link at the top of the page. This will direct you to the page pictured below.

![Contact Us page](images/contact_us.png)

Here, you provide your message for the administrators and the email address at which they can contact you. Clicking **Contact Us** will send your email and message to the administrators. You will then be redirected to the [Onboard Page](#onboarding).

## Requesting password reset

If you have forgotten your password and need the administrators to reset it, click on the **Request Password Reset** link below the **Sign In** button. This will send a password reset email to the address you've typed into the "email" field of the Sign In form.

# Dashboard

The Dashboard page provides a high-level overview of all sites configured under your YADA instance. 

![Dashboard page](images/dashboard.png)

Each card is a site, the title of which can be seen in the top left of each card. These cards are sorted based on fault recency, meaning the site with the most recent fault appears first in the list. The list can be filtered with the search bar underneath **Site Overview**.

```
NOTE: the sites currently do not sort by most recent fault on Firefox.
```

Each site card displays the site name, in addition to the total number of units (i.e. HVAC systems) and total number of loggers (i.e. Raspberry Pis) configured under the site. Furthermore, a site card displays the total number of faults that the site has experienced over its lifetime; this is not necessarily indicative of the current state of the site, however.

If you would like to look at the data for a specific site, click the **View Details** button on its site card. You can also view the same information by clicking on the **Sites** tab on the open navbar on the left side of the page and selecting the site name from the secondary navbar which appears on the left. Either method will take you to the [Sites page](#sites) page associated with your selected site.

# Sites

The **Sites** page allows you to interact with the equipment, faults, and configuration options for each site configured under your YADA instance. 

![Sites page](images/sites_page.png)

The static navbar on the left hand side enumerates all sites you have configured under your YADA instance. To add a new site, click the + icon to the right of the **Sites** title. This will allow you to enter a name for your new site.

![Adding a site](images/site_name.png)

Your new site will appear in the list of sites on the left. Clicking this site and navigating to the **Config** tab will allow you to change the name and specify any notes you have for the equipment, as per the [Config](#config) section.

## Equipment

Each site page provides a table containing a row for each piece of equipment configured at that site. You can change the name of the equipment in the table by clicking on it and typing into the text field. 

### Equipment Dashboard

Clicking the chevron to the far right of the data grid will take you to the equipment dashboard page, pictured below.

![Equipment dashboard tab](images/equipment_dashboard.png)

The equipment dashboard graphically displays all the data collected by the loggers on the equipment. This data can be filtered with the Filter dropdown in the top right and downloaded as a `.csv` file with respect to the applied filter.

### Logger Tabs

Each logger appears as a tab next to **Dashboard**. Clicking on one of these tabs takes you to that logger's data and configuration page, as below.

![Equipment logger tab](images/equipment_logger_tab.png)

The data can be filtered by any of the present columns and downloaded as a `.csv` file. Clicking the **Expand Info** button provides an expanded menu through which you can configure the logger.

![Expanded logger tab](images/logger_tab_expanded.png)

## Faults

The **Faults** page simply lists all of the logged faults that have occurred at the current site. This information can also be downloaded as a `.csv` file.

![Equipment faults tab](images/equipment_faults_tab.png)

## Config

The **Config** page provides configuration options for the current site. 

![Equipment config tab](images/equipment_config_tab.png)

It also provides notification toggles for each piece of equipment configured under the current site, which automatically update your settings when changed. By default, these are turned off so you're not bombarded with notifications as the equipment is configured.

# Channel Templates

One of the most powerful features of YADA is its ability to define custom channel templates. Templates allow you to push python scripts that generate data values on the fly, group them together, and reuse them between loggers. 

## Adding a template

On the **Channel Templates** page, you can create new channel template by clicking the + icon in the static navbar on the left of the page. You can name the template in the provided text field. The name is for the user only and does not change functionality.

![Channel templates page](images/channel_templates.png)

## Adding a channel

Channels represent the scripts that the loggers run. You can add channels to your template by clicking the + icon in the upper right hand corner. Doing so allows you to upload a new script or reuse an existing one from the database. The name of the channel *must* match the name of the python module that the script file contains. A channel can be deleting by clicking on the delete icon that appears when you hover over a channel entry in the table. This **cannot** be undone.

![Adding a channel](images/template_upload.png)

Once a script has been added, you can define the values the script returns. Each channel can return more than one value if desired, so YADA needs to know the name of each value and the data type it returns as defined in the script file. Primitive data types such as numbers, booleans, strings, etc. are supported as well as dates. Types can be deleted by clicking on the delete icon that appears when you hover over its entry in the table. This **cannot** be undone.

![Adding a value](images/template_upload_expanded.png)

## Deleting a template

Templates can be deleted by selecting the channel you wish to delete and clicking on the red *Delete Template* button in the upper right corner. This **cannot** be undone.

# User Management

The **User Management** page allows you to configure the accounts configured in your YADA instance. Here, you can change the phone number and privilege level of each account in your domain. You can also delete accounts as necessary.

```
NOTE: you can only access this page as an adminstrator!
```

![User Management page](images/user_management.png)

The privilege levels are defined as follows:

- **Admin** has access to every configuration option YADA provides
- **Power** can edit templates, sites, and equipment, but cannot manage users
- **User** has read-only access to templates, sites, and equipment

# Settings

The **Settings** page allows you to configure all settings that affect your user account, including notifications, contact information, and password.

![Settings page](images/user_settings_1.png)

## Changing your password

Changing your password is as simple as entering your current password, your new password, and confirming your new password.

![Changing password](images/user_settings_2.png)

If you've forgotten your password or think your account has been compromised, refer instead to the instructions under [Requesting password reset](#requesting-password-reset).