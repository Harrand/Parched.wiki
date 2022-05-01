# Parched
## Introduction
Parched will be a 2D physics-based puzzle game. You have the power to weave small balls into existence. You will need to use these balls to navigate obstacles and feed various gods to appease them.

Gods are picky! They only care for certain flavours of balls. Feed them wrongly and you will suffer their wrath!

## Example
Image below shows an example level.

![Example 0](https://raw.githubusercontent.com/Harrand/Parched/readme_storage/design/example0.png)

* Large black circle indicates play area.
* White reticule indicates where mouse is pointing. This is where the player can spawn balls.
* Grey circles are destructive. Any spawned balls touching it are instantly deleted.
* Light blue circles are selective - They only collide with blue balls.
    * This means that red balls pass straight through it, going straight into the grey void.
* Blue bar indicates a special trigger. Triggers affect a ball that touches it in some way.
    * In this level, any ball that touches the trigger turns blue.
* Blue and black dotted area is also selective.
    * Also blocks blue balls! This means blue balls are blocked from reaching the goal.
* Gold circle represents the goal.

<details>
  <summary>Solution (Spoiler)</summary>
  Cheater!
  
  1. Create balls which fall through the blue bar.

  2. Those balls will collide with the light blue circles, avoiding the grey void. Keep going until the light blue is covered in a layer of blue balls.

  3. Now create more balls that dont turn blue. The blue balls from before will act as a safety net, preventing the other balls from falling into the grey void.

  4. These non-blue balls will slowly fill the floor until they leak through the blue-and-black barrier and reach the goal node. Level complete!
  
</details>

This would be considered an easy-medium level. Hopefully the mechanic of using the blue balls as a floor won't be too finnicky. It will be difficult to make these sorts of mechanics feel nice to the player. Solving such puzzles should satisfy the player, so long as the difficulty curve is reasonable.

