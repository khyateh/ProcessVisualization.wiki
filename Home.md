Welcome to the Process Visualization wiki!

# Process Visualization Components

## Object Model

## Lightning Components

### Process Dashboard - PV_Dashboard
Main process dashboard lightning component. Depends on the following components
* Mapping Component - PV_MapComponent - Lightning component implementing the live location of the truck.
* Dashboard Controller - PV_DashBoardController - Apex controller for providing the data required for constructing the Process dashboard
* Role Utility - PV_RoleUtils - Apex class encapsulating the methods read the role hierarchy defined in SFDC CRM. This class is used by the dashboard controller for implementing the  region filters in the process dashboard.

### Supplier Dashboard - PV_SupplierDashboard
Supplier dashboard lightning component


