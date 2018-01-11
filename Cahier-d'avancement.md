# November 13th
Team started to brainstorm ideas on themes related to mobility which were then placed into a list on which team members could vote. Ensuring data availability would be a criteria to determine whether or not to go ahead with an idea.
![Screenshot Slack List of ideas](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/Screen%20Shot%202017-11-30%20at%2000.34.42.png?raw=true)

# November 16th
Team continues verifying the available data for suggested themes and starts to eliminate some. 

# November 19th
The decision was made to focus on bike sharing data from Lyon’s Vélov system as it has been the subject of studies and visualizations such as the following ones:  

* [Carte à la une : la fréquentation des stations vélo’v à Lyon, partout et à tous âges ?](http://geoconfluences.ens-lyon.fr/informations-scientifiques/a-la-une/carte-a-la-une/carte-a-la-une-les-stations-velo2019v-a-lyon-partout-a-tous-ages)
* [Cartographie des pratiques du Vélo’v : le regard de physiciens et d’informaticiens](https://rsl.revues.org/487?lang=en)
* [Quels genre de cyclistes pour les Vélo’v?](http://actions-incitatives.ifsttar.fr/fileadmin/uploads/recherches/geri/velo/sem/Velo-juin2014/VogelGeriVelo06062014.pdf)

# November 20th
The following datasets about Vélo’v were retrieved from public and private websites: 
* [data from a bike counting device in Lyon](http://www.eco-public.com/ParcPublic/?id=3902#)
* [data on vehicle accident in France](https://www.data.gouv.fr/en/datasets/base-de-donnees-accidents-corporels-de-la-circulation/)
* [data on the availability of bikes and bike terminals](https://data.grandlyon.com/equipements/historique-des-disponibilitfs-des-stations-vflov/)
	* [map of current availability by 5 mn intervals](http://demo.data.grandlyon.com/wmst/reseau_velov.html)

Potential views of data on bike availability
* view based on time of day 
* view by arrondissement
* view by Vélo’v station
* view by day 
* calendar view

Potential views data on bike [accidents](http://youarehere.cc/p/bicycle-accidents/sanfrancisco) #rw
* by type of accident involving ([catv aka Catégorie du véhicule : 01 - Bicyclette](https://www.data.gouv.fr/s/resources/base-de-donnees-accidents-corporels-de-la-circulation/20170915-155209/Description_des_bases_de_donnees_ONISR_-Annees_2005_a_2016.pdf)) 
* by location
* by time of day

Shared folder and documentation on work progress are put into place so as to document our journey through the dataset and keep track of our progress and inform our decisions for the next phases. In that regards, the datahub Team’s [process book](http://teamdatahub.github.io/process.html) in which they explained the steps they went through when developing the datavisualization of their project will be a useful source of inspiration for us. Just as they did, we’ll include artefacts such as paper prototypes during brainstorming phases and discuss difficulties encountered throughout the project and the solutions we find. 

References: #ref
[http://datajournalismhandbook.org/1.0/en/understanding_data_7.html](http://datajournalismhandbook.org/1.0/en/understanding_data_7.html)

_Designing Data Visualizations_ By Julia Steele, Noah Iliinsky. O'Reilly Media 

[Comparative visualization environment of urban bike mobility](https://uclab.fh-potsdam.de/cf/) from Fachhochschule Potsdam urban complexity lab 
[Datavisualization on NYC Citibike use (shared bikes)](http://toddwschneider.com/posts/a-tale-of-twenty-two-million-citi-bikes-analyzing-the-nyc-bike-share-system/) by Todd Schneider from data available [here](https://www.citibikenyc.com/system-data) + explanation of his methodology and issues encountered 
[A GitHub repository](https://github.com/BetaNYC/Bike-Share-Data-Best-Practices/wiki/Bike-share-data-tools-and-visualizations) addressing some issues and feedback on the subject

JCDecaux (the company behind velov) api
[https://developer.jcdecaux.com/#/opendata/vls?page=getstarted](https://developer.jcdecaux.com/#/opendata/vls?page=getstarted)

[A Dynamical Network View of Lyon's Vélo'v Shared Bicycle System](http://actions-incitatives.ifsttar.fr/fileadmin/uploads/recherches/geri/animatic/BSS2012/borgnatBSSdec2012.pdf ) by Pierre Brognat ENS de Lyon. 

[http://hubwaydatachallenge.org/submission/leaderboard/](http://hubwaydatachallenge.org/submission/leaderboard/)

# November 21st
GitHub project account (organisation) put in place and review of some datasets. 
leads :

In the wake of the car-less cities and development of bike sharing services in Lyon by JCDecaux, how can we use accidentology and urban open data to visualize risky areas for bikes. (problem : not necessarily linked to velo’v)

#1 - How to visualize the safest path for your deplacement from one velo’v station to another, based on previous accidentology data, urban equipments and traffic. 

Datasets involved : JCDecaux, api carto (with bike lanes/ shared lanes/ unsafe areas) realtime traffic. 

#2 - In which areas are there the most bike collisions? Dataviz aimed at helping urban planners identify problem areas for bikes based on the accidentology dataset.

#3 - What are the places people use bikes more often? What does that tell us about the way people commute in Lyon? 

# November 22nd
After some research, we decided to meet Professeur Luc Merchez in order to have some insights on his previous work on the ANR Project VEL'INNOV. He provided us information about the internship project of Dominique Pitt. This project was done in cooperation with JCDecaux who provided them user movement data. 

Later, we recorded the following three ideas on individual design sheets: 

Accidentology on bikes in Lyon using a map of Lyon and a heatmap
![Accidentology on bikes in Lyon Heatmap](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/DS2-Projet-Accidentology-Bikes-Lyon.jpg?raw=true)

Vélo’v and bike terminals unavailability patterns using a chord diagram
![Vélo'v and bike terminals unavailability pattern chord diagram](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/DS2-Projet-Velov-Unavailability-Pattern.JPG?raw=true)

Vélo’v subscriber's profile compared to displacement patterns (neighbourhood) using an interactive map
![Vélo’v subscriber's profile compared to displacement patterns (neighbourhood) interactive map](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/Figure-3.JPG?raw=true)

# November 23rd
Romain’s advice
montrer les accidents “inattendus”
	ceux qui ressortent des “attentes” (pas liés aux voitures, par exemple)
pourquoi ne pas tenter de voir les outliers et montrer une interprétation avec des données telles que la population. 

beaucoup de trafic ⇒ beaucoup d’accidents		ATTENDU
pas beaucoup de trafic ⇒ beaucoup d’accidents		INATTENDU

[Parallel coordinates](https://bl.ocks.org/jasondavies/1341281) sur le site de D3
![Parallel coordinates D3 example](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/Parallel%20Coordinates.png?raw=true)
_Select several forks on different criteria—a way to explore multiple factors of accident, for example._

# November 27th
Recap of Rendu intermédiaire (29/11 midnight):
Objectifs
* Finaliser le cadrage du projet (sujet, disponibilité des données, approche, etc.)
* Identifier les travaux important liés au projet
* Proposer les premières pistes de conception
* Valider l'infrastructure technique

Format
* Project on GitHub
* a 2-page article
* [TVCG format](http://junctionpublishing.org/vgtc/Tasks/camera.html)

Contents
1. Titre
2. Auteurs: Belande, A., Cheung, K. and Sergent, H.
3. Introduction
4. Related Work
5. Pistes de conception (photos d'esquisses papier ou mockups)
6. Réferences (ne comptent pas dans la longueur de l'article)

Le pdf de l'article devra être déposé dans un dossier 'rendu' de votre projet github. Modifier votre description de groupe ci-dessous via un pull request pour rajouter un lien vers le pdf de votre article

Added hashtags for content organisation for rendu intermédiaire
#rw for related work
#pist for piste de conception
#ref for references

[Ébauche du rendu intermédiaire](https://docs.google.com/document/d/1h21kqIRktaEwAPq4UiFREH6QMNBX2r7Bkw_ho7T7iwg/edit?usp=sharing)

Centralised references. [[See HLS document](https://docs.google.com/document/d/1qO2233YnDSNKO6_aDqlcHWiQdEKzlUuCtB5xVyyOrIM/edit?usp=drive_web)]

[GitHub repository veloViz](https://github.com/BelandeCheungSergent/veloViz) was set.

Adopted TVCG format to the Google Docs [Ébauche du rendu intermédiaire](https://docs.google.com/document/d/1h21kqIRktaEwAPq4UiFREH6QMNBX2r7Bkw_ho7T7iwg/edit?usp=sharing).

# November 29th
Received JCDeceaux data set.

Dived into the data (limiting to _mov_longue_duree.csv_) and created an [explanation sheet](https://docs.google.com/document/d/1rT8tWqA8kBO_hMeG2nbp2nPJsp12i5OnmLKTf5ZkqQY/edit?usp=sharing).

Created mock-ups using Balsamiq and discussed [possible improvements](https://docs.google.com/document/d/1E1nsn8uSXb6Wsd8MOmgKPnmDD3VgKdHV9mU7AMK-Drk/edit?usp=sharing).

Finalised [_rendu intermédiaire_ PDF](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Rendu-Intermediaire-VeloViz.pdf).

Set up [GitHub Page](https://belandecheungsergent.github.io/veloViz/).

# November 30th
Moved [_Cahier d'avancement_ on Google Docs](https://docs.google.com/document/d/1XCj9UWjmptTKuGIkhjX9ELq7Z2EK4RRW4XugcRALKwE/edit?usp=sharing) to this Wiki.

# December 7th 
Discussion with tutor of our goals and presentation of the data set its structure. technical discussion on the map (two hypothesis (Leaflet or d3). 
We plan to follow this layer configuration on our data visualisation :

1) Map OpenStreetMap tiles using the leaflet.js libary 
2) Display of Vélo'v stations on the previous map.
3) Display of information (location coordinates, station number, number of slots, commune) on hovering. 
4) Lines linking the stations to underline trips patterns (in/out) when selecting a station(with a line width proportional to the amount of traffic).

A lightened version of data file is created by dropping unnecessary columns (_mov_longue_dureeDropCleaned.csv_).
The file size has been drastically reduced from 966 MB to 110 MB.

# December 15th
Transformation of the  journeys/trips .csv file into a GeoJSON file to be parsed. (CSV file in WGS84 format) to GeoJSON file thanks to Qgis).

# December 23rd
Lyon leaflet map tile implementation done.
Used Open Street map as background map and attempted to parse the fields in the GeoJSON file to load them as variable and transform them into markers for each station.
![](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/OSM.png)

# January 4th
Station locations and tooltip  added on the leaflet map then transformation into dots for better readability.

Forked an existing [world map](https://bl.ocks.org/arimocro/68e902ee40a01dbdc2c7a23ff1ecfda9) on Blockbuilder and changed the coordinates so the view is set on the Lyon area. Using the GeoJSON file containing the list of stations, markers were appended to the map.
![](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/markers.png)
![](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/markers%20update.png)
After update to the Lyon area.

As multicoloured maps could prevent the visualisation of the journeys between bike stations, background maps with different shades of monocolour are hence tested.

**Greyscale map**
![Greyscale map](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/bleu%20et%20gris.png)

**Dark theme map**
![Dark theme map](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/map%20bW.png)

**Contrasted black-and-white map**
![Contrasted black-and-white map](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/map%20blue%20dots.png)

We opted for the last background as the colours for journeys between each station would stand out better. 

**Popup**
A tooltip consisting of a white rectangular box was initially added. It was changed for a black box in the upper right corner based on Eric Frigot’s data visualisation of the Parisian metro. The box displays the station’s Id number, the number of bike stands, the name of the station and the area where it is located.

![](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/EricFrigotMetro.png)

**The information box in Eric Frigot’s data visualisation of the metro in Paris**

![](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/dots%20on%20a%20map%20-%20Velo'v%20-%20v6%20-%20Bl.ock%20Builder.png)

**The information box in our data visualisation**

# January 5th
Work on a way to parse/read the lines of the trip file in order to display it as a line between 2 stations. 
(origin station to destination station)

# January 6th
**Problem**
The lightened data file is still too heavy for JavaScript manipulation for data visualisation. It still contains around 4 million journey registered throughout the year of 2011. This freezes our computers when trying to fetch corresponding data values for visualisation.
  
**Solution Attempts**
By treating the data set, a biaxial combination of journey counts is created in order do further lighten the burden of loading the data file and boosting the calculations. Unfortunately, we had to drop the sociodemographic aspect of our data set. Journeys from each origin station to each destination station is then vectorised (sum) and is shown below.
In row (departure) and columns (arrival) station IDs and the cells the vectorised count:
 
![Biaxial vectorised counts](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/BiaxialCountJourneys.png)

The file size is drastically reduced around 2 MB.

Yet, this format does not allow easy manipulation in code (owing to the horizontal list of arrival station IDs). The file has been once again transformed into a CSV file with 3 columns, showing all the counts of all combinations of departure and arrival stations through the one-year period.

![Flattened vectorised counts](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/Flattened-vectorised-counts.png)

We further transformed this file into JSON format as it would be more practical to link the item values to Vélo'v station information in _stations.csv_ via the prospective use of loops in JavaScript.

![Vectorised journey counts in JSON format](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/JSON-vectorised-journey-counts.png)

# January 7th
Work on the code to get the origin and destination points for each trip in the journey file, then drawing an arc between them.

# January 8th, 9th & 10th 
Attempts of data visualisation. Lines cannot be drawn to show trips between stations. While we struggle to find solutions in d3.js and leaflet.js, we manage to achieve data visualisation to a certain extent in the available time.

At first, we succeed in creating 2 arrays. The first one associates geographical coordinates to Vélo'v stations. The other links departure and arrival Vélo'v stations of the journeys. However, when pulling geographical coordinates of registered Vélo'v stations, the loop does not work as we imagine it should. When trying to manually key in these coordinates, lines are successfully drawn, yet not on the Lyonnais or French but Somali territory. (We suspect incompatible geographical coordinate systems across our data files.) The interactive info box which dynamically shows information of hovered Vélo'v station stops working, too.

![Geographical coordinates problem in visualising journey paths](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/Visualised-Journey-in-Somalia.png)

We later realise that the coordinates which we pull for journeys are not absolute coordinates, but relative coordinates to the centre of the loaded map. By resolving the layer conflict, we succeed in generating data visualisation of accumulated journeys in 2011 upon hovering over a selected Vélo'v station, while keeping the information about the selected Vélo'v station shown in the info box in the top right corner.

![Vélo'v journeys visualised](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Cahier-Avancement-Screenshots/Journeys-visualised.png)
[Explore veloViz here](https://belandecheungsergent.github.io/veloViz/)

The width of the turquoise lines varies directly and proportionally with the number of aggregated traffic in 2011.

There is still a problem of resetting the layers when the mouse pointer is moved away from the selected station. When we apply a reset of layers on `mouseout`, the blue station dots become unreactive; The info box stops refreshing, too. We suspect that this is owing to a conflict between d3.js and leaflet.js. Users have to reload the page before being able to visualise data from another departure bike station. The advantage is that users can zoom in and pan around freely to further study the journeys.

Under the time and resource constraint, we decided to submit this latest semi-stable version of our data visualisation, which shows the aggregated Vélo'v traffic in 2011 from a selected bike station and its information.