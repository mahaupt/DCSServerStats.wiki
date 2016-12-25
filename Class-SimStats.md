##_//member parameter_<br>
protected $mysli<br>
<br>
##_//member functions_<br>
public function SimStats(mysqli $mysqli)<br>
<br>
_//tool functions_<br>
public static function timeToString($time)<br>
public function quicksort($seq, $key)<br>
<br>
_//get functions (return an array or object)_<br>
public function getPilotsTable()<br>
public function getWeaponsTable()<br>
public function getPilotsFlightsTable($pilotid = -1)<br>
public function getPilotsAircraftTable($pilotid = -1)<br>
public function getActiveFlight($pilotid)<br>
public function getFlightPath($pilotid, $aircraftid, $search_time, $raw_id)<br>
public function getCurrentFlightPositions()<br>
public function getFlightData($flightid)<br>
public function getLiveRadarMapInfoJSON()<br>
public function getPilotsStatistic($pilotid)<br>
public function getFlightPathMapInfoJSON($flightid)<br>
<br>
_//echo functions (print something in html)_
public function echoPilotsTable()<br>
public function echoPilotsFlightsTable($pilotid)<br>
public function echoFlightsTable()<br>
public function echoPilotsAircraftsTable($pilotid)<br>
public function echoAircraftsTable()<br>
public function echoActiveFlight($pilotid)<br>
public function echoPilotStatistic($pilotid)<br>
public function echoWeaponsTable()<br>
public function echoLiveRadarMapScript()<br>
public function echoMapScriptForFlight($flightid)<br>
public function echoFlightDetails($flightid)<br>
public function echoSiteContent()<br>
public function echoUpdateInfo()<br>