Data Description:

1.	arrival - ICAO code of the destination airport of the flight;
2.	depart - ICAO code of the flight origin airport;
3.	route - flight route from arrival airport to destination airport
4.	company - ICAO acronym of the airline. Ex: GLO, TAM, ONE;
5.	flight - ANAC flight identifier;
6.	di - Authorization code
7.	type - (N) National, (I) International, (R) Regional, (H) Sub-regional, (E) Special,
(C) Freight / Cargo, (G) International Freight / Cargo and (L) Postal Network;
8.	expected_depart - Expected flight departure date in YYYYMMDD format where YYYY = year, MM = month and DD = day and HH = full hour;
9.	real_depart - Flight departure date in YYYYMMDD HH format where YYYY = year, MM = month and DD = day and HH = full hour;
10.	expected_arrival - Estimated date and time of flight arrival in YYYYMMDD format where YYYY = year, MM = month and DD = day and HH = full hour;
11.	real_arrival - Flight arrival date in YYYYMMDD format where YYYY = year, MM = month and DD = day and HH = full hour;
12.	status - Flight status (EX: realizado, cancelado);
13.	observation - justification for canceled flight
14.	delay_depart - Difference in minutes between expected and real departure datetime;
15.	delay_arrival - Difference in minutes between expected and real arrival datetime;
16.	expected_flight_length - Difference in minutes between expected departure and arrival datetime;
17.	real_flight_length - Difference in minutes between real departure and arrival datetime;
18.	outlier_depart_delay - Whether the departure delay for the flight is considered an outlier
19.	outlier_arrival_delay - Whether the arrival delay for a particular flight is considered an outlier
20.	outlier_expected_flight_consistency - Whether the expected flight consistency is considered an outlier
21.	outlier_real_flight_consistency - Whether the real flight consistency is considered an outlier
22.	outlier_expected_flight_length - Whether the expected flight length is considered an outlier
23.	outlier_real_flight_length - Whether the real flight length is considered an
outlier
24.	depart_lon - longitude coordinates of the departure location
25.	depart_lat - latitude coordinates of the departure location
26.	depart_elevation - elevation or altitude of the departure airport above sea level
27.	depart_air_temperature - Temperature of the air in degrees Celsius at the airport of origin, at the time of flight departure;
28.	depart_dew_point - Dew point, in degrees Celsius at the airport of origin, at the time of flight departure;
29.	depart_relative_humidity - Percentage of relative humidity in the airport of
origin;
30.	depart_wind_direction - Wind direction, based on Wind Rose, at the airport of
origin;
31.	depart_wind_speed - Wind speed, in knots, at the airport of origin;
32 . depart_sky_coverage - Amount of the sky covered by clouds at the departure location. Ex: FEW (Few clouds), SCT (Scattered clouds), BKN (Broken clouds)
33.	depart_pressure - Atmospheric pressure, in mbar, at the airport of origin;
34.	depart_visibility - Visibility, in miles, at the airport of origin;
35.	depart_apparent_temperature - Temperature in degrees Celsius at the airport of origin, at the time of flight departure;
36.	depart_wind_speed_scale - describes the wind speed at the departure location using the Beaufort wind scale
37.	depart_wind_direction_cat - wind direction at the departure location using standard compass directions
38.	depart_day_period - period of the day of the departure
39.	arrival_lon - longitude coordinates of the arrival location
40.	arrival_lat - latitude coordinates of the arrival location
41.	arrival_elevation - elevation or altitude of the arrival airport above sea level
42.	arrival_air_temperature - Temperature of the air in degrees Celsius at the destination airport, at the time of flight arrival;
43.	arrival_dew_point - Dew point, in degrees Celsius at the destination airport, at the time of flight arrival.
44.	arrival_relative_humidity - Percentage of relative humidity in the destination
airport;
45.	arrival_wind_direction - Wind direction, based on Wind Rose, at the airport of
destination;
46.	arrival_wind_speed - Wind speed in knots at the destination airport;
47 . arrival_sky_cover - Amount of the sky covered by clouds at the arrival location.
Ex: FEW (Few clouds), SCT (Scattered clouds), BKN (Broken clouds)
48.	arrival_pressure - Atmospheric pressure, in mbar, at the destination airport;
49.	arrival_visibility - Visibility, in miles, at the destination airport;
50.	arrival_apparent_temperature - Apparent temperature in degrees Celsius at the destination airport, at the time of flight arrival;
51.	arrival_wind_speed_scale - wind speed at the arrival location using the
Beaufort wind scale
52.	arrival_wind_direction_cat - wind direction at the arrival location using standard compass directions
53.	arrival_day_period - period of the day of the arrival
