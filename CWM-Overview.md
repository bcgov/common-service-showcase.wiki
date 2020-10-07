 # Common Web Mapping Service

## Summary

The Common Web Mapping (CWM) Service is a small, client-side map viewer designed to be embedded within NRM transactional applications. The CWM Service provides access to a variety of data sources including up-to-the-minute spatial data from the NRM operational databases as well as point-in-time spatial data from the BC Geographic Warehouse (BCGW). The CWM Services supports real-time access to external spatial data sources using the Web Mapping Service (WMS) and Web Feature Service (WFS) 
standards-based protocols.

### Compatibility

The CWM Service utilizes an HTML client component based upon CSS, HTML5 and JavaScript technology. The CWMS client component provides a simple API that enables client pages to interact with the map display and underlying spatial data. Spatial data types supported by the CWM Serviceinclude WKT, GPX, KML, GML, GeoJSON, and Shapefile. 

## Capabilities

The CWM Service provides functionality that can be configured to support the requirements of the line-of-business application. These functions include:

 * Display of (multiple)  tiled base maps
 * Access to web map services that provide spatial data for display and querying
 * Access to spatial query services that support location searching and geocoding
 * Creating and edit spatial geometry for viewing
 * Measure distance and area
 * Import/export spatial datasets in a variety of formats, including WKT, GPX, KML, GeoJSON, GeoMark and shapefiles
 * Save geometry to the database
 * Print maps

## Common Web Mapping Service (CWM) Application Programming Interface (API) Definitions

The Open API (Swagger) definition for the CWM API's can be found in the API Store.  
* Common Web Mapping: https://apistore.nrs.gov.bc.ca/store/apis/info?provider=admin&version=v1&name=cwm-cwms-api  
* Feature Class Service: https://apistore.nrs.gov.bc.ca/store/apis/info?provider=admin&version=v1&name=cwm-fcs-api (broken)  
* Map Image Service: https://apistore.nrs.gov.bc.ca/store/apis/info?provider=admin&version=v1&name=cwm-mis-api  
* Spatial Overlay Service: https://apistore.nrs.gov.bc.ca/store/apis/info?provider=admin&version=v1&name=cwm-sos-api  
 
Documentation for the Common Web Mapping API's and code samples can be found in Confluence.  
* Common Web Mapping Service: [cwms-api](https://apps.nrs.gov.bc.ca/int/confluence/display/DO/cwms-api)   
* Feature Class Service: [cwm-fcs-api](https://apps.nrs.gov.bc.ca/int/confluence/display/DO/cwm-fcs-api)  
* Map Image Service: [cwm-mis-api](https://apps.nrs.gov.bc.ca/int/confluence/display/DO/cwm-mis-api)  
* Spatial Overlay Service: [cwm-sos-api](https://apps.nrs.gov.bc.ca/int/confluence/display/DO/cwm-sos-api)  

## Developer
The Common Web Mapping (CWM) Service is a small, client-side map viewer designed to be embedded in line-of-business applications. CWM Service provides access to a variety of data sources including current transactional data from the NRS operational database as well as point-in-time data from the BC Geographic Warehouse (BCGW).
 # The CWM Systems includes four APIs; documentation for these API's may be found at:
 ## [Documentation for the CWMS API|https://apps.nrs.gov.bc.ca/int/confluence/display/DO/cwms-api]
 ## [Documentation for the CWM Feature Class API|https://apps.nrs.gov.bc.ca/int/confluence/display/DO/cwm-fcs-api]
 ## [Documentation for the CWM Map Image Generator API|https://apps.nrs.gov.bc.ca/int/confluence/display/DO/cwm-mis-api]
 ## [Documentation for the Spatial Overlay Service API|https://apps.nrs.gov.bc.ca/int/confluence/display/DO/cwm-sos-api]
 #  The On-line Developers Guide for CWM v1.8 is available [here|https://portal.nrs.gov.bc.ca/cwmc-lib/v1.8.0/sdk/docs/developer-guide.html].
 # The CWM showcase application is available [here|https://portal.nrs.gov.bc.ca/cwmc-lib/v1.8.0/sdk/examples/showcase/].
 # The CWM Software Development Kit (SDK) is available [here|https://portal.nrs.gov.bc.ca/cwmc-lib/v1.8.0/sdk/].

## Additional Resources  

[BC Webmaps Options](https://bcgov.github.io/bcwebmaps-options/)  
[CWM Developer's Guide](https://portal.nrs.gov.bc.ca/cwmc-lib/v1.7.0/sdk/docs/developer-guide.html)  
[CWM showcase application](https://portal.nrs.gov.bc.ca/cwmc-lib/v1.7.0/sdk/examples/showcase/)  

Documentation

| Open API definitions                                         | Documentation on Confluence                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [Web Mapping](https://apistore.nrs.gov.bc.ca/store/apis/info?provider=admin&version=v1&name=cwm-cwms-api) | [Common Web Mapping Service](https://apps.nrs.gov.bc.ca/int/confluence/display/DO/cwms-api) |
| [Feature Class](https://apistore.nrs.gov.bc.ca/store/apis/info?provider=admin&version=v1&name=cwm-fcs-api) | [Feature Class Service](https://apps.nrs.gov.bc.ca/int/confluence/display/DO/cwm-fcs-api) |
| [Map Image](https://apistore.nrs.gov.bc.ca/store/apis/info?provider=admin&version=v1&name=cwm-mis-api) | [Map Image Service](https://apps.nrs.gov.bc.ca/int/confluence/display/DO/cwm-mis-api) |
| [Spatial Overlay](https://apistore.nrs.gov.bc.ca/store/apis/info?provider=admin&version=v1&name=cwm-sos-api) | [Spatial Overlay Service](https://apps.nrs.gov.bc.ca/int/confluence/display/DO/cwm-sos-api) |



