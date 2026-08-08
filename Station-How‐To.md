# Tutorial
The Trade Station enables you to trade with other colonies, if they also have a Train Station, and your stations are connected by rail.

Connected stations (or Outpost) are reflected in your Station Connections tab.
<p align="center">
  <a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/c3ce549d-d167-44c0-9398-a96f78de3873">
    <img
      width="206"
      height="233"
      alt="Station Connections"
      src="https://github.com/user-attachments/assets/c3ce549d-d167-44c0-9398-a96f78de3873"
    />
  </a><br/>
  <em>Click image to enlarge</em>
</p>

In the Imports tab you can select what items you want to buy from other colonies, how many you need (per shipment), and what you are willing to pay per shipment.  Supplies allowing, there can be  1 shipment per day per supplying colony.  Other colonies will choose whether or not to meet this request. It is possible for multiple colonies to choose to meet this need. To pay for your imports you must have Trade Coins available to cover the costs. Your Stationmaster will request them when needed, and the Shopkeeper will mint them on demand (if autominting is turned on).

<p align="center">
  <a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/03afb7b6-684c-4f48-89c4-81119b95efdd">
    <img
      width="205"
      height="232"
      alt="Imports"
      src="https://github.com/user-attachments/assets/03afb7b6-684c-4f48-89c4-81119b95efdd"
    />
  </a><br/>
  <em>Click image to enlarge</em>
</p>

In the Exports tab you can choose whether or not to meet another colony's desired needs. By checking the box to take their offer your Stationmaster will export the desired supplies (if available) in exchange for the listed Trade Coin price. Payment coins will be paid upon arrival of the shipment.

<p align="center">
  <a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/872ecf1a-1135-492a-bd22-2f9bc4a79b6b">
    <img
      width="207"
      height="234"
      alt="Imports"
      src="https://github.com/user-attachments/assets/872ecf1a-1135-492a-bd22-2f9bc4a79b6b"
    />
  </a><br/>
  <em>Click image to enlarge</em>
</p>

# Valid Trade Routes
Trade Post Stations can connect over any block recognized as a Trade Post track (rail) or Trade Road (road). Valid rail is defined by blocks in the mctradepost:track block tag, and that tag includes everything in minecraft:rails. Valid road is defined by blocks in the mctradepost:trade_road tag (which by default includes Via Romana roads).

So to add a rail block as a recognized track, you can give it the mctradepost:track tag, and to add a block as a valid trade road block give it the mctradepost:trade_road tag.

If your trade route is multi-modal, transitions between road and rail need to use a Trade Interchange, and transitions between water and either road or rail need to use a Trade Dock. Note that the Trade Dock orientation is important - the ledge of the dock must point towards the water.

# Schematic Details
If you are creating your own Trade Station schematic, here's what you need to know:
* The station needs to be connected by rail to other colonies (or an outpost) to be effective, so include rail within the schematic, connecting to the edge of the schematic.
* One rail or road position needs to be tagged with the "station_start" tag. This will be the originating location of the track connection validations and trade cart shipments.
