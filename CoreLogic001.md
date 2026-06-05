## *Yu-Gi-Oh! Master Duel* Test Suite: Core Logic & Card Mechanics

### 1. Card Effect Inheritance & Continuous Rules

* **Test Case ID:** TC-RULE-001
* **Feature:** Continuous Effect / Property Inheritance (*Enneacraft* Mechanics)
* **Pre-conditions:**
  * Player A controls **"Enneacraft Aiza.LEON"**.
  * Player A controls **"Enneacraft Aiza.LEON"** (the target/recipient of the effect).
  * Player B has a Quick-play card (**"Forbidden Droplet"**) in hand.
* **Test Steps:**
  1. Conduct the field setup so that **Enneacraft Aiza.LEON** is face-down, with another card on field.
  2. Player B activates a card or effect that triggers any Enneacraft monster.
  3. Player A activates a monster in response, to which Player B activates a card in response, fulfilling the conditions for **Enneacraft Aiza.LEON**.
  4. Player A activates **Enneacraft Aiza.LEON**.
  5. Player B does a combo that includes adding a card and send a monster to GY, to check if Aiza.LEON is copying Archa.TAIL's effect.
  6. Player B activates **"Forbidden Droplet"**, negating **Aiza.LEON**. Verify if the continuous effect provided by *Aiza.LEON* is successfully suppressed. 
* **Expected Result:** * **Step 6:** While Monster Y's *own* printed effects are negated, the continuous effect granted *externally* by Enneacraft must be evaluated correctly based on Yu-Gi-Oh! layers (e.g., if it's a state-granting continuous effect, it should remain active unless Enneacraft itself is negated, or safely terminate if the inheritance depends on Monster Y's active status).
  * No game desynchronization or illegal game-state crashes occur.

---

### 2. Chain Link Resolution & Fast Effect Timing

* **Test Case ID:** TC-CHAIN-001
* **Feature:** Simultaneous Effects Go On Chain (SEGOC) Order Prompting
* **Pre-conditions:** Player A has "Toggle Response" set to **AUTO** or **ON**. Multiple trigger effects fulfill their activation conditions at the exact same time (e.g., two monsters are destroyed by a single card effect simultaneously).
* **Test Steps:**
  1. Wipe the field using a card like "Lightning Storm" to trigger multiple graveyard-activation effects simultaneously.
  2. Observe the UI prompt asking to order the Chain Links.
  3. Manually select the order of Chain Link 1 and Chain Link 2.
* **Expected Result:**
  * The UI must correctly display the card selection wheel/list allowing the player to manually choose the chain order.
  * The game state must resolve backwards perfectly ($CL2 \rightarrow CL1$).
  * Card animations and activation windows must execute in the exact chosen sequence without skipping steps.

---

### 3. Deck Building & Filter UI Validation

* **Test Case ID:** TC-DECK-001
* **Feature:** Advanced Text Search Filtering & Text Substrings
* **Pre-conditions:** Player is in the Deck Editor menu.
* **Test Steps:**
  1. Click the text search bar and enter a specific archetypal string containing special characters (e.g., `"Elemental HERO"`).
  2. Apply a secondary filter: **Card Type = "Spell"** and **Rarity = "UR"**.
  3. Clear all filters using the "Reset" button.
* **Expected Result:**
  * The card pool should instantly refresh to display *only* Ultra Rare Spell cards containing the exact string "Elemental HERO" in their name or text.
  * Hit results must display correct card arts without texture tearing or loading lag.
  * Clicking "Reset" must instantly clear the text input and dropdown selections, restoring the default layout smoothly.

---

### 4. Currency Sync & Pack Pull Mechanics

* **Test Case ID:** TC-SHOP-001
* **Feature:** Multi-pack Purchase Interruption & Wallet Deductions
* **Pre-conditions:** Player account possesses exactly $1,000$ Gems. Internet connection emulation tool is ready to introduce packet loss.
* **Test Steps:**
  1. Navigate to the In-game Shop and select a "10-Pack Pull" for $1,000$ Gems.
  2. Click buy. At the exact millisecond the transaction confirmation screen passes but before the pack-opening animation renders, cut the network connection entirely for 5 seconds.
  3. Re-establish the internet connection and let the client auto-reconnect.
* **Expected Result:**
  * The game client must graceful recover without hard-crashing to the desktop.
  * The server side must have securely processed the transaction: Gems drop to $0$.
  * The pulled cards must be safely injected directly into the player's collection database silently, verifiable by checking "New Cards Obtained" logs in the inventory, ensuring no currency or item loss.
