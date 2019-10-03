Welcome to the Process Visualization wiki!

# Process Visualization Components
The following are the list of components defined for Process Visualization app in SFDC. All the metadata components except the Custom objects are prefixed with "PV_"

## Object Model
The following shows the object model for the Process Visualization app on SFDC
![](https://www.lucidchart.com/publicSegments/view/1410bd09-5f78-4908-ade2-9753397c028a/image.png)

### Order__c 
Custom object which holds the vehicle orders received from OM. Has one to many master-detail relationship with the Vehicle_Activity__c custom object
1. OWD - Private - Access granted using Role Hierarchy
### Vehicle_Activity__c
Custom object which holds vehicle activities received from QlickSense and any manually added activities in SFDC. References the Supplier__c custom object if the Vehicle Activity is of type "Body Builder"
1. Record Types - This custom object has the following record types defined
* Body Builder
* Center Koji
* Delivery
* Inspection
* Internal Workshop
* Make Up
* Production
* Registration
* Transportation
2. OWD - Private - Controlled by parent

### Supplier__c
Custom object which holds all the supplier information.
1. OWD - Public

## Lightning Components
The following is the list of lightning components

### Process Dashboard - PV_Dashboard
Main process dashboard lightning component. Depends on the following SFDC components
* Mapping Component - PV_MapComponent - Lightning component implementing the live location of the truck.
* Dashboard Controller - PV_DashBoardController - Apex controller for providing the data required for constructing the Process dashboard
* Role Utility - PV_RoleUtils - Apex class encapsulating the methods read the role hierarchy defined in SFDC CRM. This class is used by the dashboard controller for implementing the  region filters in the process dashboard.

### Supplier Dashboard - PV_SupplierDashboard
Supplier dashboard lightning component. Depends on the following SFDC components
* Supplier Dashboard Controller - PV_SupplierDashBoardController - Apex controller for providing the data required for constructing Supplier dashboard
* Supplier Name Lookup - PV_SupplierDashBoardLookup - Lightning Component implementing the "Supplier Name" lookup search

### Supplier Name Lookup - PV_SupplierDashBoardLookup 
Depends on the following SFDC components
* Supplier Name List - PV_SupplierDashBoardLookupChild - Child lightning component which displays the supplier search results in the Supplier Name Lookup component
* Supplier Name Event - PV_SupplierDashBoardLookupEve - Lightning event raised by Supplier Name list component to notify the parent component of the selected supplier
* Supplier Name Lookup controller - PV_SupplierDashBoardLookupController - Apex controllerfor provising data required for constructing the supplier name lookup controller

## Triggers
### Vehicle Activity Trigger - PV_VehicleActivity
Implements the following rules when an vehicle activity is added or updated
* Revised plan start date and end date are always mirrored from Plan start and end date, if the revised dates are not specified while adding and updating the vehicle activity. 

## Static Resources
### PV_ProcessDashboard 
This static resource includes all the javascript code required to construct the dashboard calendar. This Static resource is used by the Process Dashboard and the Supplier dashboard. It implements the following functionality. 
* Date Header - Constructs the array of DateHeaderWrapper which is used for constructing the dashboard's date header. The start date of the header is the minimum Revised Start Date of the vehicle activity and end date of the header will be maximum Revised End Date of the vehicle activity returned while loading the dashboard.
* Activity List - Constructs the array of VehicleActivityWrapper which is used for displaying the activities on the dashboard. Every Order on the dashboard can be displayed on one or multiple rows if there are overlapping activities. 

## Test Classes
* PV_ProcessVisualization_Test
* PV_VehicleActivity_Test
