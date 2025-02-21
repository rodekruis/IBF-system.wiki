## Table of Contents
1. [Point data](#point-data)
2. [Line data](#line-data)
3. [Admin area data](#admin-area-data)
4. [Raster data](#raster-data)
5. [Update configuration](#update-configuration-admin-only)

---

### Point data

- Static point data can be updated via an API-call 
- [Swagger endpoint](https://ibf-demo.510.global/docs#/point-data/PointDataController_uploadCsv)
- See possible values for `pointDataCategory` [here](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/api/point-data/point-data.entity.ts)
- See examples of CSV's [here](https://github.com/rodekruis/IBF-system/tree/master/services/API-service/src/scripts/git-lfs/point-layers) 
  -`lat`/`lon` are the required geo columns  
- Notes
  - This API-call will first remove all existing entries for the same `countryCodeISO3` and `pointDataCategory`
  - Static points might be related to pipelines, in case the pipeline uploads e.g. an exposure status of the point (MWI flash-floods) or forecast data about Glofas stations (floods). Make sure that in this case the identifiers of the updated data in IBF-Portal match with the data used in the pipelines.  
  - When uploading new data, all existing data for the given `countryCodeISO3` and `pointDataCategory` will be set to `active:false` but will stay in the database. This way also the dynamic data associated with these assets can stay in the database.
  - On **GloFAS stations**: DO NOT inadvertently update existing Glofas station coordinates from the original source, because a manual correction to these coordinates has been made. 

### Line data

- The current only examples of this are roads and buildings in Malawi Flash-floods
- [Swagger endpoint](https://ibf-demo.510.global/docs#/lines-data/LinesDataController_uploadCsv) > Also used for polygon data, even though it's called 'lines-data'
- Possible values for `linesDataCategory` are `roads` and `buildings`
- See examples of CSV's [here](https://github.com/rodekruis/IBF-system/tree/master/services/API-service/src/scripts/git-lfs/lines-layers) 
  - `wkt` is required geo column
- same Notes as above for `Point data`


### Admin area data

- Update static admin-area data, such as e.g. population per admin-area. 
- [Swagger endpoint](https://ibf-demo.510.global/docs#/admin-area-data/AdminAreaDataController_uploadCsv)

### Raster data

- Update static raster data, such as e.g. population raster
- This is not possible via API at the moment

## Update configuration (admin only)

In addition to static data, configuration data can also be updated via API. This involves:
- [admin areas](https://ibf-demo.510.global/docs#/admin-areas/AdminAreaController_addOrUpdateAdminAreas)
  - See [this section in Add country guide](https://github.com/rodekruis/IBF-system/wiki/Add-country#2-add-administrative-boundaries) for requirements
- [event areas](https://ibf-test.510.global/docs#/admin-areas/AdminAreaController_addOrUpdateEventAreas)
- [country settings](https://ibf-demo.510.global/docs#/country/CountryController_addOrUpdateCountries)
- [notification info settings](https://ibf-demo.510.global/docs#/country/CountryController_addOrUpdateNotificationInfo)
- [early actions](https://ibf-demo.510.global/docs#/eap-actions/EapActionsController_addOrUpdateEapActions)
- [indicator metadata](https://ibf-demo.510.global/docs#/metadata/MetadataController_addOrUpdateIndicators)
- [layer metadata](https://ibf-demo.510.global/docs#/metadata/MetadataController_addOrUpdateLayers)

In addition, there are some settings, which can currently not be updated via API yet.
- disaster settings
- lead times
- areas of focus