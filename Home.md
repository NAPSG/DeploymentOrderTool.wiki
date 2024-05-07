Welcome to the DeploymentOrderTool wiki!

# Web Map Detailed Instructions
Here is the web map item. Within this item you can see the feature layers added to the map. https://fema.maps.arcgis.com/home/item.html?id=3f0ef15c7ca647c1a43ec47927c6684b

## USNG Feature Layer Display Configuration
Add text here

## USNG Table Configuration
Add text here

# Web App Detailed Instructions
Here is the web mapping application item in builder mode. This is where you make changes to the configuration of the application. https://experience.arcgis.com/builder/?id=9c74a78957d24994af8536ce1015f197

## Table Widget

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/35abd94e-6fb1-4ef7-8b18-0883f553d395">
</p>

1. Insert a new widget by clicking on the **Table** option and dragging it into the experience builder.
 
<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/dedb69eb-49d1-4cf6-b1ee-8b7d00fefb3e" width="300">
</p>

2. With the new Table widget selected, the Table pane opens on the right side of the screen to its Content tab. For **Arrangement style**, leave the default "Tabs" style.

3. Click **New Sheet** on the Content tab to configure the table.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/5ec68682-1dc1-461d-b4f9-c0233c689900" width="300">
</p>

4. Click **Select Data** and choose [5KM Grid Precalculation Table](https://fema.maps.arcgis.com/home/item.html?id=19335004a3f64fa7872a0809eeb76c3e). For **View**, choose "Selected features." **Label** the table "Run Order Table."

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/fd1d8af6-19cd-4411-a3fc-72924276df5c" width="300">
</p>

5. Under **Configure fields**, select "Customize". Then under **Select fields for initial display**, choose _Task Force_, _Miles_, _Minutes_, _IST Cashe/HEPP_, and _grid_id_ (5 fields in total).

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/eecab626-de18-4f82-af53-c2c43cea5b8c" width="300">
</p>

6. Under **tools**, "Show record count" is the only tool turned on.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/44ebe0be-249a-4e0d-8141-cdda16b88201" width="300">
</p>




## Map Widget

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/e32fd235-6941-4880-9db1-11f5e6590342">
</p>

1. From the Insert tab on the left side of the screen, click and drag a **Map** widget into the experience builder.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/b02b5cf1-25e4-4331-910e-738fa85e0733" width="300">
</p>

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/90bea426-0a2f-48fb-8f34-5fe08a85bfa4" width="300">
</p>

2. With the new Map widget selected, the Map pane opens on the right side of the screen to its Content tab. Click **Select map** under the Content tab.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/a842d914-71d6-43b9-b69f-b8cc35538ef3" width="300">
</p>

3. Then click **Select data**. Search for and select the web map [c6684b US&R Deployment Order Tool 2.0 Web Map](https://fema.maps.arcgis.com/home/item.html?id=3f0ef15c7ca647c1a43ec47927c6684b).

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/d13ea6cd-64a8-4b19-aad5-3856676be024" width="300">
</p>

4. Further down the Content tab, leave the **Initial view** as "Default."

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/69b6c992-4d18-442f-ab1a-9ce766125345" width="300">
</p>

5. Under **Tools**, the following should be turned on:

a. Zoom

b. Home

c. Navigation

d. Layers

e. Basemap

f. Measure

g. Extent navigate

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/da58cf2c-472b-4c85-b820-bff8ceb39bd9" width="300">
</p>

6. For **Tools layout** and **Options**, leave the defaults.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/9f4652fc-9c0b-4764-832c-0ac33157371e" width="300">
</p>

7. Under the Action tab, under Message action, click **Add a trigger**.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/f3374402-ef6d-4331-a691-53de2f2322ea" width="300">
</p>

8. Then click **Record selection changes**.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/6704fb71-57dd-48c9-b734-5817a6d06d0e" width="300">
</p>


9. Then click **Framework**.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/8aaaf204-5cd0-43e1-99c1-faab977c89c0" width="300">
</p>


10. Then click **Select data records**.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/ff66f027-9412-4a18-a151-6b54df0c37bb" width="300">
</p>

11. For Trigger data, select "5k USNG Grids (Display)". For the Action data, select "5KM Grid Precalculation Table."

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/cfb23f94-1be7-430d-a169-f58a580be784" width="300">
</p>

12. Under conditions, link "grid_id" to "grid_id."

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/fb66f418-46fc-47b4-9bca-770dd7d8ffec" width="300">
</p>




## NearMe Widget

1. From the Insert tab on the left side of the screen, click and drag a **Near Me** widget into the experience builder.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/9a9bec14-7f89-484c-8c31-16f6d869722f" width="300">
</p>


2. With the new Near Me widget selected, the Near Me pane opens on the right side of the screen to its Content tab. Under **Select a map widget**, click the drop-down menu to select "Map."

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/fb7e7a9d-e112-4eb2-a0b1-2a2c6a1e94ce" width="300">
</p>


3. Under **Analysis Settings**, choose "c6684b US&R Deployment Order Tool 2.0 Web Map” to configure the analysis settings.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/92181a06-56ef-45fe-9d33-7025778290ee" width="300">
</p>


4. Choose "Specify a location" as the **Search Method**. Label the **Heading** "Location." **Search distance** is "10 miles."

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/98dcabba-530d-429b-bf0d-d9aab087fd1e" width="300">
</p>


5. For **Inputs**, leave the defaults selected.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/709bd645-97b2-41f6-a6d7-fee0b2549480" width="300">
</p>


6. Near the bottom of the **Analysis Settings** pane, click "Add Analysis."

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/a4aa9fe4-0f4d-44e0-922d-33ff8ebddba4"</p>




7. A new pane opens titled **Edit Analysis**. For the following layers, complete these analysis settings. Click "OK" after completing each layer. Then click "Add Analysis" again to start the next layer. 
<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/16abfff2-14b6-444f-af66-e51f908dc474" width="300">
</p>

A) **US&R Catalog (Fed, State, Local - work in progress)**
* **Label:** US&R Resources (Fed, State, Local)
* **Analysis Type:** Proximity
* **Display Field:** Task Force Designation
* **Sort features:** Distance
* **Highlight results on map:** switched on

B) **State Emergency Operations Center (HIFLD)**
* **Label:** State EOC
* **Analysis Type:** Proximity
* **Display field:** name
* **Sort features:** Distance

