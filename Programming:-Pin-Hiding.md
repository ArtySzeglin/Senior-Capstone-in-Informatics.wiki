**Map Clusters**:

_Creates and manages per-zoom-level clusters for large amounts of markers._

       A cluster for downtown area would remove the cluttering of the markers while you are 
       zooming in and out on the map. Once you click on the cluster, it would show you all of the markers for that area. 
       The cluster would only show up at a certain zoom level.


https://developers.google.com/maps/documentation/javascript/examples/marker-clustering#try-it-yourself

	The link shows multiple cluster for Australia, and how to create clusters. In the syntax it display the lat/long for all the markers. Since we aren't using lat/long, they can be changed to the name of each marker, like Hamilton St & Grand St Parking Lot. 

 var locations = [
        {lat: -31.563910, lng: 147.154312},    	Hamilton St & Grand St Parking Lot. 
        {lat: -33.718234, lng: 150.363181},	Cathedral of the Immaculate Conception
        {lat: -33.727111, lng: 150.371124},	Academy Park
                 ]
____________________________________________________________________________

This website shows a simple demo for another map gluster. The author also provides the code in GitHub.

http://cilogi.github.io/cilogi-marker/index.html

____________________________________________________________________________

The site below also shows how to make custom markers, if anyone wanted to experiment. The person uses an overlay,   “an object on the map that is tied to latitude and longitude coordinates”, to create the marker. Although this site shows how to make markers, the code behind the concept can be seen and manipulated when being customized in the CSS or styles. 

https://humaan.com/blog/custom-html-markers-google-maps/
