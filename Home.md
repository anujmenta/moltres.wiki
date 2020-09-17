Welcome to the Project-moltres wiki!

This page is intended to serve as references to adding documentation, phases of the project and other references. 

**Adding feature requests**

To create any feature request, please use 'Add issue'(also referred to as User Stories) in the 'Issues' section. Every User story would correspond to a bug/feature request/enhancement/feedback or anything in general. That helps facilitate discussion on the same thread instead of scattering the discussion everywhere. (An example issue can be found in the Issues section. Please use the same template if possible)

**Components**
1. Price and region-wise data ingestion: This component involves building a pipeline to dynamically update prices of different SKUs from AWS and GCP. This directly feeds into the second component and is used to calculate the TCO
2. TCO calculation: This component is the actual calculation based on the rates from (1)
3. Visualization and reporting: This component involves building visualizations and excel sheets to serve as detailed breakdown and the summary of the analysis

**Documentation**

Please follow the steps below while adding any documentation:
1. Create a new page
2. Keep the format simple
3. Add author details

Types of Status:
1. Icebox
2. In progress
3. Peer-review : Reviewed by one other moderator for the logic flow and documentation
4. Finished

Edit the following table to indicate the components added and the author for the documentation(first row example)

| Category | Sub-category(GCP) |Sub-category(AWS)| Status | Author |
| -------- | -------- | -------- |------ |-------- |
| Compute | Compute Engine : Premptible VMS | Elastic Compute cloud:Spot usage|Icebox | Raj Pandey |

