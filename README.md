# Rob vs. Bigfoot: The Great Sasquatch Hunt

A top-down, retro-style dungeon crawler. Rob, a 71-year-old hunter with a lantern, a net gun and a few bear traps, is tracking Bigfoot through ten nights and five very dark places.

*Made for Dad.*

---

## Quick start

1. Open `bigfoot-hunter.html` in any modern browser (Chrome, Safari, Firefox, Edge). It works on phones, tablets and computers.  
2. Press **Enter the woods**.  
3. Explore, set traps, and catch Bigfoot before he catches you.

The whole game is one file. There is nothing to install and no internet connection is needed to play (an offline browser just uses a plain fallback font).

---

## The story

Rob Hollis has chased the same shadow through these woods since '78. Tonight he finally has a plan: a lantern, a net, and some traps. The tracks lead from the pine forest up a frozen ridge, down into a swamp, through an abandoned logging camp, and into a cave.

---

## Controls

| Action | Keyboard | Phone / tablet |
| :---- | :---- | :---- |
| Move | `W A S D` or arrow keys | On-screen d-pad |
| Set a bear trap | `T` | **Set trap** button |
| Throw the net | `Space` or `F` | **Throw net** button |
| Open or close the map (pauses the game) | `M` | **Map** button |
| Mute or unmute music |  | The **♪** button by the score |

Walking into a monster swings Rob's cane.

---

## How to catch Bigfoot

1. **Find him.** Follow the compass and the written hints, and watch for glowing eyes in the dark.  
2. **Trap him.** Bigfoot runs when he sees you, so you can't just chase him. Set a bear trap on a trail, then herd him into it. A trapped Bigfoot is stuck for about 5 seconds.  
3. **Net him.** While he's stuck, get within two steps and throw the net. A net thrown at a free Bigfoot only has a small chance of working.

**Boss nights** are tougher. Each boss has several health pips shown over his head and in the top bar. Each successful net takes one pip, but then the boss tears free, roars, and charges. A charging boss hits hard, the roar dims your lantern, and a wolf answers the call. Lure the boss over a trap, net him, and repeat until the last pip is gone.

---

## The ten nights

| Nights | Place | Boss (last night of the site) | What's different |
| :---- | :---- | :---- | :---- |
| 1 to 3 | Pine Forest | **The Alpha** (night 3\) | The classic woods. |
| 4 to 5 | Frozen Ridge | **The Yeti** (night 5\) | Falling snow, and the lantern flickers. |
| 6 to 7 | Murky Swamp | **The Bog Beast** (night 7\) | Fog and mud patches that slow Rob down. Wisps are common. |
| 8 to 9 | Logging Camp | **Big Paul** (night 9\) | Log cabin walls, and bats that dim your light. |
| 10 | Bigfoot's Lair | **The Elder** (night 10\) | A dark cave. The final fight. |

Each place has its own music, and the bosses have their own tense theme.

---

## Dangers

- **Wolves:** They hunt you and bite for 1 damage. Two cane hits kill one.  
- **Skunks:** Harmless, but they spray and shrink your light for a few seconds.  
- **Wisps:** Drifting blue lights that pass through trees and drain a chunk of lantern oil on contact. One cane hit pops them.  
- **Bears:** Slow and tough (four cane hits), and they hit for 2 damage.  
- **Bats:** They live in the camp and lair, and flap in your face to dim the light.  
- **Darkness:** Your lantern oil slowly runs out, and your light gets smaller as it does.

Rob has **5 health**.

---

## Items

Pick these up by walking over them.

- **Oil:** Refills part of your lantern.  
- **Jerky:** Restores health.  
- **Trap:** One more bear trap.  
- **Net:** One more net.

---

## Map and compass

- The **minimap** in the top-right corner fills in as you explore. Open the full map with the **Map** button to plan a route. The game pauses while it's open.  
- The map shows your traps and, once Bigfoot is stuck, where he is.  
- The **compass** in the top-left corner has a red needle that points toward Bigfoot. The needle wobbles when he's far away and settles as you get close. If he's very far away, it just spins.

---

## Lives, checkpoints and scoring

- Rob has **3 lives**. If he goes down, he restarts at the first night of the current place, with the score he had when he got there.  
- If Rob loses his last life, the run is over and the game starts again from night 1\.

| Points for... | Score |
| :---- | :---- |
| Wolf, skunk, wisp, bat | 50 / 25 / 25 / 30 |
| Bear | 150 |
| Trapping Bigfoot | 100 |
| Landing a net hit on a boss | 300 |
| Finishing a night | 1,000, plus extra for health left, oil left and speed |

When a run ends in a win or a game over, a score in the top five lets you enter **three initials**, arcade style. Tap the arrows to change each letter, or type on a keyboard. The top five show on the title screen.

> High scores are saved in the browser on that device. They stay between visits, but don't carry over to other devices or browsers.

---

## Tips

- Set a trap in a narrow trail before you need it. It's much easier to run into a trap than to place one in an emergency.  
- Don't waste nets on a free Bigfoot. Wait until he's stuck.  
- Grab oil when you see it, especially in the swamp and the lair.  
- In the swamp, stay on dry ground when something is chasing you, because mud slows only Rob.  
- Use the full map between fights to find unexplored rooms and supplies.

---

## For tinkerers

Everything lives in `bigfoot-hunter.html`, in the `<script>` section.

- **Change the hero's name:** Search the file for `Rob`.  
- **Places, bosses, colours and music:** Look for the `SITES`, `BOSSES`, `TH` (themes) and `TR` (music tracks) lists near the top of the script.  
- **Difficulty:** The monster counts for each place are in `SITES`, and each boss's health is in `BOSSES`.  
- **Music:** The tunes are written as MIDI-style note numbers and played with the browser's built-in audio, so no sound files are needed.

---

## Credits

Built in HTML, canvas and Web Audio with help from Claude. Cover art is in the same retro box-art style.

Happy hunting