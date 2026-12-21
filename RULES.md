# The Cosmic Fool | Rules of the transferred build

## Shared foundations

A wave is a turn. Defend each incoming attack individually. A higher card of the same suit wins. A trump beats any non-trump. Only a higher trump beats a trump. Equal rank by itself never works. Spades start as trump. A legal effect can modify a card or the trump. Unanswered cards cost one player HP each before blocks and return to the bottom of enemy stock. They never enter the player hand. Zero player HP loses. Use End Turn to resolve, even when attacks remain. Auto Turn is a heuristic assistant. The hand limit is ten. Draw counts are new cards up to that limit, never a refill to that number.

## Cosmic Journey

- Phoenix starts at 28 HP. Rebirth burns one held non-temporary card once a turn for a random temporary ordinary replacement. Unused temporary cards expire at turn end.
- Smith starts at 24 HP. Forge combines the first card's suit and second card's rank, spending both. Repeat as often as materials allow. Forged cards can be forged again. Temporary cards cannot be materials.
- HP carries between fights. Healing caps at path maximum. After fight four, restore full HP and select one of three path relics for the remainder of the run. Some require a suit choice. The final win ends the run.
- Each encounter creates one standard four-suit pool, Ace high, extending down by one rank per clear. Split it afresh into equal halves, weighted toward stronger player cards with the Ace of Spades in the opening hand. Add owned powers to the player half after splitting. Trump Shift adds an extra printed-suit 2 as well. Modifiers are additional to the table.
- Each side keeps its own pile throughout that fight. Deal six to the player, then draw six per wave within the cap. The enemy starts with four hidden cards and refills toward five. It normally plays four attacks, preferring fresh cards to returned ones. Alarm Contract can modify individual waves. No automatic boss ramp.
- Each side shuffles only its own discard as needed, including partway through a draw. At turn cleanup, spent, burned and used Power Cards recycle as their printed originals. Enemy attacks that were covered recycle on the enemy side. Unanswered attacks return directly to enemy stock. Do not duplicate generated cards or shuffle in cards in hand, in play, held in orbit or explicitly removed. Stock exhaustion cannot win or lose. No Final Strike.
- A power has a printed rank and suit and can defend normally. Inspect for its tooltip. Drag to the middle to activate when eligible. Select a target if several are possible. Some powers arm an effect for later. The HUD tracks event, tool, relic and powers. Check engine.js actions for all restrictions, triggers and costs.
- On Ember Crucible, one random card is Scorched each turn. Using it costs 1 HP. Leaving it unused clears the mark at turn end. At Event Horizon, covering the first lane puts another eligible held card in orbit for the following turn if available. It counts against hand capacity and returns after that turn.

| Encounter | Base cards | Each side | Lowest rank | Enemy HP |
|---|---:|---:|---|---:|
| 1 | 24 | 12 | 9 | 14 |
| 2 | 28 | 14 | 8 | 20 |
| 3 | 32 | 16 | 7 | 26 |
| 4 Dragon, Ember Crucible | 36 | 18 | 6 | 32 |
| 5 | 40 | 20 | 5 | 38 |
| 6 | 44 | 22 | 4 | 44 |
| 7 | 48 | 24 | 3 | 50 |
| 8 Event Horizon | 52 | 26 | 2 | 56 |

Enemy HP reaching zero is the only clear condition. Live attack damage is pending. Use Clear Encounter to test later stages. Auto Turn cannot win by itself. The isolated simulation uses 1 damage per successful defence and 1 per miss, full starting health per fight and no optional upgrades. Its averages for successful fights rise from about 4 to 17 turns. These are not full-run win rates.

## Rewards and routes

After wins 1–3 and 5–7 choose one of three Power Cards. Offers exclude already owned names. Rewards add their listed number of copies in subsequent fights. After each reward, including the Act I relic, pick a hidden route, choose one eligible event option or leave, then continue. The current code also routes through a fork between fights 4 and 5. Events generally affect the next fight. Hull Padding and All In can appear only before fights 4 and 8. All In requires missing HP for its first option, or at least 13 current HP and 3 missing for the second. Check eligible() for the rest.

