 ## ODK 2.0 Tool Suite
 According to the [ODK Website](https://opendatakit.org/use/2_0_tools/), the
 next-generation of ODK tools are intended to address several limitations of the
 existing ODK 1.0 data collection workflow.

 > - **Fully customizable layout of prompts on the Android device.** The 2.0
 tools use HTML, Javascript and CSS to specify the layout of nearly all the
 screens viewed by the data collectors. This enables individuals and
 organizations with basic web development skills to modify and customize the appearance of their surveys and workflow. At the same time, we retain the
 easy-to-use spreadsheet-based definition of the survey questions (however, this
 XLSXConverter mechanism is not cross-compatible with [XLSForm](https://opendatakit.org/use/xlsform/)).
> - **More flexible, user-directed, navigation of a survey.** The 2.0 tools do
not impose a strict sequential advancement through a form like ODK Collect; form
designers can allow users to traverse a form in any order, yet impose validation
of collected data prior to traversing into subsequent steps in a workflow.
> - **Improved treatment of repeat-groups.** In the 2.0 tools, we have
eliminated the concept of a repeat-group. In its place, we provide prompts that
enable you to open and edit other surveys with links back to the originating
survey (if desired). These prompts can describe a sub-form (nested) relationship
among the surveys (e.g., household and household-member) or they can represent arbitrary relational linkages across your data (e.g., tea-houses and tea-types).
> - **Bi-directional synchronization of data across devices.** The ODK 2.0 tools
support the collaborative sharing of survey data across devices, and the
updating and submission of changes to previously-collected data (i.e., follow-up surveys) via a bi-directional synchronization protocol; this contrasts with the uni-directional device-to-server submission pathway of ODK Collect / ODK
Aggregate / ODK Briefcase.
> - **Data curation and visualization on the device.** ODK Tables gives
organizations the ability to investigate and visualize entire datasets directly
on the Android devices through graphical and non-graphical displays and through filtered views.
> - **Eliminate the need to fork the underlying Java codebase.** The ODK 2.0
tools include an Application Packager that will eliminate the need for an
organization to fork and maintain their own versions of the ODK Survey or ODK
Tables applications in order to create their own branded and controlled app.

The most important point that applies to the configuration of EpiSample is that
**the XLSXConverter mechanism is not cross-compatible with [XLSForm](https://opendatakit.org/use/xlsform/)**. I.e. forms
are not created as in ODK 1.0 from an XLS file and then converted to XML with
[XLSForm](https://opendatakit.org/use/xlsform/).

In ODK 2.0, forms are creating with [ODK Application Designer](https://opendatakit.org/use/2_0_tools/older-versions/june-2016-rev-204/application-designer-rev-204/).

## ODK Application Designer
According to the [ODK Website](https://opendatakit.org/use/2_0_tools/older-versions/june-2016-rev-204/application-designer-rev-204/) the ODK Application Designer, when combined with Excel
or OpenOffice for form design, the Chrome browser and your favorite editor for
template design, provides a development environment for the design of data
collection applications.

> In the context of the ODK 2.0 tools, application design consists of:
> - designing the forms used in data collection (by ODK Survey).
> - designing the HTML landing pages and screens used for navigating, curating,
and visualizing that data on your Android device (within ODK Tables).
> - customizing the look-and-feel of both of these via customized images, logos,
and CSS rules.
> - designing mark-sense forms for paper-based data entry (by ODK Scan).
