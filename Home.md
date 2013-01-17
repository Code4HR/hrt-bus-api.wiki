Welcome to the hrt-bus-api wiki!

Coming soon - the following APIs:

/api/routes/
- all active routes

/api/route/<int:routeId>/
- active buses on route

/api/bus/<int:busId>/
- checkin history for bus

/api/stop/<city>/<intersection>/
- nearest stop

/api/nextbus/<int:routeId>/<int:stopId>/
- schedule for route and stop with adherence when available