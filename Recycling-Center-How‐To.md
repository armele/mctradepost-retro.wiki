# Tutorial
The recycling center can be used to break items down into their components so they can be re-used for other purposes. It is especially helpful for Domum blocks that can accumulate as your village progresses in level.

To use the recycling center, just put the items you want recycled into the input box. The Recycling Engineer will process them - reporting back if the item cannot be recycled.  As the engineer grows in skill, their chance of recycling items increases.

<p align="center">
  <a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/9fb06761-62a1-4343-bcf2-5c907651ccb2">
    <img
      width="264"
      height="304"
      alt="Recycling Input"
      src="https://github.com/user-attachments/assets/9fb06761-62a1-4343-bcf2-5c907651ccb2"
    />
  </a><br/>
  <em>Click image to enlarge</em>
</p>

There is also research available that can teach them how to strip enchantments from items and save them to enchanted books.

As the building level increases more items can be recycled at once.

The progress of the recycling is available on the "Recycling Progress" tab of the building.

You can have couriers bring stuff from the warehouse to be recycled by requesting it from the "Recyclables" tab.
<img width="621" height="713" alt="image" src="https://github.com/user-attachments/assets/ccd2fed5-a502-40ee-8d61-186549b2af8d" />
<p align="center">
  <a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/ccd2fed5-a502-40ee-8d61-186549b2af8d">
    <img
      width="207"
      height="238"
      alt="Recycling Input"
      src="https://github.com/user-attachments/assets/9fb06761-62a1-4343-bcf2-5c907651ccb2"
    />
  </a><br/>
  <em>Click image to enlarge</em>
</p>

# Datapack Capabilities
Recycling recipes can be established by datapack by including recipe types of 'mctradepost:deconstruction'.  Any recipes of this type will be used first by the Recycling Center. If none are found, an analysis of recipes is used to derive a deconstruction recipe for the provided item.

Example:
`
{
  "type": "mctradepost:deconstruction",
  "input": { "item": "minecraft:bundle" },
  "results": [
    { "item": { "id": "minecraft:leather", "count": 5 }, "chance": 1.0 },
    { "item": { "id": "minecraft:string", "count": 1 }, "chance": 1.0 }
  ]
}
`

# Schematic Guidance