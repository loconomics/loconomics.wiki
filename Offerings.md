The services and products that service professionals offer their clients vary widely in the way they're communicated and provided, but they vary little in the way they're scheduled and managed. Based on the feedback from many service professionals, there is a strong need to tailor the creation and booking of services to increase the usability of the app. Additionally, allowing clients to book offerings on a recurring basis will increase convenience and engagement for both clients and service professionals. 

This document explains the overall vision and status of the different types of offerings, their creation, and their scheduling. 

## Types of Offerings
Name | Description | Status | Related issues
------------ | ------------ | ------------ | ------------
Service | A basic service. |  | 
Rate service | Services that are booked by the hour, visit, night, word, etc. |  | 
In-person consultation | A consultation done in-person with the client to discuss services before they're provided. |  | 
Phone consultation | A consultation done over the phone with the client to discuss services before they're provided. |  | 
Multi-session service | Services that are purchased in bulk and scheduled one at a time. |  | [#44](https://github.com/loconomics/loconomics/issues/44)
Bundle | A bundle of multiple services or items with a single price. |  | [#34](https://github.com/loconomics/loconomics/issues/34)
Add-on service | A service that a client can add on to at least one other service. Cannot be booked on its own. |  | 
Rolling multi-client service | A service provided at a regularly scheduled time and available to multiple clients, e.g. a class or group. |  | [#47](https://github.com/loconomics/loconomics/issues/47)
Multi-session multi-client service | A service provided for a set number of sessions at specific times and available to multiple clients, e.g. a workshop or boot camp. |  | [#36](https://github.com/loconomics/loconomics/issues/36)
Item | A physical product or item sold to a client, e.g. parts, health and beauty products. |  | 
Space rental | The rental of a space to service professionals. |  | 

## Components of offerings
### Name
A short name for the offering that will be seen by all users.
### Description
An optional description of the offering that will be seen by all users.
### Photo
An optional photo to help illustrate the offering that will be seen by all users.
### Tasks
An optional lists of tasks a service professional can add to some offerings to add clarity for clients.
### Price
The price of the offering.
### Duration
The amount of time to deliver the offering. 
### Availability
Assists in how we make available and schedule the offering, e.g.number of sessions included, minimum and maximum number of spots available, book by date
### Visibility
Which users can see the offering, e.g. all users; first-time, existing, or specific clients.
### Location
Where this offering can be booked, e.g. service address(es), service area(s)
### Time
When this offering can be booked, e.g. regular work hours, specific hours, a recurring regular time

## User actions with offerings
### Service professional actions
* Create
* Rank
* Edit
* Schedule 
* Reschedule 
* Cancel
* Fulfill
* Delete
* Promote
* Refund

### Client actions
* View
* Schedule
* Reschedule
* Cancel
* Payment 
* Receive
* Critique


### 
NumberOfSessions	FirstTimeClientsOnly	ClientInfoRequestedLabelToClient	ClientInfoRequested	PhotoURL	Price	Taxes	PriceRate	PriceRateUnit	PriceRateUnitMinutes	UnitCost	VisibleToClientID	BundleEligible	RecurringTypeID	SlidingScaleOffered	MaxAvailable	MinAvailable	MustBookServiceByDateID	ServiceDateID	CreatedDate	UpdatedDate	ModifiedBy	Active
## Price

## Locations
### Service addresses
### Service areas

## Availability
### Regular work schedule

## Templates

## Recurring bookings


## Offering Templates (JobTitlePricingTemplates Table)
To facilitate tailored language for each job title, templates with pre-populated values, placeholders, and options for each job title and their most common services are mapped using the JobTitleServiceTemplates table. The pre-populated language can be updated by service professionals during the creation of individual services. Only relevant options for the service will be shown to improve usability. The values then get input into the ServiceProfessionalPricing table. 

### Primary and Foreign Keys

**JobTitlePricingTemplateID (PK)** 

**JobTitleID (FK)** Foreign Key
**ServiceTypeID (FK)** Foreign Key
**LanguageID (FK)** Foreign Key
**CountryID (FK)** Foreign Key

### Labels, Pre-populated Values and Placeholders
**GroupByRank**
**GroupByLabel** will be used to group services by a common, general name for each job title so they can be displayed to the user in a readable fashion. For example, a cleaning professional would have one service group named "Services" that would include "First-time cleaning", "Routine cleaning" and another named "Add-on services" that would include "Refrigerator cleaning", "Oven cleaning"
**GroupByHelperLanguage** will be used to explain to the service professional how to use the templates in the service group (it will need to be identical for each template in the group). **Let's discuss how this looks in the API so there aren't duplicate values**
**NameDefaultValue** will be used as the default value for the name of the service. Service Professionals can update this but don't necessarily have to if they agree with the initial value. Creating values for each job title will increase the usability. When there is no NameDefaultValue present, NameDefaultPlaceholder will be used.
**NameDefaultPlaceholder** will be used when a NameDefaultValue does not exist as the template is more generic and a placeholder, e.g. "Add-on service", makes more sense. The service professional will be required to enter a value.
**DescriptionValue** 
**DescriptionPlaceholder** will be used to communicate to the service professional an example of what they could write in the description. 
**PricingRateUnitDefaultValue** will be used for "rate" and "consultation" services to display the most common rate for the job title with the ability for the service professional to overwrite. 
**PricingRateUnitMinutes**
**ClientInfoRequestedLabel**
**ClientInfoRequestedValue**
**ClientInfoRequestedPlaceholder**
**RateLabelToClient**
**RateLabelToServiceProfessional**
**ServiceProfessionalMinimumTime**
**ServiceProfessionalMaximumTime**
**ServiceProfessionalTimeIncrements**

### Tasks Lists
**IncludeTaskListOption** will be a flag to include task lists for the template, e.g. a task list for a cleaning professional's "Routine cleaning".

### Client Visibility
**DefaultVisibleToClient** 
**ShowToAnyoneOption** will be a flag of whether to include "Anyone" in the client visiblity dropdown.
**ShowToFirstTimeClientsOnlyOption** will be a flag of whether to include "First-time clients only" in the client visiblity dropdown.
**ShowToExisitingClientsOnlyOption** will be a flag of whether to include "Existing clients only" in the client visiblity dropdown.
**ShowToSpecificClientOnlyOption** will be a flag of whether to include "Specific clients only" in the client visiblity dropdown.

### Booking Behavior
**BundleEligible** will be a flag of whether the service being created should be eligible to be part of a bundle, e.g. a first-time client consultation wouldn't be part of a bundle. 
**AllowToRebook** will be a flag of whether the service being created should be eligible to be booked more than once, e.g. a first-time cleaning can only be booked once. 
**ShowDoubleBookingOptions**
**RecurringFrequencyShownID**
- The following options will be used:
    - ID=0=Not able to be booked on a recurring basis
    - ID=1=Very frequent
    - ID=2=Frequent
    - ID=3=Occasionally
    - ID=4=Match service being booked
**MustBeBookedInSeries**
**MaxSpotsAvailable** or **MaxConcurrent**

### Location Behavior
**ShowServiceAreaOption** will be a flag of whether to include the service professional's service area(s) in the location dropdown, e.g. a dog boarder would not need to show an area whereas a cleaning professional would.
**ShowServiceLocationOption** will be a flag of whether to include service professional's service locations(s) in the location dropdown, e.g. a cleaning professional would not need to show a location whereas a dog boarder would.
**ShowWorkRemotelyOption** will be a flag of whether to include service professional's remote working option(s) in the location dropdown, e.g. a dog boarder would not need to show remote working options whereas a software developer would.

### Other Options
**ShowSlidingScaleOption** will be a flag of whether to include a checkbox for the service professional to mark the service as one in which they offer sliding scales, e.g. psychotherapists generally offer sliding scales whereas cleaning professionals do not.
**ShowTradeOption** will be a flag of whether to include a checkbox for the service professional to mark the service as eligible to trade with other service professionals, e.g. massage therapists would be open to trading with each other or other service professionals. The "trade" will not currently be done through Loconomics, but it let's service professionals know they contact each other to faciliate.
**ShowUnitCost** will be a flag of whether or not to display a field to enter the cost of an item/product/part so that we can eventually facilitate accounting records for sales of these items.

### General Information
**CreatedDate**
**CreatedDate**
**ModifiedBy**
**Active**

## Service Professional Service (ServiceProfessionalService table, formerly providerpackage)
To store services for each service professional and have the ability to:
- display a service to some or all of users
- schedule some services on a recurring basis
- have client-specific pricing 

### Primary and Foreign Keys 
**ServiceProfessionalServiceID** Primary Key 
**JobTitlePricingTemplateID** Foreign Key
**ServiceTypeID** Foreign Key
**ServiceProfessionalUserID** Foreign Key
**JobTitleID** Foreign Key
**ParentBookingID** Foreign Key 
- default set to null
**LanguageID** Foreign Key 
**CountryID** Foreign Key 

### Service Information
**Name** The name the Service Professional gives to the service that will be displayed to the client.
**Description** The description the Service Professional gives to the service that will be displayed to the client.
**Duration** The duration of time the service is to be performed. It is null for Rate services and some add-ons.
**GapDuration** The gap duration of time the service is to be performed where the service professional has a client that requires processing time, e.g. a hair color service. It is null for any services that do not allow double-bookings.
**FinishDuration** The finish duration of time the service is to be performed for services that require a processing time, e.g. a hair color service. It is null for any services that do not allow double-bookings.
**NumberOfSessions** The number of sessions included with the service. Default is set to 1.
**ClientInfoRequestedLabelToClient** 
**ClientInfoRequestedLabelToServiceProfessional**
**ClientInfoRequested**
**ClientInfo**
**PhotoURL**

### Pricing Information
**Price** The price of the service. It can be null for Rate services and $0.00 for others, e.g. consultations.
**PriceRate** The price for Rate services.
**PriceRateUnit** The unit for Rate services. 
**PricingRateUnitMinutes**
**UnitCost** The cost of an item/product/part so that we can eventually facilitate accounting records for sales of these items.

### Visibility Information
**VisibleToClientID**
- The following options will be used:
    - ID=-4=Only other service professionals
    - ID=-3=Only me (for services clients don’t fully understand)
    - ID=-2=First-time clients only
    - ID=-1=Existing clients only
    - ID=0=All marketplace users (default)
    - ID=@ClientID=specific client

### Booking Behavior
**BundleEligible** determines whether the service being created should be eligible to be part of a bundle, e.g. a first-time client consultation wouldn't be part of a bundle. 
**AllowToRebook** determines whether the service being created should be eligible to be booked more than once, e.g. a first-time cleaning can only be booked once. 
**RecurringFrequencyShownID**
- The following options will be used:
    - ID=0=Not able to be booked on a recurring basis
    - ID=1=Very frequent
    - ID=2=Frequent
    - ID=3=Occasionally


### Other Options
**SlidingScaleOffered** will be a flag of whether to include a checkbox for the service professional to mark the service as one in which they offer sliding scales, e.g. psychotherapists generally offer sliding scales whereas cleaning professionals do not.
**AvailableToTrade** will be a flag of whether to include a checkbox for the service professional to mark the service as eligible to trade with other service professionals, e.g. massage therapists would be open to trading with each other or other service professionals. The "trade" will not currently be done through Loconomics, but it let's service professionals know they contact each other to faciliate.


### Availability Restrictions 
**MustBookServiceByDateID** for classes or workshop series
**ServiceDateID** (must be able to link to a recurring appointment if necessary....two different types: for RollingMultiClientService the packagepricing will just be duplicated as each is an individual class with an expiration (Active=0 after the start date. For PackageMultiClientService, there will be just one packagepricingID)
**MaxAvailable** (default 1) - participants/dogs
**MinAvailable**
**

### General Information
**CreatedDate**
**UpdatedDate**
**ModifiedBy**
**Active**


[ ] BasedOnPackagePricingID ??
[ ] TimeRestrictions (text box)
[ ] RestrictionRuleID


[ ] DogPackID (dog pack? daycare?) 


## Service Professional Service Location (ServiceProfessionalServiceAddresses table formerly serviceaddress)
To store services for each service professional and have the ability to:
- display a service to some or all of users
- schedule some services on a recurring basis
- have client-specific pricing 

### Primary and Foreign Keys
**ServiceProfessionalServiceID**
**AddressID**

### Address info
**ServicesPerformedAtLocation**
**TravelFromLocation**
**ServiceRadiusFromLocation**
**TransportType**
**PreferredAddress**

### General Info
**CreatedDate**
**UpdatedDate**
**ModifiedBy**
**Active**


## Client Intake Form
**ClientIntakeFormID**
**JobTitleID**
**

