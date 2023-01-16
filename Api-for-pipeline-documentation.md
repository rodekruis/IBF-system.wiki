# API for pipeline documentation

This documentation is meant to make clear to pipeline owners how to exactly call IBF-system's API correctly. 
- This is relevant both for internal (510) pipeline owners and for external pipeline owners. 
- This goes further than how to accomplish 1 successful API-call, but aims to make clear which complete "set" of API-calls is needed for a correct working IBF-portal. This differs for example per disaster type. 
- It also aims to make clear which different scenarios there are. This also differs per disaster type. There is always at least 'trigger' vs. 'no trigger'. But for example disaster type 'typhoon' contains 'event below trigger', 'event without landfall', etc.


## Complete pipeline upload

A complete update of the IBF-portal, consists of a set of API-calls.

### General

1. `/admin-area-dynamic-data/exposure` > [example](https://ibf-demo.510.global/docs/#/admin-area-dynamic-data/AdminAreaDynamicDataController_exposure)
  - This is called once for every `leadTime` defined in IBF-system settings
  - And once for every `adminLevel` defined in IBF-system settings
  - And once for every `dynamicIndicator` defined in IBF-system settings
  - Always included as dynamic indicator is `alert_threshold`. This determines 0/1 per admin-area if it's triggered or not. The API-call with this indicator should always be done last. 
  - Also included is the main exposure indicator (`actionUnit` in `disasters.json`), e.g. `population_affected`.
  - Also may be included are additional dynamic indicator, e.g. `windspeed` or `population_affected_u5`.
  - E.g. with 2 `leadTimes`, 3 `adminLevels` and 5 `dynamicIndicators` this means 2 * 3 * 5 = 30 API-calls.

### Floods

2. `/event/triggers-per-leadtime` > [example](https://ibf-demo.510.global/docs/#/event/EventController_uploadTriggersPerLeadTime)
  - To complete

3. `/glofas-stations/triggers` > [example](https://ibf-demo.510.global/docs/#/glofas-stations/GlofasStationController_uploadTriggerDataPerStation)
  - To complete

4. `/admin-area-dynamic-data/raster/{disasterType}` > [example](https://ibf-demo.510.global/docs/#/admin-area-dynamic-data/AdminAreaDynamicDataController_postRaster)
  - Also `heavy-rain` and optional for `drought` (only `Ethiopia`)  
  - To complete

5. `/event/event-map-image/{countryCodeISO3}/{disasterType}/{eventName}` > [example](https://ibf-demo.510.global/docs/#/event/EventController_postEventMapImage)
  - Optional: Only `South Sudan`
  - To complete

### Typhoon

6. `/typhoon-track` > [example](https://ibf-demo.510.global/docs/#/typhoon-track/TyphoonTrackController_uploadTyphoonTrack)
  - To complete


## General notes on Timing

- Different disaster-types have different periodic updates:
  - Floods (daily)
  - Heavy rainfall (daily)
  - Dengue/Malaria (monthly)
  - Drought (monthly)
  - Typhoon (6-hourly)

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
   




