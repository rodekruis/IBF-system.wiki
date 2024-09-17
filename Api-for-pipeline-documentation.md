# API for pipeline documentation

This documentation is meant to make clear to pipeline owners how to exactly call IBF-system's API correctly. 
- This is relevant both for internal (510) pipeline owners and for external pipeline owners. 
- This goes further than how to accomplish 1 successful API-call, but aims to make clear which complete "set" of API-calls is needed for a correct working IBF-portal. This differs per disaster-type. 
- It also aims to make clear which different scenarios there are. This also differs per disaster type. There is always at least 'trigger' vs. 'no trigger'. But for example disaster type 'typhoon' contains 'event below trigger', 'event without landfall', etc.


## Complete pipeline upload

A complete update of the IBF-portal, consists of a set of API-calls.

### Floods

#### General structure of pipeline
- Start a loop per Glofas station, which is agreed to be the definition of an `event` for `floods`. It is theoretically possible to change event-definition (to e.g. river basin), but this should be agreed with IBF dev team beforehand.
  - For each station: determine calculated leadTim
- Lead time: Next, determine the lead time per event, which is defined as the first day (between 0-day and 7-day) when the forecast exceeds a threshold.
  - TODO: note on multiple thresholds here?
- Next start a loop over all stations that exceed a threshold
  - Define `leadTime` as the above identified first leadTime 

