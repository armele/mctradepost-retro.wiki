# Tutorial
The resort attracts colonists to come vacation. The lower a colonists adverse stat is (the one "opposite" to their primary job stat), the more susceptible to advertising the worker is, and therefor the more likely they are to go on vacation.

When a colonist goes on vacation at the resort they'll ask for a few things to be delivered that will complete their ideal vacation. Many of these things can be crafted by the Bartender (a resort worker who can be taught crafting recipes) and everything can be distributed by the Guest Services resort worker.

Colonists cannot work while on vacation, but when their vacation is complete they will generate trade coins (and their adverse stat will improve, reducing their need for future vacations until once again their job wears them out).

If you are introducing the Trade Post mod to an existing colony, be aware that when you build the resort it is possible that many of your citizens will need a vacation - especially if they have been in the same job for a long time (and thus likely have a very low adverse stat).

Note that this building was introduced before the "IDLE" worker logic in the core mod; while thematically similar, they are actually unrelated.

# Data Pack Capabilities
The remedies for burnout are defined by files that can be datapacked. 
**Location**: data\mctradepost\burnout
**File Name**: Should match stat to be repaired (for example "dexterity.json" to define the remedy items to repair dexterity).
File Definition:
`{`
  `"remedy": [`
    `{`
      `"id": "mctradepost:bar_nuts",`
      `"count": 1`
    `},`
    `{`
      `"id": "mctradepost:cold_brew",`
      `"count": 1`
    `}`
  `]`
  `, "message": "I am a bit clumsy!"`
`}`


# Schematic Guidance
This building needs 2 or 3 seating positions tagged with the "relaxation_station" tag.