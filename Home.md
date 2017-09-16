<!DOCTYPE html>
<html>
  <head>
    <title>Factory Locations</title>
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <meta charset="utf-8">
	<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-beta/css/bootstrap.min.css" integrity ="sha384-/Y6pD6FV/Vv2HJnA6t+vslU6fwYXjCFtcEpHbNJ0lyAFsXTsjBbfaDjzALeQsN6M" crossorigin="anonymous">
	<style>
      /* Always set the map height explicitly to define the size of the div
       * element that contains the map. */
      #map {
        height: 100%;
      }
      /* Optional: Makes the sample page fill the window. */
      html, body {
        height: 90%;
        margin: 10%;
		margin-top:2%;
        padding: 0;
      }
    </style> 
  </head>
  <body>
    <div class="container"><div class="row"></div></div><div id="map"></div>
	<script src="https://code.jquery.com/jquery-3.2.1.slim.min.js" integrity="sha384-KJ3o2DKtIkvYIK3UENzmM7KCkRr/rE9/Qpg6aAZGJwFDMVNA/GpGFF93hXpG5KkN" crossorigin="anonymous"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.11.0/umd/popper.min.js" integrity="sha384-b/U6ypiBEHpOf/4+1nzFpr53nxSS+GLCkfwBdFNTxtclqqenISfwAzpKaMNFNmj4" crossorigin="anonymous"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-beta/js/bootstrap.min.js" integrity="sha384-h0AbiXch4ZDo7tp9hKZ4TsHbi047NrKGLO3SEJAg45jXxnGIfYzk4Si90RDIqNm1" crossorigin="anonymous"></script>
   <script src="https://maps.googleapis.com/maps/api/js?key=AIzaSyBTfJ7myjaRXWlLR8I0Yb_xwNKq4-v3TE0">
    </script>
	<script>
	$(function () {
	var map, infoWindow;
	var styles = [];
      function initMap() {
	// Display a map on the page
    var bounds = new google.maps.LatLngBounds();
    var mapOptions = {
			center: location,
            zoom: 16,
            panControl: false,
            mapTypeId: google.maps.MapTypeId.ROADMAP
    };
                    
    // Display a map on the page
	map = new google.maps.Map(document.getElementById("map"), mapOptions);
	map.set('styles', styles);
    map.setTilt(45);
        
    // Multiple Markers
    var markers = [
        ['Central Park, New York', 40.7829,-73.9654],
        ['White House, Washington D.C.', 38.8977, -77.0365],
        ['University Of Virginia ,Virginia', 38.0336,-78.5080]
    ];	
	
	// Info Window Content
    var infoWindowContent = [
        ['<div class="info_content">' +
        '<h3>Factory 1</h3>' +
        '<p>Factory Description 1</p>' +        '</div>'],
        ['<div class="info_content">' +
        '<h3>Factory 2</h3>' +
        '<p>Factory Description 2</p>' +
        '</div>'],
        ['<div class="info_content">' +
        '<h3>Factory 3</h3>' +
        '<p>Factory Description 3</p>' +
        '</div>']
    ];
	
		// Display multiple markers on a map
    var infoWindow = new google.maps.InfoWindow(), marker, i;
    
    // Loop through our array of markers & place each one on the map  
    for( i = 0; i < markers.length; i++ ) {
        var position = new google.maps.LatLng(markers[i][1], markers[i][2]);
        bounds.extend(position);
        marker = new google.maps.Marker({
            position: position,
            map: map,
            title: markers[i][0]
        });
        
        // Allow each marker to have an info window    
        google.maps.event.addListener(marker, 'click', (function(marker, i) {
            return function() {
                infoWindow.setContent(infoWindowContent[i][0]);
                infoWindow.open(map, marker);
            }
        })(marker, i));

        // Automatically center the map fitting all markers on the screen
        map.fitBounds(bounds);
    }
      }
	 google.maps.event.addDomListener(window, 'load', initMap);
}); 
</script>
  </body>
</html>