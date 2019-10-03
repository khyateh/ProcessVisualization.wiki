Welcome to the Process Visualization wiki!

# Process Visualization Components

## Object Model

## Lightning Components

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
This static resource includes all the coder required to construct the dashboard calendar. This Static resource is used by the Process Dashboard and the Supplier dashboard. The static resource implements the following functionality.
* Date Header
* Activity List
