# RESTful API
Prod API: http://api.hrtb.us/api/

## Routes
* `/api/routes/active/`
  * sample: http://api.hrtb.us/api/routes/active/

## Buses
* `/api/buses/on_route/<int:routeId>/` 
  * sample: http://api.hrtb.us/api/buses/on_route/2/
* `/api/buses/history/<int:busId>/`  
  * sample: http://api.hrtb.us/api/buses/history/1245/ 
* `/api/buses/api/buses/<int:routeID>/`  
  * http://api.hrtb.us/api/buses/routes/2/

## Stops
* `/api/stops/near/intersection/<city>/<intersection>/`
* `/api/stops/near/<lat>/<lng>/`
  * sample: http://api.hrtb.us/api/stops/near/36.8411416/-76.13431090000002/

## Stop Times
* `/api/stop_times/<int:routeId>/<int:stopId>/`
   * sample: http://api.hrtb.us/api/stop_times/800/8002/

### V2 Api

## Stop Times
* `/api/stops/near/<lat>/<lng>/`
   * sample: http://api.hrtb.us/api/v2/stops/near/36.8411416/-76.13431090000002/
   * returns routes with attached stop times

* `/api/stops?id=8004,8008/`
   * sample: http://api.hrtb.us/api/v2/stops/api/stops?id=8004,8008/
   * returns routes with attached stop times 