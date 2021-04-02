# Introduction

Writing descriptions of resources using the Space Physics Archive Search and Extract (SPASE) model requires that attributes of a resource be expressed in SPASE terms. The SPASE data dictionary (available at https://spase-group.org/data) provides definitions for each term, but sometimes these definitions are not sufficient to illustrate the application of the term. This document expands upon the definition of selected terms to aid the authors of resource descriptions.

# Resource Types

The generic term for anything you may want to describe in the SPASE data model is "Resource". Everything is a resource of a particular type. SPASE currently has 3 resource types for describing data:

   - **Catalog**: A tabular listing of events or observational notes, especially those that have utility in aiding a user in locating data. Catalogues include lists of events, files in a product, and data availability.

   - **DisplayData**: A graphical representation of data wherein the underlying numeric values are not (readily) accessible for analysis. Examples are line plots and spectrograms.

   - **NumericalData**: Data stored as numerical values in a specified format.


and 4 resource types for information related to data:

   - **Observatory**: The host (spacecraft, network, facility) for instruments making observations.

   - **Instrument**: A device which is used to sense and parameterize a physical phenomenon.

   - **Person**: An individual human being.

   - **Granule**: An accessible portion of another resource. The ParentID of a Granule resource must be a NumericalData resource. The Granule inherits all the attributes of the NumericalData resource. The attributes defined in a Granule supersede (override) the corresponding attributes in the NumericalData resource. For example, the StartDate and StopDate defined in a Granule superseded those defined in the parent NumericalData resource.

The relationship between scientific data resources and information related to scientific data is established through Resource IDs (see section 3 Resource IDs for more details). Each of the data resources (Catalog, Display Data and Numerical Data) are associated with an Instrument resource. Each Instrument resource is associated with an Observatory Resource. Contact information in any resource points to a Person resource. A Granule is associated with a data resource. This relationship of resources is depicted in Figure 1.

SPASE also has 3 resource types for describing elements within a resource sharing network:

   - **Registry**: A location or facility where resources are cataloged.

   - **Repository**: A location or facility where resources are stored.

   - **Service**: A location or facility that can perform a well defined task.

These resources are used by organizations such as Virtual Observatories to communicate information about the active elements within the organization.

# Resource IDs

Resource IDs uniquely identify a resource within an organization and potentially in the world. With the proper administration of control authorities a Resource ID can be unique world-wide. Each Resource ID has three parts arranged as follows:

```
scheme://authority/path
```
where 

  "scheme" is "spase" for those resources administered through the SPASE framework, <br>
  "authority" is the unique identifier for the resource administrator registered within the SPASE framework and <br>
  "path" is the unique identifier of the resource within the context of the "authority".  

While a Resource ID looks a lot like a URL it is not the same thing. 

## How do I get a Resource ID?

Each organization that adopts the SPASE model for describing resources will establish control authorities for their domain of resources. Their may be multiple control authorities within an organization. For example, there may be a control authority for Person resources and a different one for Instrument resources. Data related resources may have a variety of control authorities which are associated with projects or disciplines. The Heliophysics Data Environment (HPDE) resource sharing network has adopted this approach. For a list of "spase" control authorities visit https://spase-group.org/services/naming-authority.html.

# Use of URLs

In the SPASE model URLs are used to point to the location of a part of a resource. This includes access to the resource, a part of the resource or information useful in understanding a resource. The value of a URL is assigned to the URL element of different containers. The URL containers are:

   - **InformationURL**: Points to a document or web page which describes the resource in more details. This can be any web accessible document.

   - **AccessURL**: Points to the service or file which contains the described resource. This is the way to the data. If the data is broken into segments, then each segment may be described with a Granule. 

   - **Granule**: Points to a segment of a resource. This can be to a service or file which will return the segment. A Granule is always associated with another resource description. 

Examples:

Suppose you have a data file on the web server "my.host.com" which has the name "data1.dat" and a PDF document which provides a detailed description of the resource (such as how it was generated, calibrated and processed) in a file data1.pdf. The URL to the data file would be https://my.host.com/data1.dat and to the document it would be https://my.host.com/data1.pdf. The SPASE XML description would be:
```xml
<InformationURL>
	<Name>Document</Name>
	<Description>Describes how the resource was generated, calibrated and processed.</Description>
	<URL>https://myhost.com/data1.pdf</URL>
</InformationURL>

<AccessURL>
	<Name>Data1</Name>
	<Description>Calibrated data</Description>
	<URL>https://myhost.com/data1.dat</URL>
</AccessURL>
```

# Dates and Durations
## Dates

Dates in SPASE are expressed in the ISO 8601 recommended primary standard notation which is:

```
Year-Month-DayTHour:Minute:Second.Millisecond
```

where 

  "Year" is a four digit year in the usual Gregorian calendar,<br>
  "Month" is a 2 digit month of the year between 01 (January) and 12 (December),<br>
  "Day" is the two digit day of the month between 01 and 31. <br>

If the date includes a time value then the time value is separated from the calendar value by the letter "T".  The elements of the time value are:

  "Hour" is a 2 digit count of the number of complete hours that have passed since midnight (00-24), <br>
  "Minute" is a two digit number of complete minutes that have passed since the start of the hour (00-59), <br>
  "Second" is a two digit number of complete seconds since the start of the minute (00-60), and <br>
  "Millisecond" is a three digit number of milliseconds that have passed since the start of the second (000-999). 

Time zones are not allowed so all times are in Universal Time. 

Some examples are:
```
	2004-07-29 (July 29, 2004)
	2004-07-29T12:30:00" (precisely 12:30 on July 29, 2004)
```

The SPASE model has 3 places where dates are used:

   - **ReleaseDate**: The point in time when an item is made available. This is the date at which the resource is made available. For example, when the numerical data resource was first made available to the community.

   - **ExpirationDate**: The point in time when an item is no longer available. Some resources are transient and exist only for a limited period of time. For example, a granule which is created as part of request may be made available for a few days after which the granule will be removed.

   - **TimeSpan**: The duration of an interval in time. A time span always has a start date and may have a relative or fixed end date. If an end date is relative a note can be assigned to the time span to aid in understanding any nuances of the specified end date.

## Durations

Durations in SPASE are expressed in the ISO 8601 recommended primary standard notation which is:

```
PYear-Month-DayTHour:Minute:Second.Millisecond
```

The definition of each field is the same as for Dates except that each field indicates elapsed time from a zero reference point. The leading "P" indicates that the time specification is for a "period". The subsequent "T" indicates that the value that follows is a time value.

Some examples are:
```
	PT00:15:00 (15 minutes)
	P0001-0-0 (1 year)
	P0001-0-0T12:15:00 (1 year, 12 hours and 15 minutes)
```

The SPASE model has 3 places where durations are used:

   - **RelativeEndDate**: An indication of the nominal end date relative to the present. 

   - **Cadence**: The time interval between the start of successive measurements.

   - **Exposure**: The time interval over which an individual measurement is taken.

# XML Descriptions

The SPASE model defines terms and their relationships (ontology) which must be expressed it in some form. SPASE has chosen XML as the preferred representation. The expression of SPASE terms in XML is a direct mapping of terms to tags with spaces removed from the term name. When a term can contain other terms those terms are placed between the open and close tags of the enclosing term. 

The details of SPASE XML descriptions are useful for those who wish understand the details of how SPASE descriptions are stored and communicated in a system. A general user may never encounter a SPASE XML description.

Every XML description begins with a declaration that it contains XML and all SPASE tags are enclosed in a "Spase" tag. For example:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Spase xmlns="http://www.spase-group.org/data/schema/spase-2_3_2.xsd">
<Version>2.3.2</Version>
. . .
more SPASE terms
. . .
</Spase>
```

The URL assigned to the "xmlns" attribute is the link to the schema which describes how a well formed SPASE description can be created. This is used to validate the content of a SPASE description. The "Version" tag contains the version number of the SPASE model used in the description.

An example SPASE XML description for a person resource is:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Spase  xmlns="http://www.spase-group.org/data/schema/spase-2_3_2.xsd">
<Version>2.3.2</Version>
<Person>
    <ResourceID>SPASE://Contact/JohnSmith</ResourceID>
    <ReleaseDate>2006-09-01T00:00:00</ReleaseDate>
    <PersonName>John Smith</PersonName>
    <OrganizationName>SPASE Consortium</OrganizationName>
    <Address>One SPASE Way, USA</Address>
    <Email>John.Smith@spase-group.org</Email>
    <PhoneNumber>1-555-555-1212</PhoneNumber>
</Person>
</Spase>
```

which describes the fictitious person John Smith. As you can see an XML description is not the easiest to read form for a person, but it's very easy for systems to parse and share. 

