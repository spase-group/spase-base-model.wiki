# SPASE 3.0 Requirements

## AccessInformation.
Need to support:
   - Allow multiple Format/Encoding - will required encapsulating Format/Encoding in a tag (TBN)
   - RespositoryID specific to AccessURL

## PublicationInfo
Consolidate all publication information into PublicationInfo
   - Include DOI inside PublicationInfo

## Paramters
Allow more explicit grouping of parameters. Current Set defines grouping.
   - Either change Set to "Dataset" or enclose Parameter tags in a Dataset with Name and Description elements.

## Provider Info
Group provider attributes under a ProviderInfo tag
   - Move ProviderName, Provider ResourceName, ProviderProcessingLevel, ProviderVersion under ProviderInfo.
   - Consider moving ProcessLevel under ProviderInfo

