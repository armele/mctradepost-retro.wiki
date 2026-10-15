# Tutorial
The marketplace is the cornerstone of the Trade Post mod. After building your marketplace you'll see a box with a sign on it - "Inventory Management". To tell the shopkeeper what to sell, put an item or items into this box.  The shopkeeper will analyze it, and add it to their list of things that can be sold as souvenirs.

<p align="center">
  <a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/9fb06761-62a1-4343-bcf2-5c907651ccb2">
    <img
      width="376"
      height="382"
      alt="Marketplace inventory management box"
      src="https://github.com/user-attachments/assets/9fb06761-62a1-4343-bcf2-5c907651ccb2"
    />
  </a><br/>
  <em>Click image to enlarge</em>
</p>

If the items have a market value, they'll show up in the Sellables tab. From here you can turn on or off whether a given item can be sold.

<p align="center">
  <a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/9d301bec-3862-4635-ad45-73b0cfd4a993">
    <img
      width="204"
      height="232"
      alt="Marketplace sellables tab"
      src="https://github.com/user-attachments/assets/9d301bec-3862-4635-ad45-73b0cfd4a993"
    />
  </a><br/>
  <em>Click image to enlarge</em>
</p>

As visitors start coming to the marketplace and making purchases your current balance will increase. 

<p align="center">
  <a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/15330296-d4cb-4402-b0ba-04edf89457ba">
    <img
      width="202"
      height="232"
      alt="Marketplace balance display"
      src="https://github.com/user-attachments/assets/15330296-d4cb-4402-b0ba-04edf89457ba"
    />
  </a><br/>
  <em>Click image to enlarge</em>
</p>

You can check your balance on the economics tab (1). You can withdraw trade coins using the ‡ button (once the building reaches level 2, by default) (2).  The conversion rate is at the bottom of the tab (3).

With research you can unlock and advance the Rare Finds tab, where your shopkeeper offers you deals they have discovered. Further research allows you to sign up for repeated subscriptions of most Rare Finds discoveries.

<p align="center">
  <a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/7b6db6f3-44f6-4a32-9c97-00415ff367c8">
    <img
      width="205"
      height="233"
      alt="Marketplace rare finds tab"
      src="https://github.com/user-attachments/assets/7b6db6f3-44f6-4a32-9c97-00415ff367c8"
    />
  </a><br/>
  <em>Click image to enlarge</em>
</p>

Research can also unlock the Retained Search screen, where you can invest experience to inspire your shopkeeper to find specific targeted discoveries for the Rare Finds results.

<p align="center">
  <a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/f8203a7b-130b-4fda-9e00-48a7c9db2056">
    <img
      width="205"
      height="233"
      alt="Marketplace rare finds tab"
      src="https://github.com/user-attachments/assets/f8203a7b-130b-4fda-9e00-48a7c9db2056"
    />
  </a><br/>
  <em>Click image to enlarge</em>
</p>

# Schematic Details
If you are creating your own Marketplace schematic, here is what you need to know:
* One container needs to be tagged with the "inventory" tag.
* Two positions containing item frames should be tagged with the "display_shelf" tag for each level of the marketplace (so 2 at level 1, up to 10 for the level 5 building).

# ModPack Notes
You can configure a different base currency for trades, if desired. To do this:
* In the configuration file mctradepost-common.toml, update the [marketplace] section, _tradeCurrency_ setting to the item identifier of your base currency. The default is "mctradepost:mctp_coin" - the lowest level coin that comes with Trade Post.
* Give the coin the _mctradepost:base_currency_ tag (with a datapack).  By default, the Trade Post coin and the copper coin from Lightman's Currency has this tag.
* This new currency will be used for trades, pet shop costs and will be what is withdrawn from the marketplace hut.
* Wishing Well rituals **still use their Trade Post coins**.
* The Currency Exchange item allows conversion between your new currency and the Trade Post default.
* The Bartender knows how to make change, if you want to teach them that recipe for automation purposes.

You can configure the sales value of items sold in the marketplace by including a datapack file **mctradepost:item_values.json**.  In that file you can define the sales value of the items.  Example:
```
{
"replace": false,
"values": {
    "minecraft:coal": 1,
    "minecraft:coal_ore": 1,
    "minecraft:emerald_ore": 8,
    "minecraft:gold_ore": 3,
    "minecraft:iron_ore": 1
    }
}
```
