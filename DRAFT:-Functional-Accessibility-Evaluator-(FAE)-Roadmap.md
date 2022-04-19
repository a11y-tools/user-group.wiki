The [Functional Accessibility Evaluator](https://fae.disability.illinois.edu) (FAE) roadmap is a  plan of action for maintaining the FAE Service at Illinois after the current Service Manager, Jon Gunderson, retires at the end of June 2022.  The [FAE advisory committee](https://github.com/a11y-tools/user-group/wiki/2022-03-09-FAE-Advisory-Group-Meeting) was formed to explore how the service could be continue and this roadmap is the plan the group discussed. It should be noted that [FAE is an open source](https://github.com/opena11y/fae) 
software project and that anyone is free to run their own instance of the software.

## New Service Manager
[Keith Hays](https://illinois.edu/resources/website/accessibility.html), the ADA IT Accessibility Coordinator in the [Office of Diversity, Equity and Inclusion](https://diversity.illinois.edu/about/office-for-access-equity/) has agreed to be the new Service Manager and will monitor the service availability and will coordinate any service updates, when and if they become available.  He will continue as the service manager until:
1. The service becomes unsustainable for the available resources.
1. Usage declines to a point that it is not providing a value to the accessibility community.
1. A new service manager is identified to continue the service.

The proposed hand-off date is June 6th, 3 weeks before the current service managers last date of employment at the University.  This will provide some time for any support Keith Hays needs from Jon Gunderson after the transfer. Jon Gunderson will also make himself available at no cost for questions on maintaining the service after he retires.

After the service manager hand-off [Disability Resources and Education Services](https://www.disability.illinois.edu/) or the [College of Applied Health Sciences](https://ahs.illinois.edu/) will no longer have any responsibility for the availability of the FAE service.

## Subscriptions
When a user creates an account on FAE they are registered for a free account.  Prior to June 2021 users had the option of purchasing a subscription to allow a higher level of service, which includes a higher number of archived reports, permanent reports, maximum number of pages and depth of spidering.  The revenue was used to support the FAE service and development.    With the impending retirement of the current service manager the subscription option was suspended in June 2021 to evaluate the future of the service at Illinois.  Keith Hays, as the new service manager, stated that he would not like to restart the subscription option at this time.

## Updates to FAE before July 1st, 2020
FAE is a web application based on OpenA11y Evaluation Library (Javascript), Python, Django, Postgres and Java technologies and requires periodic maintenance to insure its reliability and security.  In order to make FAE as reliable and secure as possible before the hand-off to Keith Hays the following maintenance is planned:
* Update the OpenA11y Evaluation Library to Version 2.0.
* Update Django to version 3.2.
* Update Python to 3.9.
* Update Postgres to at least version 14.x.
* Update HTMLUnit to latest version.
* Configure FAE to use either Docker or Kubernetes for software development and deployment.
* Updated the templates to reflect the new owners of the service and acknowledging the previous service owners.

## Other Issues
1. Changing the limits for the free account, the current limits are:
   * Maximum archived reports: 10
   * Number of permanent reports: 5
   * Maximum number of pages: 25
   * Maximum depth: 3
1. Future development of features for FAE.  The FAE Advisory committee was created to consider development possibilities.
1. The use of the FAE subscription funds in a DRES account, approximately $25,000.  

## Status of the Roadmap
The roadmap is still being reviewed by:
* Keith Hays, ADA IT Coordinator
* Allison Kushner, ADA Coordinator and Director of the ADA Division
* Nizam Arain, Associate Vice Chancellor for Access and Equity
* Kim Collins, Director of DRES
* Cheryl Hanley, Dean of the College of Applied Health Sciences.
