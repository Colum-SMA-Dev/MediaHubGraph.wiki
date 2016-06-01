UI for Digital City

TimeLine: Now - Early May (installed and test by Manifest)

UI Layers

Main UI goals are to consume the Media Frameworks API mapping and unify the lower layers in the Media Frameworks Digital City implementation in a easy to use and navigate user interface.

Students in the Digital City course have been working to tag media and build themes that are saved in a common format in the Media Frameworks Scene Editor http://smasceneeditor.azurewebsites.net/#/login

Media Items in Media Frameworks are tagged and groups of common tags are called themes. These themes and tags are stored as scenes. For this project the themes from various scenes will be mapped using a concept graph. This concept graph will define relationships between themes and senses. Since this concept graph may be difficult to represent and navigate a simplified UI will be mapped to the concept graph.

When UI elements are interacted with this will play related themes and scenes using Media Frameworks API from the concept graph. Media Frameworks calls this an inputController. The UI will work be sending API commands to a Medi Frameworks outputContoller.

The concept graph may be simple format like cvs, json, xml ot xls
UI will he browser based
	HTML, javascript, SVG, d3

UI Interface Element : map to concepts on the Concept Graph
Concept Graph : maps relationships between Themes and Scenes
	Scene : holds media, themes and tags;
	Theme : named groups of tags in a scene
	Tags : word relations mapped to media

![](https://raw.githubusercontent.com/Colum-SMA-Dev/MediaHubGraph/master/GraphUI2.png)

![](https://raw.githubusercontent.com/Colum-SMA-Dev/MediaHubGraph/master/GraphUI1.png)