Both routes before each boss converge on a visible shop after the event. Barter Stall never appears as a random event. Pick at most one tool for that boss or leave. Five tools are shuffled, the first three free and the last two costing 1 HP. Purchases cannot take the last HP. Continue directly into the boss. No extra draw, heal or event.

## Basic Mode

Separate four-fight survival game. Phoenix has 25 HP, Smith 26. Same core Rebirth and Forge identities. Fresh weighted 52-card split, 26 per side, every fight. Spades trump, guaranteed opening trump Ace, four opening cards, four new cards per normal wave, cap ten. Three normal attacks. The fourth fight increases to six when player stock reaches ten or fewer. HP persists. No Journey rewards, enemy HP or discard cycling. From the second wave onward, empty player stock with at most five cards triggers Final Strike. Five cards face three attacks, otherwise floor(hand size / 2). Zero attacks clears immediately. Defend without abilities, take one HP per miss, survive to clear. No pickups. Basic persists preferences under cf-std, not a resumable run. Journey uses cosmic.journey.2. Legacy perks in basic.html are not selectable.

## Source guide

The ZIP contains src/basic.html for the original Basic game and the shared title and layout. src/build.cjs composes that with src/engine.js and src/split.js, the Journey UI, movement, HUD, paths, CSS and artwork. src/assets.json contains the active images and content. Avoid loading its base64 into a chat context. Read the reference lists below instead. src/tests.cjs uses scripted clears to exercise progression. src/duration.cjs is the separate damage experiment. No server is required to run the built HTML.

## Power Cards

- **Clean Sweep** (1×) After fully defending this wave, burn a non-trump up to J.
- **Low Trade** (2×) Burn a non-trump 2–5. Raise another of its suit by 3 this wave.
- **Last Word** (1×) Spend a matching-suit card to clear the last undefendable non-trump.
- **Second Wind** (1×) On a clean wave with more than one draw remaining, burn a non-trump 2–8. Block 1 next normal wave.
- **Top Cut** (1×) Burn a non-trump 2–8. Lower an ordinary attack by 2 this wave.
- **Suit Mark** (1×) After defending in the printed suit, burn a lower non-trump.
- **Trade Up** (1×) Raise a generated non-trump by 3 this wave when it opens a defence.
- **Third Time** (2×) Heal 1 on a clean wave after using your ability on three distinct turns.
- **Ghost Pattern** (1×) After using your ability, become a temporary card one lower in a different non-trump suit.
- **Early Read** (2×) Bottom a non-trump 2–9 for a stronger card from the top two.
- **Third Slot** (2×) After a generated defence, raise another suit by 2 to open a defence, otherwise the same suit by 1.
- **Chain Reaction** (2×) After using your ability, lower a non-trump attack by 1 or 2 this wave.
- **Encore** (1×) Once per run after a generated non-trump defence, create a temporary non-trump two lower.
- **Even Ground** (1×) Repaint a generated non-trump to another ordinary suit this wave.
- **Deck Split** (1×) Smith uses a non-trump up to 10 with the top stock rank for the first Forge. Phoenix borrows that rank for a non-trump Rebirth.
- **Cover Bonus** (1×) After a generated same-suit non-trump defence this wave, block 1 missed attack.
- **Pressure Swap** (1×) With an open trump attack, bottom a non-trump up to J to draw one.
- **Opposite Paint** (1×) Swap suits of two different held non-trumps this wave.
- **Trump Shift** (1×) Choose a new trump for both sides this encounter. Adds a separate 2 of the printed suit to future decks.
- **Crowned Opener** (1×) Raise a non-trump of this printed suit by 2 this wave.
- **False Moon** (1×) Bench a trump until turn end to repaint an enemy trump to an ordinary suit.
- **Horizon Fold** (1×) Bottom another non-trump. Swap ranks of a lower held non-trump and a higher same-suit attack this wave.
- **Orbit Relay** (1×) Spend a non-trump matching this non-trump’s rank to clear a lower non-trump.
- **Charged Reset** (1×) After two clean turns, exchange up to two non-trumps 2–9 before the next normal reveal.

