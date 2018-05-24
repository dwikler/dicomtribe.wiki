Welcome to **dicomtribe** - XSLT Stylesheets for extracting DICOM standard information in various formats useful to DICOM developers and users.

The following XSLT stylesheets are currently available

##### 1. DICOM Part 6 Tables of Elements

Part 6 contains the Data Dictionary of the DICOM standard.

It includes 3 tables with information of all DICOM elements or DICOM attribute:
  * _**Data Elements**_ are used to encode the information of objects
  * _**File Meta Elements**_ are used to encode file header information (see Part 10)
  * _**Directory Structuring Elements**_ are used to encode a DICOMDIR file indexing files on a media 

The XSLT stylesheets extract information from Part 6 in DocBook XML format to an XML file inspired from the Part 19 Native DICOM model
XML schema.

Each row of the tables is transformed to an empty XML node with Element information in XML attributes

`<DicomDataAttribute Tag="(0008,0001)" VR="UL" VM="1" Keyword="Length​To​End" Name="Length to End" Comment="RET"/>
`

The following stylesheets extract each table separately:
  * _**ExtractDataElementsElementsFromPart6.xsl**_ extracts information from Table 6-1 Data Elements
  * _**ExtractFileMetaElementsFromPart6.xsl**_ extracts information from Table 7.1 File Meta Elements
  * _**ExtractDirectoryStructuringElementsFromPart6.xsl**_ extracts information from Table 8.1 Directory Structuring Elements

The following stylesheet extract all tables at once
  * _**ExtractAllElementsFromPart6.xsl**_ extracts information from Tables 6-1, 7-1 and 8-1

#####  2. DICOM Part 15 Annex E Application Level Confidentiality Profiles

Part 15 contains the Security and System Management Profiles.  
Annex E contains the Application Level Confidentiality Profiles which define how to de-identify DICOM objects or files.  
DicomEdit is a language which is used to define de-identification scripts for [DicomBrowser](http://nrg.wustl.edu/software/dicom-browser/) software and [XNAT](https://www.xnat.org/) platform

The XSLT stylesheets extract information from Annex E Table of Part 15 in DocBook XML format and converts to DicomEdit scripts format.

The script only extract the attributes to be modified and the suggested operations. The script has to be manually edited to add the operations. A small Hint comment section shows example of operations.



