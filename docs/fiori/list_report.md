# Creating a Basic List Report

The most basic type of Fiori/UI5 project is taking a CDS View and turning it into a Fiori List Report. This is a guide to create one.

We will be creating it the modern way, via the Eclipse IDE's ABAP Plugins.

## 1. Create/Identify the CDS View
Develop your Core Data Services (CDS) view if it doesn't exist

Ensure it has the required annotations for UI presentation

(Make sure you set @OData.publish annaotation set to True in order to enable the service to Fiori)

Key annotations include:

| Annotation                  | Description                                                   |
|-----------------------------|---------------------------------------------------------------|
| @UI.HeaderInfo              | To display the header information for the list report.        |
| @UI.selectionField.position | This is for filter option                                     |
| @UI.lineItem.position       | This is for Positioning the filed in the Report Layout        |
| @UI.hidden                  | If you want to hide the filed in Fiori side                   |
| @UI.lineItem.exclude        | If you want to exclude the filed in Report Layout by default. |

## 2. Create OData Service
Create an OData service (v2 or v4) exposing your CDS view:

### 2.1. Creating a service definition from CDS view
It's as easy as right-clicking the CDS View and creating a service definition

### 2.2. Creating a service binding from service definition
It's as easy as right-clicking the service definition and creating a service binding.

OData v4 is recommended for the creation of the service binding.

## 3. Publish the service

### 3.1. OData V4

If your service is based on OData V4, you have to publish it via `/N/IWFND/V4_ADMIN` (SAP Gateway Service Administration)

1. Go to "Publish Service Groups"

2. Type "local" in the searchbar, press Enter

3. Look for your service in the list and select it by clicking it's checkbox on the left (Probably at the end, since the names of custom services start with `Z`)

4. Click "Publish Service Groups" on the list/table toolbar

## 4. Create Fiori Elements List Report App
In your SAP Development Environment of choice:

- SAP Web IDE

- Business Application Studio

- Visual Studio Code

Create a new project using "SAP Fiori Elements Application" template

Select "List Report" as the floorplan

Connect to your exposed OData service

## 5. Configure the Application
Adjust the `manifest.json` file:

Set the entity set for your main data

Configure table columns, filters, and other UI elements

Customize the app as needed using extensions

# Sources

- [Create Fiori List App Report with ABAP CDS view - PART 1](https://community.sap.com/t5/technology-blog-posts-by-members/create-fiori-list-app-report-with-abap-cds-view-part-1/ba-p/13373975)
- [Publishing ODATA v4 service in a customizing client](https://community.sap.com/t5/application-development-and-automation-blog-posts/publishing-odata-v4-service-in-a-customizing-client/ba-p/13987743)