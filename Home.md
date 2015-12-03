# Welcome to the CAST ReportGenerator wiki!
___ 
`under construction` 
____

ReportGenerator is a C# application developped with Visual Studio 2012.
It connects to the CAST REST API from CAIP (CAST Application Intelligence Platform - http://www.castsoftware.com/), and generate word or powerpoint reports based on templates.

The deliverable is a signed setup.exe file that install the CAST ReportGenerator on your machine.

To start the project inside Visual Studio, right click on the project CastReporting.UI.WPF.V2 (in the solution explorer) and click on ‘Set as startup project’. You can now start the application.

## Code Presentation
### Data Access
**Domain** [CastReporting.Domain] : contains the objects needed by the application
DataObject : objects regarding the assessment (result, quality rule,….) and portfolio models (application, module, snapshot,…)
WSObjects : objects regarding the application (connection, generated file path,…) 

**Mediation** [CastReporting.Mediation and CastReporting.Mediation.Interfaces] : The layer calling the WebClient utilities to send request to the rest api.

**Repository** [CastReporting.Repositories and CastReporting.Repositories.Interfaces] : the link between the Rest API and the model
The CastProxy is called by the CastRepository that contains the different url formats to send to the rest api, depending on the data to get.
The CastRepository is used by the Business Logic Layer to populate the domain objects.

### Business Logic 
the process of datas that are needed to fill up the reports

**CastReporting.BLL**

The BLL objects contains the logic to populate the results for an application,  a snapshot (and a previous one).The BLL logic is called by the console or the UI application to get at the beginning of the report generation.

**CastReporting.BLL.Computing** 

Contains specific objects needed for calculation (DTO), and utility methods to complete the blocks processing.

### Reporting
The reporting layer is essentially composed in 2 parts :
The blocks processing
The office builder

* Office Builder

### Templates

### Presentation (UI)
* CastReporting.UI.WPF.V2 : The user interface 
It uses XAML to define the screens, and the View-ViewModel philosophy.
* CastReporting.Console : used to call the Report Generator by command line

### Setup
