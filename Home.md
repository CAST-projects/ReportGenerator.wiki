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

**Mediation** [CastReporting.Mediation and CastReporting.Mediation.Interfaces] : communication with the Rest API 

**Repository** [CastReporting.Repositories and CastReporting.Repositories.Interfaces] : the link between the Rest API and the model

### Business Logic 
the process of datas that are needed to fill up the reports

### Reporting
* Block processing
* Office Builder

### Templates

### Presentation (UI)
* CastReporting.UI.WPF.V2 : The user interface 
It uses XAML to define the screens, and the View-ViewModel philosophy.
* CastReporting.Console : used to call the Report Generator by command line

### Setup