## Shop tools

- **Counterweight** Swap the suits of a held and enemy non-trump to open a defence this wave.
- **Delay Clip** Prevent 1 damage on exactly two misses.
- **Tie Pin** Raise an ordinary non-trump by 2 to open a defence this wave.
- **Last Fuse** Bench an ordinary non-trump 2–8 to lower a same-suit attack by 2 this wave.
- **Opening Pass** Before the opening reveal, repaint a non-trump 2–9 to beat the first non-trump.

## Route events

### Attunement Scout

- **Tune a lens** Before the next reveal, choose an ordinary suit. Look at the next six stock cards and bottom a held non-trump 2–9 to take one stronger card or power of that suit.
- **Open the sealed lens** Before the next reveal, exchange a held non-trump 2–8 for the unseen top stock card. If it is lower than the card you gave up, raise it by two for the opening wave, up to Ace.

### Gravity Trade

- **Trade their weight** Once next fight, swap the numbers of two open non-trumps in different suits. Both keep their suits and still need defenders.
- **Pull something closer** Once, before defence, bottom a spare ordinary non-trump 2–7 to lower one open non-trump by three for that wave, minimum 2. It still needs a legal defender.

### Afterimage

- **Keep the second light** Once after a same-suit non-trump defence, raise a held ordinary non-trump in another suit by two this wave, up to Ace.
- **Hold the reflection** Once after a same-suit non-trump defence, create a temporary echo in the same suit two steps below the defender. There must be a free slot; the echo disappears at wave end and cannot fuel a path ability.

### Alarm Contract

- **Call them early** At 18 HP or more: the first wave adds one attack; the second has two fewer, minimum one.
- **Let the first patrol pass** At 13 HP or more: the first wave has one fewer attack, minimum one; the third has one extra.

### Quiet Orbit

- **Sit until the dust settles** Heal 2 at 18 HP or less, or 1 at 19–24 HP. No heal at 25 or more.
- **Pocket a moon splinter** No immediate heal. Once next fight, block one damage on a normal wave with exactly one miss.

### Mirror Kiln

- **Wake the mirror** Once after a Rebirth or forged card makes a same-suit non-trump defence, repaint another open ordinary attack to a different non-trump suit this wave. It still needs a defender.
- **Borrow from the reflection** Once after any natural same-suit non-trump defence, repaint one other held ordinary non-trump to the defender’s suit and drop it one step for the rest of the wave, minimum 2.

### Eclipse Bargain

- **Lend a small card** Once after a cover, bench a non-trump 2–8 until wave end to repaint an open enemy trump to that card’s ordinary suit. It still needs another defender.
- **Lend a trump** Once after a cover, bench a held trump until wave end. Choose any ordinary suit for one open enemy trump and lower its number by one, minimum 2. You still need another defender.

### Orbit Relay

- **Match the courier** Once after a natural same-suit non-trump defence, spend a second card with the same number or letter to clear a strictly lower open non-trump.
- **Take the long way** Once after a natural same-suit non-trump defence, lower another open non-trump of that same suit by two for the wave. You must still beat it normally.

### Twin Foundry

- **Open the twin mould** Once, sacrifice a non-trump 9–Q for two temporary non-trumps: one step lower in its suit, two lower in a different ordinary suit. Needs room; no path ability triggers.
- **Use the narrow mould** Once, sacrifice two held ordinary non-trumps of the same suit and adjacent numbers. Make one temporary card of that suit, two steps above the higher input, up to Ace. No path ability triggers.

### Rift Chart

