# Introduction

This page details how to use the YADA web application, assuming you've already completed the steps described in [Installing](Installing.md) and [Deploying](Deploying.md).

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
- [User Management](#user-management)
  - [Adding a template](#adding-a-template)
  - [Adding a channel](#adding-a-channel)
- [Settings](#settings)
  - [Changing your password](#changing-your-password)

# Onboarding

The onboarding process for YADA is quite simple. If you already have an account, simply log in with your email and password in the spaces provided under "Sign In".

![Onboard page](images/onboard_page.png)

## Requesting an account

If you do not have an account, you can request one from the administrators of your instance of YADA by clicking the "Request Account" link below the "Sign In" button. You will be directed to the page pictured below.

![Request Account page](images/request_account.png)

Here, you provide the email address for your new account and a message to the administrators (you should include your name, credentials, and other contact information for verification). Clicking the "Request Account" button sends this email and message to the administrators of your YADA instance, who can then create an account for you. You will then be redirected to the [Onboard Page](#onboarding).

## Contacting administrators

If you simply wish to contact the administrators, click the "Contact Us" link at the top of the page. This will direct you to the page pictured below.

![Contact Us page](images/contact_us.png)

Here, you provide your message for the administrators and the email address at which they can contact you. Clicking "Contact Us" will send your email and message to the administrators. You will then be redirected to the [Onboard Page](#onboarding).

## Requesting password reset

If you have forgotten your password and need the administrators to reset it, click on the "Request Password Reset" link below the "Sign In" button. This will send a password reset email to the address you've typed into the "email" field of the Sign In form.

# Dashboard

The Dashboard page provides a high-level overview of all sites configured under your YADA instance. 

![Dashboard page](images/dashboard.png)

Each card is a site, the title of which can be seen in the top left of each card. These cards are sorted based on fault recency, meaning the site with the most recent fault appears first in the list. The list can be filtered with the search bar underneath "Site Overview".

```
NOTE: the sites currently do not sort by most recent fault on Firefox.
```

Each site card displays the site name, in addition to the total number of units (i.e. HVAC systems) and total number of loggers (i.e. Raspberry Pis) configured under the site. Furthermore, a site card displays the total number of faults that the site has experienced over its lifetime; this is not necessarily indicative of the current state of the site, however.

If you would like to look at the data for a specific site, click the "View Details" button on its site card. You can also view the same information by clicking on the "Sites" tab on the open navbar on the left side of the page and selecting the site name from the secondary navbar which appears on the left. Either method will take you to the [Sites page](#sites) page associated with your selected site.

# Sites

The Sites page allows you to interact with the equipment, faults, and configuration options for each site configured under your YADA instance. 

![Sites page](images/sites_page.png)

The 

## Equipment

### Equipment Dashboard

### Logger Tabs

## Faults

## Config

# Channel Templates

# User Management

## Adding a template

## Adding a channel

# Settings

## Changing your password