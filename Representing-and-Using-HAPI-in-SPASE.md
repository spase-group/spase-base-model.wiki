How to represent HAPI in SPASE

2021-03-24,  1900 UT (1200 PDT, 1500 EDT, 2000 CET)
 
Attendees: Reine Chimiak, Bernie Harris, Aaron Roberts, Baptiste Cecconi, Lee Bargatze, Jeremy Faden, Jon Vandegriff

Here is a summary of the main points.  A cleaned-up version belongs on a SPASE wiki at some point so that we can remember the reasons behind our decisions.

1. It was agreed to capture HAPI access using the top-level URL for the HAPI server and then require the product key to be provide as well.

2. Reine plans to update SPASE records for CDAWeb, likely using some handy XSLT that Bernie resurrected and tweaked during the call. Lee may help with this, and will coordinate any activity with Reine.  Lee will update his IDL code so that any new SPASE records also include the HAPI access element.

3. If a SPASE record has multiple HAPI products in it (datasets in HAPI parlance), each will have its own access element with a unique product key.  Reine says there are a handful of these in CDAWeb and they can be handled manually.

4. There are display issues within the HDP that now require code in between a SPASE record and the rendering of it in HTML.

5. The <Description> inside <AccessURL> should be something that describes the HAPI-based access, and could really be left blank, or just be some generic text that helps users understand what HAPI access is, like this:

6. It was decided that for now, there will not be any version info in the <Style> element, which should just be <HAPI>.  HAPI itself can indicate what version it is, and, most importantly, this mechanism for finding out the version is the same for all versions.  If this ever changes, we would need to add another <Style>. 
For and EPN service, it is harder to find out what version the service is, and since the column names change in different versions, queries must get the version right in order to work.  
I think Baptiste thought of a way to manage this, but I am not sure if this was resolved.

7. SPASE records for non-CDAWeb entities that also have HAPI access will need to be updated manually. This will be done over time, and the job falls mainly on the curators of the HAPI server providing the access.  This could be done in several ways:
a. The easiest way is if the providers grab the SPASE records to be modified, then make the updates, and return to Reine (presumably as a pull request in GitHub?)
b. Another option would be for someone (again, most likely the HAPI provider) to create a table of HAPI product key versus SPASE ID, accounting somehow for any many-to-one mappings from SPASE to HAPI. 
c. if a HAPI provider uses the optional “resourceID” metadata element in the info response for a dataset, and if this ID is a SPASE ID, then that establishes a solid link between the HAPI roduct key (dataset id) and SPASE ID.

8. The enclosing <AccessInformation> element needs a repository ID, which is obvious for CDAWeb, and otherwise must be defined by the provider who is adding a HAPI access method to their data.

9. For HAPI data, the <Format> under <AccessInformation> is for now going to be CSV, and if SPASE decides to make this a list, it could be updated.

10. If possible, the <AccessInformation> should also include these elements, shown with their preferred values:
  <Availability>Online</Availability>
  <AccessRights>Open</AccessRights>

11. The same arrangement for HAPI access can also be used for das2 access

12. Baptiste will also use a similar mechanism for TAP access mechanisms. He will provide an example to show how this works.  TAP offers access to tables, which may contain more than one HAPI dataset (I think this is right).


Here examples

Simplest possible <AccessInformation> that is valid SPASE and useful to a HAPI client:
```
<AccessInformation>
  <RepositoryID>spase://SMWG/Repository/NASA/GSFC/SPDF</RepositoryID>
  <AccessURL>
    <Name>CDAWeb HAPI Server</Name>
    <URL>https://cdaweb.gsfc.nasa.gov/hapi</URL>
    <Style>HAPI</Style>
    <ProductKey>AC_K0_MFI</ProductKey>
  </AccessURL>
  <Format>CSV</Format>
</AccessInformation>
```
Note:  <Name>, <Style>, and <ProductKey> are optional in SPASE, but <ProductKey> is absolutely required by HAPI clients.


