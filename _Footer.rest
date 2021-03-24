ABAP DEVELOPMENT

                                      Library - Fiori
Catalog/Tile/Role Configuration Ver 1.00 DOCUMENTATION
REAL CONSULTING
 

















DATE:
22/03/2021

	
Version	Date	Name	Alteration Reason
1.00		A.Papakonstantinou	Document creation



 
Contents
1	Definitions	4
2	Assign to a Request	6
3	Create a tile	7
4	Assign Tile to group/Catalog	8
4.1	Create a Catalog	8
4.2	Create a Group	9
5	Transactions	11











1	Definitions
Tile
A tile is a container that represents an app on the SAP Fiori launchpad home page. Tiles can display different types of content, which is based on data supplied by the app. They can contain an icon, a title, an informative text, KPIs, counters, and charts.

Catalog
A catalog is a set of apps you want to make available for one role. Depending on the role and the catalogs assigned to the role, users can browse through the catalogs and choose the apps that they want to display on the entry page of the SAP Fiori launchpad.

Group
A group is a subset of apps from one or more catalogs. Which tiles are displayed on a user’s entry page depends on the groups assigned to the user’s role. In addition, the user can personalize the entry page by adding or removing apps to pre-delivered groups or self-defined groups.
 


2	Assign to a Request
 

Πατάμε το κουμπί πάνω δεξιά  και συμπληρώνουμε Request και Package.
 
3	Create a tile


4	Assign Tile to group/Catalog
4.1	Create a Catalog

Πηγαίνουμε στο TAB Catalog και πατάμε το κουμπί  στο κάτω μέρος τις λίστας.
 
Εισάγουμε τίτλο και ID(με Z μπροστά). Μετά στον κατάλογο φτιάχνουμε τα Tiles όπως εξηγήθηκε στην παραπάνω παράγραφο. Έτσι δημιουργούμε έναν κατάλογο ο οποίος περιέχει πολλά Tiles. 

4.2	Create a Group
 
Πατάμε add και μετά στο Search Help διαλέγουμε το Catalog από το οποίο θέλουμε να πάρουμε Tiles.
   
 
Ουσιαστικά το Group παίρνει tiles από πολλά διαφορετικά Catalogs. Με το + βάζουμε ποιες εφαρμογές από το Group που διαλέξαμε θέλουμε.
5	Role Creation in SAP
Στο transaction PFCG πηγαίνουμε στο Menu -> Transaction -> Sap Fiori Launchpad -> Και επιλέγουμε είτε κάποιο Κατάλογο που έχουμε δημιουργήσει είτε κάποιο Group.
 
6	Transactions
•	/n/ui2/flpd_cust   : Client Specific Configuration
•	/n/ui2/flpd_conf  : Cross-Client Configuration