C) **Local Emergency Operations Center (HIFLD)**
* **Label:** Local EOC
* **Display field:** NAME

D) **Fire and Emergency Medical Service (EMS) Stations (HIFLD)**
* **Label:** Fire and EMS
* **Display field:** NAME

E) **Hotels (Responder Lodging 2021)**
* **Label:** Hotels (Responder Lodging 2021)
* **Display field:** Hotel Name

F) **Major Sport Venues (HIFLD)**
* **Label:** Major Sport Venues
* **Display field:** NAME

G) **Convention Centers/Fairgrounds (HIFLD)**
* **Label:** Convention/Fairgrounds (HIFLD)
* **Display field:** NAME

H) **1,000,000 or more**
* **Label:** Airport (Large)
* **Display field:** Name

I) **100,000 - 999,999**
* **Label:** Airport (Medium)
* **Display field:** Name

J) **Less than 100,000**
* **Label:** Airport (Small)
* **Display field:** Name


When finished adding analysis settings for each layer, the result will look like the following screenshot:
<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/a7d7b221-3e45-4a0f-b997-6387df54271f"</p>


8. Scroll down to **Results**. Ensure that "Feature count" and "Approximate distance" are checked.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/57fff39d-406f-497e-a537-496871637099" width="300">
</p>


9. Return to the Content tab of the Near Me widget pane. Under **General Settings**, you can add a custom message to the widget. For example:
    
<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/74f47360-1d7f-496e-a79b-0426df895f16"</p>



10. Rename the widget. On the table of contents pane where the Near Me widget is selected on the left side of the screen, hover your mouse on the right side of the Near Me widget row. Click the 3 horizontal dots and select **Rename**. Change "Near Me" to "POA."

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/7666a770-d6e6-4db4-a5ca-cbecbc1a5abd"</p>









## Search Widget

1. Make sure the web map is selected on the table of contents pane.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/90dd966f-eeb2-429e-af91-841be06a7115"</p>

Click **Insert** on the top left.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/edaf43c4-8e99-4857-8d0b-0cb57253834d"</p>

Then click and drag the **Search** widget in the experience builder.

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/a82cf2c3-27c3-4488-b08b-72ebcaf197ba"</p>

2. The search pane opens on the right side of the screen. Under the Content tab, click **New search source.** Then select **Layer source.**

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/bfffb965-85fc-4f7a-8b9e-7f51c9083ac7"</p>

3. From the Set layer source pane, click **Select data.** Expand the layer "c6684b US&R Deployment Order Tool 2.0 Web Map."

4. Choose "1,000,000 or more" as the data layer and leave the view as Default.
* **Label:** Large Airports
* **Select searching fields:** Name
* **Display fields:** Name

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/9df9ad33-a3da-4191-9a73-65b1289bf3bf" width="300">
</p>

5. Repeat this step for the following layers:

**100,000-999,999**
* **Label:** Medium Airports
* **Select searching fields:** Name
* **Display fields:** Name

**Less than 100,000**
* **Label:** Small Airports
* **Select searching fields:** Name
* **Display fields:** Name

6. Click **New search source** again. Choose **Locator source.** Select **utility.** Under Organization, Geocoding, choose "Search USA Only Locator."
* **Label:** Search USA Only Locator
* **Display fields:** Default Address

7. Switch to the Action tab within the Search widget pane. Click **Add a trigger.** Choose **Record selection changes.** Choose **Map.** Then "Zoom to." Click **Select data.** Choose the following data layers and for each data layer, leave the view as default: 
* **Less than 100,000**
* **100,000 - 999,999**
* **1,000,000 or more**
* **Search USA Only Locator**

At the bottom of the Action settings pane, change the **Zoom scale** to custom as "36,000." 

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/325d6d84-07a2-4776-af86-74ec59612da4"</p>

8. Returning to the Action tab of the Search widget pane, click **Add a trigger.** Choose **Record selection changes.** Choose **Map.** Then "Flash." Repeat this step again and choose "Filter."

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/630a91c3-1bb2-42ad-b227-93f380d4b7c0"</p>







## Experience Builder Table of Contents? 

- describing which widgets are in sidecar 1 and sidecar 2

<p align="center">
  <img src="https://github.com/pjdohertygis/DeploymentOrderTool/assets/121051642/50b077a3-e30d-4f26-8ae8-216e361d3190"</p>



## Coordinates Widget?

## Route Analysis?

## Share?

## Edit?

## Job-Aid (Windows)
Add text here