- **Read the next four** Once, look at the next four stock cards. Bottom a spare ordinary non-trump 2–10 to exchange it for one of the four. No net draw.
- **Plot the first wave** Before the opener, reveal the first enemy attack. You may repaint one held non-trump 2–9 into its ordinary suit for wave one. No effect if that attack is trump.

### Suit Furnace

- **Borrow a little heat** Once, bottom a spare ordinary non-trump 2–9. Repaint your fresh non-trump Rebirth or Forge result to the fee’s suit and raise it by one this wave, up to Ace.
- **Run the furnace hot** Once, bench another low ordinary card until wave end. Raise a freshly generated non-trump of the same suit by three for this wave, up to Ace. It keeps its suit.

### Hull Padding

- **Brace the bulkhead** Boss next fight only: once on a normal wave with at least three misses, block one damage.
- **Seal a narrow crack** Boss next fight only: once on a normal wave with exactly one miss, block it if you legally covered a non-trump with its own suit this wave.

### All In

- **Make the small bet** If missing at least 1 HP, opt in. Your first resolved normal wave heals 1 if it’s a natural clean cover. A miss closes the bet with no penalty.
- **Put three on the table** If at 13 HP or more and missing at least 3, opt in. Your first resolved normal wave either heals 3 on a natural clean cover, or costs 2 extra HP if you miss.

## phoenix relics

- **Ash Echo** (P1) When your Phoenix covers an attack of its own suit, make a temporary card of that suit one step lower.
- **Solar Exile** (P3) When Rebirth makes a trump, swap its suit with an ordinary non-trump you hold for this wave. Both keep their number.
- **Funeral Match** (P5) If a non-trump Phoenix matches an open non-trump by number or letter, give it the attack’s suit and raise it one step.
- **Aurora Wake** (P6) After your Rebirth card covers, make a temporary card of any non-trump suit one step higher than the defeated attack (max A).
- **Ashen Truce** (P8) Spend a non-trump Rebirth card of 9 or higher to repaint an enemy trump of J or lower to your attuned non-trump suit. Still defend it.
- **Twin Comets** (P9) Split a non-trump Rebirth into two temporary non-trumps of different suits, one and two steps lower. Needs one empty slot.
- **Ember Plate** (P10) At wave end, spend an unused non-trump Phoenix of 8 or higher to prevent 1 damage from an unanswered attack in that suit.
- **Meteor Shower** (P11) Burn an extra non-trump 9 or higher of the Rebirth card’s suit that could help defend. Turn Rebirth into two temporary cards tailored to two open non-trumps.
- **Chromatic Scar** (P12) When a non-trump Rebirth card defends, repaint another open non-trump to any other non-trump suit.

## smith relics

- **Prismatic Inlay** (F1) Repaint a non-trump card you forge to any non-trump suit for this wave.
- **Twin Rivet** (F2) Repaint your non-trump Forge result to your attuned suit and make a lower temporary copy of that suit. Both lose their old-suit coverage.
- **Relay Cast** (F3) After a forged non-trump defends, make a temporary card of its number in a different non-trump suit.
- **Suit Stitch** (F6) After a forged card defends, repaint another held non-trump into any non-trump suit for the wave.
- **Coolant Seal** (F8) Start at 15 HP or less. On a clean wave with a same-suit non-trump forged defence, bottom a spare non-trump 9 or lower to heal 1.
- **Anvil Guard** (F9) After a same-suit non-trump forged defence, you can bottom a spare non-trump 9 or lower to block 1 damage on that wave.
- **Sovereign Die** (F10) After a legal forged defence, turn a held card of your chosen suit into a temporary trump of the same number. Bottom a different low non-trump as the fee.
- **Split Stamp** (F11) After forging a non-trump, swap the numbers of two open attacks of different suits. An enemy trump involved must be J or lower.
- **Star Metal** (F12) Bottom a spare non-trump 7 or lower in the forged card’s suit to turn the result into a trump two steps lower.
