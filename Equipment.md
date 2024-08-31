# Equipment 🛡️

Equip your NPCs with top-notch gear using the equipment screen. Give them a unique look by
displaying items in their hands or on their bodies.

![Inventory](images/equipment/equipment_screen.png)

## Equipment Slots 🎽

Maximize your NPC's style and protection with these equipment slots, just like you would with a
player:

- **Head** 🎩
- **Chest** 🧥
- **Legs** 👖
- **Feet** 👟
- **Main Hand** 🤲
- **Off Hand** 🤚

The checkbox next to each slot allows you to toggle the visibility of the item on the NPC.
The item will still be equipped, but it won't be displayed on the NPC.

## Advanced Equipment & Commands 🛠️

For more control over your NPC's gear, use these advanced commands to equip them with specific items
quickly and efficiently:

- **armor.head**
- **armor.chest**
- **armor.legs**
- **armor.feet**
- **weapon.mainhand**
- **weapon.offhand**

Use the `weapon` slot to automatically equip the item in either the main or off-hand. Note that this
may not work as expected if the item isn't classified as a weapon or is a modded item.

### Equipment Set Command 🛡️

To equip an NPC with a specific item in a chosen slot, use this command:

```bash
/easy_npc equipment set <NPC UUID> <Slot> <Item>
```

#### Examples

Equip a dragon head:

```bash
/easy_npc equipment set c3865a82-fa0c-40a1-98aa-8b7504b4d5ba armor.head minecraft:dragon_head
```

Equip a bucket (because why not?):

```bash
/easy_npc equipment set c3865a82-fa0c-40a1-98aa-8b7504b4d5ba armor.head minecraft:bucket
```

### Equipment Remove Command 🧹

To remove an item from a specific slot, use this command:

```bash
/easy_npc equipment remove <NPC UUID> <Slot>
```

#### Example

Remove the item from the head slot:

```bash
/easy_npc equipment remove c3865a82-fa0c-40a1-98aa-8b7504b4d5ba armor.head
```