# Scaling 📏

The scaling screen empowers you to resize the NPC model dynamically in the X, Y, and Z directions,
giving you full control over their dimensions.

![Scaling](images/scaling/scaling.png)

This process automatically adjusts the hitbox of the NPC to align with its new size, ensuring a
proportional fit. 📦

![Scaling Hitbox](images/scaling/scaling_hitbox.png)

Keep in mind that for oversized NPCs, you may need to respawn them to ensure the correct hitbox size
in certain scenarios. 🔄

## Model Part Scaling 🎨

✨ **Since Version 6.x**

You can now scale individual body parts of your NPC for even more customization!
This allows you to create unique NPC appearances like large heads, long arms, or custom proportions.

### Available Model Parts

Depending on your NPC model, you can scale different body parts:

**Humanoid Models:**

- `HEAD` - The NPC's head
- `BODY` - Torso/body
- `LEFT_ARM` / `RIGHT_ARM` - Individual arms
- `LEFT_LEG` / `RIGHT_LEG` - Individual legs
- `HAT` - Hat layer (if applicable)

**Other Models:**

- `LEFT_FRONT_LEG` / `RIGHT_FRONT_LEG` - Front legs (quadrupeds)
- `LEFT_HIND_LEG` / `RIGHT_HIND_LEG` - Hind legs (quadrupeds)
- `TAIL` - Tail (if applicable)
- `LEFT_WING` / `RIGHT_WING` - Wings (if applicable)

### Using the Scaling UI

In the scaling configuration screen:

1. Select the body part you want to scale
2. Adjust the X, Y, and Z sliders for that specific part
3. Enable **Proportional Scaling** to maintain aspect ratio while scaling
4. Changes are applied in real-time for preview

![Model Part Scaling](images/scaling/scaling.png)

### Proportional Scaling Option

✨ **Since Version 6.x**

The **Proportional Scaling** checkbox locks all three axes (X, Y, Z) together:

- ✅ **Enabled**: Adjusting one slider automatically adjusts the others proportionally
- ❌ **Disabled**: Scale each axis independently for unique shapes

This is useful when you want to maintain the NPC's proportions while making them larger or smaller.

### Scaling via Commands

✨ **Since Version 6.x**

You can scale individual body parts using commands for precise control:

**Scale uniformly (same value for X, Y, Z):**

```bash
/easy_npc scale <NPC> <ModelPart> <Scale>
```

**Scale with individual axis values:**

```bash
/easy_npc scale <NPC> <ModelPart> <X> <Y> <Z>
```

**Examples:**

Make the head twice as large:

```bash
/easy_npc scale @e[type=easy_npc:humanoid,limit=1] head 2.0
```

Make arms longer (Y-axis stretched):

```bash
/easy_npc scale @e[type=easy_npc:humanoid,limit=1] left_arm 1.0 1.5 1.0
/easy_npc scale @e[type=easy_npc:humanoid,limit=1] right_arm 1.0 1.5 1.0
```

Make legs thicker (X and Z axes):

```bash
/easy_npc scale @e[type=easy_npc:humanoid,limit=1] left_leg 1.5 1.0 1.5
```

Create a "chibi" style NPC (large head, normal body):

```bash
/easy_npc scale @e[type=easy_npc:humanoid,limit=1] head 1.5 1.5 1.5
/easy_npc scale @e[type=easy_npc:humanoid,limit=1] body 0.8 0.8 0.8
```

### Tips for Model Part Scaling

- 🎨 **Creative Designs**: Combine different part scales to create unique NPC appearances
- ⚖️ **Balance Proportions**: Use proportional scaling for realistic size changes
- 🔧 **Fine-Tuning**: Use commands for precise, repeatable scaling values
- 💾 **Save as Preset**: Save your scaled NPC as a preset to reuse the configuration
- ⚠️ **Model Compatibility**: Not all model parts are available on all NPC types - the UI will show
  only compatible parts

## Scaling Limitations

- Scaling values range from **0.1** to **10.0** for each axis
- Very large or very small NPCs may have hitbox synchronization issues
- Custom model NPCs may have limited scaling support
- Some model parts may not be available depending on the NPC type
