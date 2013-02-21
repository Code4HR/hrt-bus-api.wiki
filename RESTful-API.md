# RESTful API

## Routes
* `/api/routes/active/`

## Buses
* `/api/buses/on_route/<int:routeId>/`
* `/api/buses/history/<int:busId>/`

## Stops
* `/api/stops/near/intersection/<city>/<intersection>/`
* `/api/stops/near/<lat>/<lng>/`

## Stop Times
* `/api/stop_times/<int:routeId>/<int:stopId>/`