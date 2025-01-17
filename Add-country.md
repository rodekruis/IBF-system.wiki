## GUIDE: Add new country

Adding a new country, by definition also involves adding at least 1 disaster-type. Adding additional disaster-types beyond this, can therefore be deduced from the same guideline.

### Add country in local dev setup

The below guide ASSUMES:
- pre-existing `disasterType`
- only pre-existing `indicators` and `layers`

1. Add country to [`countries.json`](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/scripts/json/countries.json)
  - Add all properties in line with existing examples. Use dummy data first if needed. Collect correct data. 
  - Add initial disaster-type to `disasterTypes` array, following [disaster-type.enum](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/api/disaster/disaster-type.enum.ts).
  - Add initial disaster-type to `countryDisasterSettings` 
    - Fill in generic required settings
      - `disasterType`: same as above
      - `adminLevels`: which administrative levels the user can navigate to.
      - `defaultAdminLevel`: which administrative level to load by default (should be highest `adminLevel`) 
      - `activeLeadTimes`: which leadTimes to load. (NOTE: typhoon & drought contain all possible leadtimes here)
      - `eapLink`: link to EAP/SOP/About trigger doc.
    - Fill in generic non-required settings
      - `isEventBased` (default: false)
      - `enableEarlyActions` (default: true)
      - `enableStopTrigger` (default: true)
    - Fill in disaster-type-specific settings
      - drought: `droughtSeasonRegions`, `droughtRegions`, `droughtEndOfMonthPipeline`, `showMonthlyEapActions`
      - floods: `eapAlertClasses`
2. Include administrative boundary data
  - You need an admin-boundary file for each adminLevel defined above 
  - Collect the data from appropriate source and document where/when it was collected.
  - Typically the data is simplified using e.g. mapshaper.org to reduce data size.
  - Required format: `geojson`.
    - All `features` should be of type `MultiPolygon`, not `Polygon`
  - Required file name: <countryISO3code>_adm<adminLevel>.json 
  - Required field names:
    - `ADM<adminLevel>_PCODE` 
    - `ADM<adminLevel>_EN` 
    - `ADM<adminLevel - 1>_PCODE` (parentPlaceCode)
  - Add the files to `API-service/src/scripts/git-lfs/admin-boundaries`
  - It will be automatically included in seed-script 
3. Set up dynamic layers
  1. Dynamic admin-area layers
    - In [`indicator-metadata.json`](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/scripts/json/indicator-metadata.json), add `countryCodeISO3` for:
        - `alert_threshold`: this is a required indicator, indicating trigger/warning status per admin-area 
        - Also required is the main exposure indicator, as defined per `disasterType` as `actionsUnit` in [`disasters.json`](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/scripts/json/disasters.json)
        - Not required, so can be done later: 
          - any other pre-existing indicators that are relevant for this country
          - add any new indicators for this country, in line with existing examples.
          - same for pre-existing or new layers in [`layer-metadata.json`](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/scripts/json/layer-metadata.json), in line with existing examples.
  2. Set up dynamic raster layers
    - This deals with dynamic raster layers, e.g. `flood_extent` for `floods`
    - In [`layer-metadata.json`](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/scripts/json/layer-metadata.json), add `countryCodeISO3` for any pre-existing or new layers with type=`wms`.
    - You also need to set up the respective Geoserver layers for this. See point (7) below.
  3. Set up dynamic point layers
    - Currently only example is `typhoon_track` for `typhoon`, which comes with custom modules in code, and is not easily extendable. 
    - NOTE: `dynamic` refers here to the location of the points. Static point data (see point 5) can also have dynamically updated properties (e.g. exposure status), but not the location itself.
