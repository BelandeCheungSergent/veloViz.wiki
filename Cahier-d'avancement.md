``````# November 13th
Team started to brainstorm ideas on themes related to mobility which were then placed into a list on which team members could vote. Ensuring data availability would be a criteria to determine whether or not to go ahead with an idea.
![Screenshot Slack List of ideas](https://github.com/BelandeCheungSergent/veloViz/raw/master/rendu/Screen%20Shot%202017-11-30%20at%2000.34.42.png)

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

# November 22
After some research, we decided to meet Professeur Luc Merchez in order to have some insights on his previous work on the ANR Project VEL'INNOV. He provided us information about the internship project of Dominique Pitt. This project was done in cooperation with JCDecaux who provided them user movement data. 

Later, we recorded the following three ideas on individual design sheets: 

Accidentology on bikes in Lyon using a map of Lyon and a heatmap
![Accidentology on bikes in Lyon Heatmap](https://lh3.google.com/u/0/d/1PYPrEx6eYn_5clDRKk5nFwjEln4zDFY4=w2614-h1924-iv4)

Vélo’v and bike terminals unavailability patterns using a chord diagram
![Vélo'v and bike terminals unavailability pattern chord diagram](https://lh3.google.com/u/0/d/1KdY9uDnu7WRF_VDRnuRQrEPcmJ5DbiKO=w2614-h1924-iv5)

Vélo’v subscriber's profile compared to displacement patterns (neighbourhood) using an interactive map
![Vélo’v subscriber's profile compared to displacement patterns (neighbourhood) interactive map](https://lh3.google.com/u/0/d/1HS0x1bAiYB7Ae_QRaoglucjtDIIllyvh=w2614-h1924-iv3)

# November 23rd
Romain’s advice
montrer les accidents “inattendus”
	ceux qui ressortent des “attentes” (pas liés aux voitures, par exemple)
pourquoi ne pas tenter de voir les outliers et montrer une interprétation avec des données telles que la population. 

beaucoup de trafic ⇒ beaucoup d’accidents		ATTENDU
pas beaucoup de trafic ⇒ beaucoup d’accidents		INATTENDU

[Parallel coordinates](https://bl.ocks.org/jasondavies/1341281) sur le site de D3
![Parallel coordinates D3 example](https://lh3.googleusercontent.com/KR83V9qkhVB6NVngKTIlkksYisUoo7qhAF6cwbHoZBnRZz_Rdp820aLOPIEnLiO7zzwLtPecvlj13KwT0acb28jmhF8eAAFfLAXtoM2ge0LVLMYTlrNGdagGiRMS08BcifMADIZU99T5TVd6T5Hgtd1HO-zV46P-SPkM6JlaHHZyGIW27WhVIz-TsBQyjh3NxI2GusMAJPgTapc_WuujIxoOGyR5KYkyyiX_ZnkAn7LOBnAQISDhfpcQksFBfsJEw8fbw8vbrF1YkHt-vv4WeM4i_f5p4MZry5xZsCWrBV3YN-oaLw80YyiCXqZldMfwAP-2inGBwLfFaDRj4HRavFFOeolgnRqjp6lGbIgBkUpebJ4OLDLMnez5Qh3ulMQuJlj9Nq6E199hmJ8nMT0beECWLwG1RbrpwnYCtd3jZJEgJ2lZiDRZpSfl0LVE00ly0-CTQ_0GZvfg_2EFmn02vA30NWXK0MKcUVgHktn9z-1OtsCXRtFPdKRqAmNKViUBrpvmyYnOfGbEIa4h_augNZY394qn97w6A23zf1iV3RpWVgq59xoDutNoSVE7PLnk=w640-h400-k)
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

Finalised [_rendu intermédiaire_ PDF](https://github.com/BelandeCheungSergent/veloViz/blob/master/rendu/Rendu-Intermediaire-VeloViz.pdf).

Set up [GitHub Page](https://belandecheungsergent.github.io/veloViz/).

# November 30th
Moved [old _Cahier d'avancement_ on Google Docs](https://docs.google.com/document/d/1XCj9UWjmptTKuGIkhjX9ELq7Z2EK4RRW4XugcRALKwE/edit?usp=sharing) to this Wiki.