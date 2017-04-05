
## Background Image

[collegedb.me](http://www.collegedb.me/#/) and all of its pages incorporate the main background image below of a group of graduating students throwing their caps up in the air in celebration, highlighting the theme of the website.

![Background Image](https://github.com/JinwookKim/cs373-idb/blob/dev-front/app/static/img/bg.jpg)

## Dynamic Pages

[collegedb.me](http://www.collegedb.me/#/) utilizes a carousel of 5 slides through bootstrap which displays a different slide every 5 seconds which is implemented in the search.html file in the partials folder using the following code:

    <script>
        $('.carousel').carousel({
            interval: 3000 //changes the speed
        })
    </script>

The corousel is displayed over the background image in the home page, welcoming the users who visit the website. The slides displayed in the website, a couple which are shown below, all relate to a college setting such as a classroom, a stack of books, students taking notes, etc.

![SlideOne](https://github.com/JinwookKim/cs373-idb/blob/dev-front/app/static/img/slide1.jpg) 
![SlideTwo](https://github.com/JinwookKim/cs373-idb/blob/dev-front/app/static/img/slide2.jpg)


## State Logo

When the user searches and clicks on a state, the state's information and its picture will be displayed. The picture of the state comes from the site [www.50states.com/maps](http://www.50states.com/maps/). For example when selecting 'Texas' among the states in our website, the following picture is displayed.

![State Picture](http://www.50states.com/maps/texas.gif)

## University Logo

When the user selects a university, the university's information as well as its logo will be displayed. The university's logo is displayed using the [Logo API](https://clearbit.com/logo) that allows a user to type in the school's name in the URL through an HTML request to display its logo. If a specified university does not have a logo stored in the API, it will display the default logo shown below.

![Default Logo](https://github.com/JinwookKim/cs373-idb/blob/master/app/static/img/logo_default.png)

## Google Maps

Every university page has a google maps frame embedded using the Google Maps API. You can learn more about the Google Maps API [here](https://developers.google.com/maps/documentation/embed/) to learn how to embed your own iframe in your website.

![Example of Google Maps Embed on a University Page](http://i.imgur.com/RVazagF.png)

The markup for embedding the map in an iframe is very simple
```
<div class="row">
	<iframe
		width="600"
		height="450"
		frameborder="0" style="border:0"
		ng-src="{{map}}" allowfullscreen>
	</iframe>
</div>
```

In AngularJS, ```{{map}}``` means grabbing the ```$scope.map``` variable in the controller class. In the controller class, we set the variable equal to 
```
map = "https://www.google.com/maps/embed/v1/place?key=AIzaSyAA3kVukykkAMpTnVPdV4cnM-C0c4NqitE  &q="+ results["name"].replace('&', '');
$scope.map = $sce.trustAsResourceUrl(map);
```

In the first line, we create the link with the API key and using the name of the school as the search query. We also replace any occurrences of the ampersand (&) with a space because an ampersand breaks the link. In the second line, we use the trustAsResourceUrl() function of $sce to set the link to our $scope and into the html.

Notice that we use the API key in our JavaScript, meaning that it is open to anyone that views the website. This is fine as google allows the owner of the key to restrict which ip addresses can use the API key. We currently only allowed the API key to be used on our website. Anyone that tries to use the API key somewhere else will get a forbidden 403 error.

