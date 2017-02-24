# Resources for Understanding how to Geocode and Map a location

_This is a work in progress.  If you have any links to resources that might be helpful, add them!_

- [Geocoding](#geocoding)
- [Mapping (displaying location(s) on a map)](#mapping)
- [Working Examples](#working-examples)

---

## Geocoding
**"Geocoding"** means to take information that represents a place (ex: an address) and get the *latitude and longitude* coordinates for it.

**"Reverse geocoding"** really is the reverse of that:  given a latitude and longitude, get the address.

There are services that will provide that information. (Google is one such service).  You need a way to send a message to the service and then deal with the information it sends back.


The Geocoder gem:
http://www.rubygeocoder.com/
https://github.com/alexreisner/geocoder

A good basic tutorial:  https://www.sitepoint.com/geocoder-display-maps-and-find-places-in-rails/

Free RailsCast episode:  http://railscasts.com/episodes/273-geocoder

Simple tutorial for German address geolocating with Google: 
http://larsgebhardt.de/advanced-geocoding-with-ruby-on-rails/
- is in English
- shows how to get the suburb name based on the `sublocality` info returned from Google,  and county name based on `administrative_area_level_3`

A few tips:  http://hankstoever.com/posts/11-Pro-Tips-for-Using-Geocoder-with-Rails


---
## Mapping

Display a location (or locations) on a map.

### Resources and Info:

---

## Tutorials 

Another basic tutorial, mostly focusing on displaying maps:

<https://anadea.info/blog/how-to-integrate-google-maps-into-ruby-on-rails-app>


## Working examples:

#### CraftAcademy projects:
<http://slow-food-august.herokuapp.com/>

<https://github.com/thesuss/sf-online-august>


<http://garden-club.herokuapp.com/>

<http://garden-club.herokuapp.com/users/1/profile>

<http://garden-club.herokuapp.com/articles/2>


#### AgileVentures:
LocalSupport ?
(others?)

