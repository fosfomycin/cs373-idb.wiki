# What is SmashDb?

[SmashDb](http://smashdb.me) is a website database on competitive Super Smash Bros. Melee, a fighting game for the Nintendo Gamecube. The SmashDb website and API is developed by group 3. SmashDb's api offers information on tournaments, participants, and characters. The API can be accessed through 

```smashdb.me/api/*```  

Example endpoints include 

```/tournaments```  
```/tournament/tournament_id```  
```/characters```  
```/characters/character_id```

To play around with their API, visit their Apiary documentation [here](http://docs.smashdatabase.apiary.io/)

# How Did we Use their API

The front-end team was tasked on using the SmashDb API. We were interested on certain statistics and trends in the competitive Super Smash Bros. Melee scene. So, we went with collecting data through the API and presenting them with graphs. 

We used an AngularJS module called [angular-chart.js](http://jtblin.github.io/angular-chart.js/). This module, much like SmartTable.js, made the work a lot easier for us. Angular-chart.js is an easy to use module to create beautiful graphs. The types of graphs that can be made and displayed are pie charts, doughnut charts, bar charts, and even bubble charts.

The code is short and simple. For example, to create a pie chart, in the html markup, you would do   
```
<div class="box">
	<canvas id="pie" class="chart chart-pie" width="50" height="15"
		chart-data="data" chart-labels="labels" chart-options="options">
	</canvas> 
</div>
```  
In the javascript:  
```
angular.module("app", ["chart.js"]).controller("PieCtrl", function ($scope) {
  $scope.labels = ["Download Sales", "In-Store Sales", "Mail-Order Sales"];
  $scope.data = [300, 500, 100];
});
```

And bam, you will have this pretty graph!
![](http://i.imgur.com/q9Kmk3V.png)

Of course, this is just a small sample, our code is much longer as we had to parse through the SmashDb API. 