With some other optional elements and their preferred / default values:
```
<AccessInformation>
  <RepositoryID> spase://SMWG/Repository/NASA/GSFC/SPDF</RepositoryID>
  <Availability>Online</Availability>
  <AccessRights>Open</AccessRights>
  <AccessURL>
    <Name>CDAWeb HAPI Server</Name>
    <URL>https://cdaweb.gsfc.nasa.gov/hapi</URL>
    <Style>HAPI</Style>
    <ProductKey>AC_K0_MFI</ProductKey>
    <Description>Web service access to this product using the HAPI interface.</Description>
  </AccessURL>
  <Format>CSV</Format>
  <Encoding>ASCII</Encoding>
</AccessInformation>
```


Additional inputs from Baptiste:

Note on TAP access points: For TAP, client should follow the TAP specification for forming queries: https://www.ivoa.net/documents/TAP/ 

Example for a TAP interface on a table containing events:
```
<AccessInformation>
  <RepositoryID>spase://SMWG/Repository/PADC/MASER</RepositoryID>
  <Availability>Online</Availability>
  <AccessRights>Open</AccessRights>
  <AccessURL>
    <Name>TAP server</Name>
    <URL> http://voparis-tap-maser.obspm.fr/tap</URL> 
    <Style>TAP</Style>
    <ProductKey>tfcat.leblanc_nda_jupiter_emi</ProductKey>
    <Description>TAP access point to Leblanc et al. 1981-1993 Jovian radio emission catalogue</Description>
  </AccessURL>
  <Format>VOTable</Format>
  <Encoding>ASCII</Encoding>
</AccessInformation>
```
Example for a TAP interface on a table containing a metadata catalogue for a data collection:
```
<AccessInformation>
  <RepositoryID>spase://SMWG/Repository/CDN</RepositoryID>
  <Availability>Online</Availability>
  <AccessRights>Open</AccessRights>
  <AccessURL>
    <Name>TAP server</Name>
    <URL> http://vogate.obs-nancay.fr/tap</URL> 
    <Style>TAP</Style>
    <ProductKey>nda.epn_core</ProductKey>
    <Description>TAP access point to the NDA collection metadata catalogue, following the EPNcore 2.0 specification.</Description>
  </AccessURL>
  <Format>VOTable</Format>
  <Encoding>ASCII</Encoding>
</AccessInformation>
```
Example for a Das2 interface on dataset:
```
<AccessInformation>
  <RepositoryID>spase://SMWG/Repository/CDN</RepositoryID>
  <Availability>Online</Availability>
  <AccessRights>Open</AccessRights>
  <AccessURL>
    <Name>Das2 server</Name>
    <URL>https://das2server.obs-nancay.fr/das2/server</URL> 
    <Style>Das2</Style>
    <ProductKey>Nancay/NDA/Routine/routine_jup_lh</ProductKey>
    <Description>Das2 access to NDA Routine Jupiter LH polarized component</Description>
  </AccessURL>
  <Format>das2stream</Format>
  <Encoding>binary</Encoding>
</AccessInformation>
```
There is an <AccessURL> element in SPASE  (XSD Schema)
```
<xsd:complexType name="AccessURL">
  <xsd:annotation>
    <xsd:documentation xml:lang="en"> Attributes of the method for accessing a resource including a URL, name and description. </xsd:documentation>
  </xsd:annotation>
  <xsd:sequence>
    <xsd:element name="Name" type="spase:Name" minOccurs="0" maxOccurs="1"/>
    <xsd:element name="URL" type="spase:URL" minOccurs="1" maxOccurs="1"/>
    <xsd:element name="Style" type="spase:Style" minOccurs="0"
        maxOccurs="1"/>
    <xsd:element name="ProductKey" type="spase:ProductKey" minOccurs="0"
        maxOccurs="unbounded"/>
    <xsd:element name="Description" type="spase:Description" minOccurs="0"
        maxOccurs="1"/>
    <xsd:element name="Language" type="spase:Language" minOccurs="0"
        maxOccurs="1"/>
</xsd:sequence>
</xsd:complexType>
```

