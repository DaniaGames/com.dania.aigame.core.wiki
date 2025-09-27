## Overview
The game is played between **two teams**:  
- **Red Team** → **FOX** 🦊  
- **Blue Team** → **Rabbit** 🐇  

**Goal:** Be the first team to reach **100% resources**.

**Ways to gain resources:**
1. **Control the Point** – Hold the central control point to slowly build resources.
2. **Capture the Flag** – Steal the enemy’s flag and bring it back to your base for an instant boost.

---

## Control Point 🏆

### Unlocking
- The control point unlocks **30 seconds** after the game starts.
- When unlocked, it begins in a **neutral (uncontested)** state.

![unlockpoint](https://github.com/user-attachments/assets/1a40407a-fb88-4b4a-9d5f-8bc55a318493)

- To capture it:
  - Your team must be **alone** on the point for **5 seconds**.
  - This begins the **flip** process toward your team’s control.

<img src="https://github.com/user-attachments/assets/5baeb784-803b-4d2c-a043-0ce6f990957c" width="500" alt="Overtime" />

### Flipping Mechanics
- If **only one team** is on the point:
  - Flipping progress moves toward their control.
- If the **opposite team enters**:
  - Flip progress **pauses** until only one team remains.
- **Progress is stored separately** for each team:
  - Example: If Blue is 50% toward flipping and Red takes over, Blue’s progress will drain to 0% before Red’s progress starts building.

**Important:**  
- You **gain resources** only while your team **fully controls** the point.  
- Control is only switched once the flip process completes.

<img src="https://github.com/user-attachments/assets/4d183371-66ea-4e33-80d9-12805f2c6a1a" width="500" alt="Overtime" />

### Resource Gain
- Full control = Steady resource increase.
- **120 seconds of full control** = **100% resources** (game won).

### Overtime
- Triggered if the non-controlling team is on the point during the **final 5 seconds** of capture progress.
- Overtime lasts **5 seconds** but **pauses** if the non-controlling team is still on the point.
- This gives teams a last chance to contest before losing.

<img src="https://github.com/user-attachments/assets/7cfc1a4f-f4d3-4577-a5bb-c6a9303e2f49" width="500" alt="Overtime" />

---



## Capture the Flag 🚩

**Capturing a flag instantly grants +10% resources.**  
This works even during **overtime**—meaning a team can win in overtime by capturing a flag.

### Flag Spawning
- Each team has **3 possible flag zones**.
- At game start:
  - Flags are locked for 30 seconds.
  - Afterward, each flag spawns randomly in one of its zones.
- After a capture:
  -The flag respawns in a **different random zone** for that team.

<img width="567" height="562" alt="map" src="https://github.com/user-attachments/assets/0e94ab80-d561-4d43-9c04-fced9fe656b1" />

### Picking Up the Flag
- Stand alone on the **enemy flag** for **5 seconds** to pick it up.
- If an enemy is also there, the flag is **contested** and cannot be picked up.

<img src="https://github.com/user-attachments/assets/c2af370f-7838-49be-8bef-9f3cf31cfdd3" width="500" alt="Overtime" />

### Returning Your Flag
- Stand alone on your **friendly flag** (if it’s outside its zone) for **5 seconds** to return it.
- Contested rules are the same—an enemy nearby blocks the return.
- Returned flags go **back to the same zone** they were stolen from.

<img src="https://github.com/user-attachments/assets/20910999-9762-4c79-81f4-94f92cd41eee" width="500" alt="Overtime" />

### Capturing the Flag
- Bring the enemy flag to your **capture zone**—but only if your own flag is present there.
- No flag at your base? → No capture.
- Upon capture:
  - +10% resources awarded instantly.
  - The captured flag respawns at a **random friendly zone**.

<img src="https://github.com/user-attachments/assets/37a08f6b-63ea-4ed3-bdff-465bc2c3d513" width="500" alt="Overtime" />

### Flag visibility
- The flag is only visible by sight as long as it is at a friendly zone.
- If the flag is picked up it will be visible to all agents untill it has been returned to a friendly base by being captured or returned.
- Agents always know the position of their own flag.
- If the carrier is knocked out, the flag **drops on the ground**.

---
## Power-Ups & Buffs ⚡

🎲 Power-Ups randomly spawn around the map 🗺️. If an agent consumes one, there’s a 50/50 chance of getting a buff 🟢 or debuff 🔴.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/88d3cf98-86db-45fe-b5b0-f34159af8a5f" />

### Buff 🟢💨

- 100% movement speed for 12s ⏱️.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/113dda63-d684-473a-af92-0614803c820c" />

### Debuff 🔴🐌

− 50% movement speed for 12s ⏱️.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/e565ecaa-ede9-4156-b598-599c0a73a64e" />
---

## Combat 🎯

- All combat is done with **dodgeballs**.
- If you hit an enemy with an **armed** ball, they are **knocked out** instantly.
- **Respawn time:** 10 seconds at your team’s base.

<img src="https://github.com/user-attachments/assets/2ee6a3b3-83c9-4922-bfd4-db76c05f97f7" width="500" alt="Overtime" />

### What is an “Armed” Ball?
- A ball is armed until it touches the **environment** (ground, tree, rock, etc.).
- Armed balls can hit **multiple players** in one throw if they bounce between them.

<img src="https://github.com/user-attachments/assets/eaa64613-c953-4c6c-a20f-e35f74c0f5c1" width="500" alt="Overtime" />

### Respawning
- An agent respawns 10 seconds after it has been knoced out
<img src="https://github.com/user-attachments/assets/6ec27bb7-5ebe-433d-ac3f-a23284f84e15" width="500" alt="Overtime" />

---
## Match Timer & Sudden Death ⏱️💀

### Match Time Limit
- Each match has a **5-minute time limit** (customizable in settings).
- A countdown timer shows the remaining time.
- When time expires, the game doesn't end immediately—instead, **tiebreaker rules** determine the winner.

### Tiebreaker System (When Time Expires)
If no team has won by the time limit, the winner is determined by this **priority order**:

1. **🏆 Control Point Progress** (1st Priority)
   - The team with the **higher capture percentage** wins.
   - Example: Red 60%, Blue 40% → **Red Wins**.

2. **🚩 Flag Captures** (2nd Priority)
   - If capture percentages are equal, the team with **more flag captures** wins.
   - Example: Both teams 50%, but Red captured 3 flags vs Blue's 1 → **Red Wins**.

3. **💥 Knockouts** (3rd Priority)
   - If flag captures are also equal, the team with **more enemy knockouts** wins.
   - Example: Everything tied, but Red knocked out 8 enemies vs Blue's 5 → **Red Wins**.

4. **⚔️ SUDDEN DEATH** (Final Resort)
   - If **everything is perfectly tied**, the match enters **Sudden Death Mode**.
   - A blinking red **"SUDDEN DEATH!"** indicator appears.
   - **The next knockout immediately wins the game** for that team.

### Sudden Death Rules
- **No time limit** during sudden death—it continues until someone is knocked out.
- **All other victory conditions are disabled** (control point progress, flag captures don't matter).
- **First team to score a knockout wins instantly**.
- The match becomes purely about combat and survival.
---

## Quick Facts 📜

- **Win Condition:** Reach **100% resources** first, OR win via sudden death.
- **Resource Gain:**
  - Control point: Gradual gain.
  - Flag capture: Instant +10%.
- **Key Timers:**
  - 5min → Match time limit (customizable).
  - 30s → Control point unlock + flags spawn.
  - 5s → Time to pick up or return a flag.
  - 120s → Full control point hold = victory.
  - 10s → Respawn delay.
  - 5s → Overtime duration.
- **Tiebreaker Priority:** Control % → Flag captures → Knockouts → Sudden death.
- **Sudden Death:** Next knockout wins instantly.
