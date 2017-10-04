# Rental property manager

## Problem statement:
Finding a new apartment for rent can be challenging and disappointing at times. It’s not a small decision and tenants need to do extensive searching in the right period in order to find a good place to live. On the other hand, landlords often struggle to reach out to potential tenants without any help. Brokers and Real State Agencies are everywhere charging exorbitant fees. For these reasons, we plan to build a Rental website in order to make the process of finding a new house or apartment much more convenient.

## High level description:
Our solution will be a website where landlords can post apartments that they want to rent out, including all the information that could trigger the interest of a potential tenant: price, location, description, pictures, etc This information is accessible by tenants who can filter their search restuls by location and price, advertiser and choose whether to rent a property or not. Tenants are able to rate and post a review about their experience to help other prospective tenants make their decision. Our website will be managed by administrators who will be in charge of validating users, apartment listings, posts or reviews.
As an interesting API, we suggest Google maps API for our website. It will help our tenants locate any property listed on our website.

## Potential domain objects

* Property: it will represent the real property owned by someone who’s willing to rent it out: house, apartment, lofts, villas, etc.
* User: It will represent a customer’s account on the website with their credentials. User can be landlord or tenant.
* Administrator: A special user with privileges to manage the website and what users do.
* Rate: A mark from 0 to 5 stars that a user can give to a specific property
* Review: it represents what the user thinks about a specific property.

## Potential human users for your domain

* Landlords: people who own properties that are available for rent out.
* Tenants: people who will pay monthly rent to live in these properties.
* Administrators: people who manage the website and take commission after assigning a tenant to a property. 

## Goals to accomplish using our website
For property owners: 
* Find tenants quickly and easily
* Have a more clear idea what people think about their properties by ratings and review system
* Know what other landlords are proposing to compare prices and benefits

For tenants: 
* Find a property to rent online without walking out of the door
* Decide for the right place according to their budget
* Keep themselves updated on new listings

For Administrations:
* Build a large database so they can explore new businesses
* Charge commission for the services they provide
* Provide spots on website for advertising

## Relations of users with other users
For property owners: 
* Rent out his property to a tenant
* Get paid every month from a tenant

For tenants: 
* Rent a property from a property landlord
* Have their account validated by administrator

For Administrations:
* Validate the owner’s account
* Validate the tenant’s account

## relations of users with domain objects
For landlords 
* Owns a user account that he logs to.
* Owns a property to rent out

For tenants: 
* Rents a property 
* Rate and review a property

For Administrations:
* Validate an account
* Validate posts on property rentals

## relations of domain objects with domain objects
For Property: 
* Owned by a user
* Accepted by an Administrator

For User: 
* Owns/Rent a property
* Validated by an Administrator

For Administrator: 
* Validate a user
* Validate a property
* Validate a review

For Rate: 
* Posted by user
* Belongs to a property

For Review: 
* Posted by user
* Belongs to a property
* Validated by an administrator
