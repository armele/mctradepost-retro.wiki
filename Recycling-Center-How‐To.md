# Tutorial
The recycling center can be used to break items down into their components so they can be re-used for other purposes. It is especially helpful for Domum blocks that can accumulate as your village progresses in level.

To use the recycling center, just put the items you want recycled into the input box. The Recycling Engineer will process them - reporting back if the item cannot be recycled.  Up to two recycling processes per building level can be in progress at once, and a skilled Recycling Engineer can speed up the process. 

Success of recycling (including whether or not something can be recycled, and how much material can be recovered if so) depends on a variety of factors, including the building level, the level of damage something has taken (if damageable) and the primary skill of the recycling engineer handling the work. 

<p align="center">
  <a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/c0ad4cdb-5ec1-4cff-9d5d-6d67849e1276">
    <img
      width="286"
      height="306"
      alt="Recycling Input"
      src="https://github.com/user-attachments/assets/c0ad4cdb-5ec1-4cff-9d5d-6d67849e1276"
    />
  </a><br/>
  <em>Click image to enlarge</em>
</p>

There is also research available that can teach them how to strip enchantments from items and save them to enchanted books.

The progress of the recycling (and what will be produced) is available on the "Recycling Progress" tab of the building, where you can also cancel recycling that is in-progress in case you put something unintended into the queue.

<p align="center">
  <a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/8c08c83d-ed7d-4dc6-9327-fcf45b9d51ed">
    <img
      width="207"
      height="232"
      alt="Recycling Input"
      src="https://github.com/user-attachments/assets/8c08c83d-ed7d-4dc6-9327-fcf45b9d51ed"
    />
  </a><br/>
  <em>Click image to enlarge</em>
</p>

You can have couriers bring stuff from the warehouse to be recycled by requesting it from the "Recyclables" tab.

<p align="center">
  <a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/c0a0c2a7-cee6-45a3-b3d3-e09342a19038">
    <img
      width="286"
      height="306"
      alt="Recycling Input"
      src="https://github.com/user-attachments/assets/c0a0c2a7-cee6-45a3-b3d3-e09342a19038"
    />
  </a><br/>
  <em>Click image to enlarge</em>
</p>

## Settings
The Recycler can be set to discard things that fail to be recycled. This will destroy those items irretrievably. 

The Recycler can also be set to "scrap" items instead of recycling them. This will turn them into some amount of "scrap" items, which can be used to generate Lifting Gas.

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
The recycling building needs the following tags:
* One **container** with the "output_container" tag.
* One **container** with the "input_container" tag.
* One or more locations with the "grinder" tag (this is used to animate the recycling engineer through the recycling process, and should correspond to the "working parts" of the recycling center).