4. Create mock data for dynamic layers
  - You need to define scenarios `trigger` and `no-trigger`.
  - In scenario `trigger` define at least 1 event.
  - For this event, create mock data for 
    - each dynamic admin-area `indicator` and `adminLevel` defined above.
    - each dynamic raster layer defined above
    - each dynamic point/lines layer defined above
  - See [specific mock data guide](https://github.com/rodekruis/IBF-system/wiki/Add-mock-scenario) for more details.
5. Setup static layers
  1. Static admin-area layers
    - Add any pre-existing or new static admin-area layers in `indicators.json`, in line with other examples.
    - There are no required static layers for a working portal, but typically `populationTotal` per admin-area is added.
    - Include seed-data for every layer
    - See specific guide: TO DO 
  2. Static raster layers
    - Add any pre-existing or new static admin-area layers in `layers.json` with `type=wms`, in line with other examples.
    - There are no required static layers for a working portal, but typically `population` raster is added.
    - Include seed-data for every layer in the (gitignored) `input` folder in [raster-files](https://github.com/rodekruis/IBF-system/blob/44c75e342e1afc658527b2f01e82acb6d6f23ed7/services/API-service/geoserver-volume/raster-files) folder.
    - Create a Geoserver layer for each layer, similar to how that is done for dynamic layers in point (7) below.
  3. Static point layers
    - Add any pre-existing or new static point or line layers in 'layers.json' with `type=point`, in line with other examples.
    - Required layers
      - For `floods`: `glofas_stations`
    - No other required layers, but typically `red_cross_branches` is added. 
    - Include seed-data for every layer
  4. Static line layers
    - This currently deals with `roads` and `buildings` in `flash-floods` only, and comes with specific custom code modules.
    - See specific guide: TO DO
6. Process (dummy) layer descriptions for all added layers and indicators in XLSX 
  - NOTE: the below is not ideal, but currently needed, as otherwise any changes in `indicator-metadata.json` and `layer-metadata.json` might be overwritten inadvertently.
  - after adding all indicators and layers, run ['_add-info-popup-xlsx-columns.js`](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/scripts/json/_add-info-popup-xlsx-columns.js)
  - paste the resulting (gitignored) `new-lines.csv` at the bottom of [`layer-popup-info.xlsx`](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/scripts/json/layer-popup-info.xlsx)
  - order all columns again by the first 3 columns (in that order) and save
  - run ['_convert-layer-info-popup-xlsx-to-json.js`](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/scripts/json/_convert-layer-info-popup-xlsx-to-json.js)
  - open and save `indicator-metadata.json` and `layer-metadata.json` to apply prettier formatting again.
  - See for more details: [`README.md`](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/scripts/json/README.md)
7. Set up Geoserver
  - For any `wms` layer in `layer-metadata.json`, you need to set up Geoserver stores and layers for every possible `leadTime`
  - You need some (mock) data to do this, so see `Mock raster data` in [Add/update mock scenarios to IBF](https://github.com/rodekruis/IBF-system/wiki/Add-mock-scenario) on where to place this.
  - Subsequently run the mock `trigger` scenario, which automatically creates a file per relevant `leadTime`
  - Log into the [local Geoserver interface](http://localhost:8081/geoserver)
  - Create a store per `leadTime` (so for e.g. `drought` this means 12 times, for all months of the year)
    - with name `<layerName>_<leadTime>_<countryCodeISO3>` 
    - and pointing to the right location `file:workspaces/ibf-system/ibf-pipeline/output/<subfolder>/<filename.tif>`
  - Create a layer per store with same name and set the right style under `Publishing`
  - Test if file is referenced correctly through `Layer Preview` and choosing `OpenLayers` format.
  - Test if Geoserver layer is correctly found by portal by seeding & mocking and toggling on the respective layer in the portal 
8. Add `Early actions`
  - Not needed if `enableEarlyActions=false` in `countries.json`
  - Otherwise, add early actions to [EAP-actions.json](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/scripts/json/EAP-actions.json) for right `countryCodeISO3` and `disasterType`
  - `areaOfFocus.id` relates to [areas-of-focus.json](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/scripts/json/areas-of-focus.json)
  - If real data not available yet, dummy data can be added.
  - Note that the `month` property is only applicable if `showMonthlyEapActions=true` in `countries.json`. 
9. Set up notifications
  1. Set up email via Mailchimp
    - In Mailchimp 
      - Add a new tag `<countryCodeISO3> Test` to all developer-users in the audience 
      - Add a new segment `<countryCodeISO3> Test`, referring to this new tag 
      - Get the segment ID by  
        - Go to https://us18.admin.mailchimp.com/lists/segments?id=144018 
        - right-click right segment > copy link address 
        - paste it somewhere and deduce the segmentId from the URL 
      - Add the tag in .env MC_SEGMENTS as `<countryCodeISO3>_<disasterType>:<segmentId>` on local, ibf-test and ibf-demo
      - You can immediately create the producion tag+segment also as `PROD - <countryCodeISO3> <disasterType>`
    - In code
      - Add country in [`notification-info.json`](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/scripts/json/notification-info.json)
      - Add trigger statement 
      - Add logo
        - Paste all country logos from `countries.json` together in one .png
        - Upload to Mailchimp > Content Studio > My Files > Upload 
        - Get the URL by selecting the picture > Expand 'View Details' > Copy URL 
        - Paste it in notification-info.json 
      - If applicable: set up WhatsApp or Telegram group, and add the link to join this group via `linkSocialMediaUrl`
      - Test sending an email by (loading triggered mock data first and) calling the `/api/notification/send` endpoint. 
  2. Set up WhatsApp via Twilio
    - TO DO
10. Set up country-specific user
  - Add user to [users.json](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/scripts/json/users.json)
11. Set up manuals
  - Make video manual: Upload on Youtube + edit link in bit.ly account (see IBF video manuals in Wiki) 
  - Make PDF manual: Upload to https://510ibfsystem.blob.core.windows.net/manuals/IBF%20Manual-<country>-Published.pdf 
12. Add country-specific settings in code
  - Add `countryCodeISO3` to [`country-time-zone-mapping.ts`](https://github.com/rodekruis/IBF-system/blob/master/services/API-service/src/api/country/country-time-zone-mapping.ts)


### Add country on production

For adding the new country to production, we cannot use seed-scripts like above. Instead, process all the data changes preferably via migration files, or otherwise manualy.

1. Possible to update via API endpoints (manually) or underlying methods (migration files)
  - Upload country (paste whole countries.json or just the new country)
    - NOTE: watch out that whenever pasting whole countries.json to always remove first any countries/disaster-types that should be/stay deactivated on production 
  - Update notification-info (paste whole notification-info.json or just the new country) 
  - Upload admin-boundaries (once per admin-level) 
  - NOTE: this may fail for the defaultAdminLevel if there has ever been a trigger event already for this country. If so, find a work 
  - Update indicator-metadata and layer-metadata (paste whole *.json) 
  - Update static admin-area data (CSV files) 
  - Update EAP-actions (paste whole json or just the new actions) 
  - Update any point/lines layers (red cross branches, glofas stations, etc.) 
  - Create new country user and store password in Bitwarden 
2. Must currently be updated directly in database (manually) or via raw queries (migration files)   
  - Add new country to dunant-user: `INSERT INTO "IBF-app".user_countries("user", country) VALUES('dunant@redcross.nl', '<countryCodeISO3>')`
  - If applicable: add/update  
    - disaster
    - lead-times
    - areas-of-focus


### Other

3. Add static admin-area layers  
  - Add indicator to indicator-metadata.json 
  - Add countryCode in country_codes 
  - If layer should also be shown in middle column: add country to aggregateIndicator as well 
  - Set dynamic = false 
  - Set colorBreaks if applicable (check with data-dev for specific classes/breaks) 
  - Add data to API-service/src/scripts/git-lfs/admin-area-data 
  - Add section in seed-admin-area-data.ts, in line with existing examples
  - If it is a static layer that will be updated (like Hotspot and IPC layers Ethiopia), then  
    - also add the layer to Add layer to API-service/src/api/admin-area-dynamic-data/enum/dynamic-data-unit.ts 
    - and test the respective pipeline(s) with data-dev 

4. Add dynamic admin-area layers  

 