1. `/admin-area-dynamic-data/exposure` > [example](https://ibf-demo.510.global/docs/#/admin-area-dynamic-data/AdminAreaDynamicDataController_exposure)
- This is the main API-call which uploads dynamnic indicators per admin-area.
- This is called once for every `eventName`, which is agreed to be defined per Glofas station. It is theoretically possible to change event-definition (to e.g. river basin), but this should be agreed with IBF dev team beforehand.
- Within the event-loop, start a loop over every `adminLevel` defined in IBF-system settings
- Within this loop, make an API-call per `dynamicIndicator` defined in IBF-system settings
- Always include as dynamic indicator `alert_threshold`. 
  - This has value 0 (no alert) or 1 (trigger alert) per admin-area. 
  - Only for disaster-type `floods` it is now also possible to upload values 0.3/0.7 to signify low/medium warnings. This should be the case for exactly those admin-areas mapped to Glofas stations with `eapAlertClass` = `min`/`med` (see info for `point-data/dynamic` API-call below).
  - The API-call with this indicator should always be done last. 
- Also always included is the main exposure indicator (called `actionUnit` in `disasters.json`), e.g. `population_affected`. This is the default colour layer in the map, is mentioned in the speech bubble per admin-area, etc. 
- Also may be included are additional dynamic indicator, e.g. `windspeed` or `population_affected_u5`. This is optional.
- E.g. with 2 `events`, 3 `adminLevels` and 5 `dynamicIndicators` this means 2 * 3 * 5 = 30 API-calls.

2. `/event/triggers-per-leadtime` > [example](https://ibf-demo.510.global/docs/#/event/EventController_uploadTriggersPerLeadTime)
  - This API-call is used to upload wheter there is a trigger yes/no per lead-time in the timeline.
  - For the `active leadTimes` (e.g. `5-day` in Uganda) this would not be necessary, as it is already inferred from the exposure data (bullet 1). For the other ones it is necessary.
  - This functionality is only used for `Floods` at the moment, for all other disaster-types `non-active leadTimes` are not shown as triggered.
  - The `triggered` property per `leadTime` is used to signify no alert vs any alert (trigger or warning). (NOTE the property name is old and now confusing, and should be changed.)
  - The `thresholdReached` per `leadTime` is used to distinguish trigger alerts from warning alerts. This means it should be `false` if the model run contains warnings only. It should be `true` if at least some trigger alert is included.

3. `point-data/dynamic` > [example](https://ibf-demo.510.global/docs/#/point-data/PointDataController_uploadDynamicPointData)
  - Used for uploading Glofas station dynamic data
  - For Glofas data, a separate API-call must be made for each `key`: `forecastLevel`,`forecastReturnPeriod`,`triggerLevel`,`eapAlertClass`
  - `eapAlertClass` must be one of the values `no`,`min`,`med` or `max`, where the first means no alert, the last means trigger alert, and the middle categories represent lower threshold (optional to use by country pipeline).
  - Note that the pipeline can decide per country on what basis/logic to put stations in a certain `eapAlertClass`, e.g. based on `Glofas probability` or on `Return period`.
  - [OLD] `/glofas-stations/triggers` > [example](https://ibf-demo.510.global/docs/#/glofas-stations/GlofasStationController_uploadTriggerDataPerStation)
  - The endpoint to use changed recently, but this old endpoint is kept in for a grace period. Using either one will work. Each has their own input-format though (see example links)


4. `/admin-area-dynamic-data/raster/{disasterType}` > [example](https://ibf-demo.510.global/docs/#/admin-area-dynamic-data/AdminAreaDynamicDataController_postRaster)
  - Used for uploading the flood extent raster.
  - The file name should be `flood_extent_<leadTime>_<countryCodeISO3>.tif`
  - Note that multiple events with the same `leadTime` should be aggregated into one .tif first. This implies the aggregation and API-calls should be done after the loop over events. 

5. `/event/event-map-image/{countryCodeISO3}/{disasterType}/{eventName}` > [example](https://ibf-demo.510.global/docs/#/event/EventController_postEventMapImage)
  - Optional: Only `South Sudan`
  - To complete

### Typhoon - additional API-calls

6. `/typhoon-track` > [example](https://ibf-demo.510.global/docs/#/typhoon-track/TyphoonTrackController_uploadTyphoonTrack)
  - To complete

### Flash floods - additional API-calls

4. `/admin-area-dynamic-data/raster/{disasterType}` > [example](https://ibf-demo.510.global/docs/#/admin-area-dynamic-data/AdminAreaDynamicDataController_postRaster)
  - This bullet is deliberately numbered 4, because it is the same endpoint as already mentioned above under `Floods`. It works the same in both cases, but is listed separately for each disaster type it is relevant for, with its own specific notes.
  - The filename is defined as `flood_extent_<leadTime>_<countryCodeISO3>.tif`.
  - This means that if there are 2 events with the same `leadTime`, they have to be combined in the same flood extent tif-file.
  - The flood extent should always be uploaded with the same bounding box, even if the event area is smaller.

7. `point-data/dynamic` >  [example](https://ibf-demo.510.global/docs/#/point-data/PointDataController_uploadDynamicPointData)
  - Call this to upload dynamic attributs of point assets, per `pointDataCategory` and optionally per `leadTime`
  - The `fid`s has to match with the `fid`s of the initial (static) set of point assets data.
  - Used for uploading `exposure` of schools/health sites/waterpoints
    - with `key=exposure` and `pointDataCategory`=schools/health sites/waterpoints
    - Only exposed `fid`s are uploaded, not the non-exposed ones.
  - Also used for uploading dynamic attributes of `gauges`
    - with `pointDataCategory=gauges` and `key=waterLevel/waterLevelPrevious/waterLevelReference`
  - [OLD] `/point-data/exposure-status` > [example](https://ibf-demo.510.global/docs/#/point-data/PointDataController_uploadAssetExposureStatus)
  - The endpoint to use changed recently, but this old endpoint is kept in for a grace period. Using either one will work. Each has their own input-format though (see example links)

8. `/lines-data/exposure-status` > [example](https://ibf-demo.510.global/docs/#/lines-data/LinesDataController_uploadAssetExposureStatus)
  - Call this to upload a set of exposed line assets (which means `roads` and `buildings` in practice), per `leadTime`.
  - The set of `exposedFids` has to match with the `fid`s of the initial (static) set of point assets data.
  - Only exposed `fid`s are uploaded, not the non-exposed ones.

#### Other Flash floods specific notes
- After an event has started, the pipeline will keep uploading it with `leadTime` = `0-hour` for 5 days, without changing the forecast values any more. This means the event will stay visible in the portal long enough to still act upon. NOTE: the pipeline owner could deviate from th number 5, but shouldn't without agreeing first.
- To upload a `warning` instead of a `trigger`, keep everything the same, but make sure that `alert_threshold` = 0 for all areas. NOTE: that it is agreed that warnings are only uploaded for `leadTime` of more than 12 hours. The pipeline owner could deviate from this, but shouldn't without agreeing first.
- `no-trigger` scenario is uploaded with `leadTime` = `1-hour` and `eventName = NULL` (unlike `warning` above where `eventName` is filled)
- Only `leadTimes` 1-12/15/18/21/24/48 hours are defined. If the pipeline calculates un unavailable leadTime, this is rounded down.
- Also non-exposed Traditional Authorities within an exposed district/event are uploaded with `alert_threshold`=0 and `population_affected` present.



## General notes on Timing

- Different disaster-types have different periodic updates:
  - Floods (daily)
  - Heavy rainfall (daily)
  - Dengue/Malaria (monthly)
  - Drought (monthly)
  - Typhoon/Flash-floods (6-hourly)

- The update frequency of a pipeline cannot be unilaterally changed, as there is code in the API and portal that is hard-coded on this.
- If there is another update from the pipeline within the same period, this will replace existing data from that period. So for floods, a 2nd upload on the same day will replace the 1st one. For drought, a second upload in the same month, etc.
- IMPORTANT: Every endpoint contains an optional `date` attribute, with timestamp format.  
  - If not set, it will be assumed that the moment of upload is also the time period this data is about.
  - This however not always suffices. For example if the input-data for a monthly pipeline is supposed to be available the 25th of September, but is late. Then the pipeline can keep checking daily for availability, but if it's only available on October 2nd, and the pipeline will then process and upload, the IBF-system should know that this is data about September and not about October. 
  - This can be done by filling in the `date` attribute with any timestamp in September. In principle, day and time do not matter. Obviously. day does matter for daily pipelines and time does matter for 6-hourly pipelines. 
  - The `date` attribute is also important for developing/testing/simulating/demo-ing purposes, where you may want to mock a different moment of upload. Or simulate 7 daily uploads after each other very quicly, by each time filling in the `date` attribute with the next day. Etc.


  ## Scenarios

  Generally the most important different scenarios are:
  - `trigger` 
    - (for a certaint `leadTime`) 
    is activated by uploading `alert_threshold` with `value`=1 for at least one area on the `defaultAdminLevel`
  - `no trigger`
    - unlike `trigger`, when all areas have `value`=0 for `alert_threshold`

  ### Typhoon scenarios

  For `typhoon` there are additional relevant scenarios

  - `no events`
  - `event above trigger` 
  - `event below trigger`
  - `event without landfall`
  - `event where landfall cannot be determined yet`
  - `event after landfall`

  TO BE COMPLETED  

  ### Sequences of scenarios

  There are also sequences of scenarios (e.g. day 1 scenario X + day 2 scenaro Y) with special relevance.

  - `old event`
    - When there is first a trigger scenario, followed the next day by a non-trigger scenario.
    - Then the portal goes into `old event` mode. The map shows the current (no trigger) forecast, but the chat-section mentions the event and keeps the early actions manageable.
    - This lasts until 7 consecutive days below trigger, then the event fully closes. If in the mean time the forecast is above trigger again the event starts up again.
    - The above is currently mostly (only?) relevant for for daily pipelines
  - `first day below trigger`
    - Technically a subscenario of `no trigger`, but only the 1st day below trigger, while `old event` lasts for 7 days.
    - Relevance is that on this 1st day a notification to users is sent informing them that the forecast is now below trigger.
    - This happens only for `floods`.
   




