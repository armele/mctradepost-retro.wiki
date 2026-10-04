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
Trade Post Stations can connect through any combination of rail, trade road, and navigable water.
Valid rail blocks are defined by the mctradepost:track block tag, which includes _minecraft:rails_ and Create tracks by default. Valid road blocks are defined by _mctradepost:trade_roads_, which includes Trade Post roads and, when installed, _via_romana:path_block_. Modpack authors can add compatible blocks to these tags.

Use a Trade Interchange wherever a route changes between rail and road. Use a Trade Dock wherever it enters or leaves water. A dock’s ledge must face the water; the water may be beside the dock or one block below it. The land route connects to the opposite side.

## Water Routes
Water routes require the exporting colony to have completed Maritime Trade research. They follow horizontally connected water with unobstructed space above it. Each dock-to-dock water leg is limited by the _maximumWaterRouteDistance _configuration value: 1,000 blocks by default, configurable up to 10,000. This limit applies to the actual navigable path, not merely the straight-line distance.

Longer water routes can be created by placing intermediate Trade Docks, dividing the journey into multiple water legs. Each leg must remain within the configured limit; an intermediate dock does not need a road or rail connection. Route discovery can consider up to 32 docks, selecting first those lying upon the straight-line corridor to the destination.

Water routes are unlocked with the Maritime Trade research.

## Air Routes


# Schematic Details
If you are creating your own Trade Station schematic, here's what you need to know:
* The station needs to be connected by rail to other colonies (or an outpost) to be effective, so include rail within the schematic, connecting to the edge of the schematic.
* One rail or road position needs to be tagged with the "station_start" tag. This will be the originating location of the track connection validations and trade cart shipments.
