# BOOK BLUEPRINT — *Red Interest*

> **Full spoilers.** This is the working plan for drafting. It tells the whole story, ending included.
>
> **Source of truth:** `story-bible/`. This blueprint condenses the bible for drafting. If the two ever disagree, the bible wins (check `story-bible/decisions-log.md`, then `story-bible/10-continuity-tracker.md`), and both get fixed in the same session.
>
> **Status:** Stage 1 output. Awaiting author approval. No manuscript prose until the approval box at the end is ticked.

---

## §1. Executive Concept

- **One-sentence premise:** A drunk sellsword hunts the sorcerer-banker who took his daughter as payment on an old family debt, then learns that his bloodline's rage is the interest on that debt, and that killing her will call in every loan the dying empire ever took from the thing beneath its treasury.

- **One-paragraph premise:** In YC 311 the Aumery empire is dying of plague, civil war and bad debt. Its treasury, the Counting House at Nine Wells, is really the broker for the Lender Below, an old thing in the deep under the capital that lends power and collects in lives. Odo Scarrow, 44, a fen-born berserker who drinks to forget the night he sold a town's postern gate for forty crowns, comes home to find his eleven-year-old daughter Wenna collected on a note his great-grandfather signed a hundred and one years ago, with a receipt stitched into her palm: *one part of four*. He sets out to kill Chief Factor Agathe Brune, the woman who holds the paper. But every debtor he kills defaults another note, every kill he makes in the red pays the Lender its interest, and the closer he comes to Brune the more he becomes the Lender's best collector. By the Close at midwinter, when the House's books must balance or the thing below forecloses on the capital, revenge and the end of the empire have become the same act. The only question left is who pays.

- **Back-cover positioning paragraph:**
  Odo Scarrow has spent twenty-eight years selling the thing in his blood. When he goes red he doesn't feel the blade, doesn't stop for mercy, and doesn't much want to. He drinks to drown what he did at Tallow Cross, and he has never told anyone what that was.
  Then the Counting House at Nine Wells takes his daughter. They leave her on the capital's steps without a mark on her and a receipt stitched into her palm: *one part of four*.
  Somebody signed something. Somebody is collecting.
  Across a dying empire of plague pits and warlords' banners, Odo hunts the woman who holds the paper. Every debtor he cuts down leaves a hole in her books, and his own red runs hotter with each one. The House means to collect. Odo means to make them pay. Under the capital, at the bottom of the wells, something older than both of them is keeping count.

- **Core promise to the reader:** The old pleasure of a hard man doing what he's good at, in a book that keeps a tally of what every blow costs, and presents the bill at the end.

- **Why this book should exist:** Sword and sorcery has always loved the berserker and rarely asked who profits from his rage. This book answers: someone does, and has been keeping the receipts. It turns the genre's oldest pleasure (a man with an axe and a grudge) into its own indictment without ever stopping being that pleasure. The magic is a credit system with no free spells, the villain is right about the arithmetic, and the hero's only currency at the end is the worst thing he ever did with a clear head.

- **What makes it different from comparable works:**
  - **Magic as debt.** Every power is a signed note with a grant, interest, collateral and principal. Nothing glows. Nobody casts. Things are owed and collected.
  - **The curse is not a gift.** The red never turns out to be secretly good. It turns out to have been someone else's collection tool.
  - **A lone wolf in fact.** Every ally has a planned exit (walks away, betrays him, dies, or survives to remember him). No love interest, no found family.
  - **A villain who is right.** Brune's sum is correct: one girl against a village against a city. She holds herself to her own rules and dies holding them.
  - **The ending pays with crimes, not virtue.** Odo isn't redeemed. The Lender weighs a life by what it took with a clear head, and the people of Tallow Cross buy the city without being asked.
  - **No sequel hook, no prophecy, no chosen one.** The last page shuts a door.

---

## §2. Target Length and Format

- **Target:** about **175,500 words**. Acceptable range **150,000-200,000** (author's rule).
- **Parts:** four, called **Movements**, of fourteen chapters each.
- **Chapters:** **56.**
- **Chapter-length philosophy (author's override for this book):** every chapter **at least 2,000 words, about 3,000 on average, never more than 4,000.** This overrides the default in `.ai/rules/book-length-and-pacing.md` (no minimum, no maximum) for *Red Interest* only; the override is logged in `MEMORY.md`, `story-bible/decisions-log.md` (A12) and `story-bible/09-style-guide.md`. Inside that range, length follows dramatic function: set pieces and turns run 3,500-4,000; travel, aftermath and quiet chapters run 2,500-3,000. The per-chapter targets in §6 are guides. The scene decides, within the floor and ceiling.
  - Short chapter? Add a real beat (aftermath, the road, a conversation that changes something), never padding.
  - Long chapter? Split at a turn and give the new chapter its own hook (and log the deviation; see §12).
  - Chapters over ~3,000 words usually hold two or three scenes, separated by a centered `* * *`.
- **Format recommendation:** ebook first, plus a print paperback. (Hardcover is optional and the author's call; the page count supports it.)
- **Production note:** EPUB and PDF are generated by `scripts/build.sh` (pandoc) from `manuscript/manifest.md`. See the README section "Producing your book file."

| Movement | Chapters | Days | Target words |
|---|---|---|---|
| I · The Receipt | 1-14 | 1-12 | ~42,000 |
| II · The Saint and the Hound | 15-28 | 13-31 | ~43,500 |
| III · Interest | 29-42 | 32-56 | ~45,000 |
| IV · The Close | 43-56 | 57-81 | ~45,000 |
| **Total** | **56** | **1-81** | **~175,500** (average ~3,130) |

---

## §3. Reader Experience Design

- **First 10 pages (ch 1):** A fight that lands like a fist in a dark room, and then the floor drops out. The reader enjoys Odo killing reivers at the sluice, hears him laugh, watches him raise the axe over a terrified boy and pass him by, and ends on the boy's question: "Why were you laughing?" Feeling: thrill, then unease at having enjoyed it. The reader should know within ten pages that this man is dangerous to everyone near him, including the reader's sympathy.

- **By 25% (end of ch 14, Day 12):** The reader understands the machine:
  - The curse is a House **note** signed by Hobb Scarrow in YC 210. The mere-wife story was a lie.
  - The note is held by **Agathe Brune** at Nine Wells and falls due at **the Close** (Day 73).
  - Four parts of Hobb's blood: Wenna and Hild are collected; **Odo and Ebbe** are parts three and four.
  - Collection happens **only at a door, only at the turn of the light, with a writ read aloud**.
  - **Cold water** breaks the red.
  - Odo is hiding something about **Tallow Cross**, and drinks over it.
  - He has seen Corl, the Moot Steps and the dead-rowed galley, and is heading for the hound (Doucette) because he can't reach Brune.

- **Midpoint turn (ch 27-28, Days 30-31):** Brune's letter: *Let the father run. Every red day he runs pays the Scarrow interest and the House's arrears.* The red was never a curse done *to* Odo; it is the Lender's collection, and his revenge has been its best harvest. Brune has been letting him run. Then a Dun wearing a dead girl's body walks Sarrette to a well. Odo chooses to keep going anyway, and shifts from reacting to hunting: through Cazal to Brune. The reader's pleasure in the violence curdles here and never quite comes back clean.

- **What the final 20% must deliver (ch 45-56):**
  - The Black Ledger page: *Tallow Cross: 294, by sale.* Odo sees his weight in a clerk's hand.
  - Brune face to face under truce, honest and unbending.
  - The dry week, with Odo's plan withheld from the reader (charcoal sums scraped off the wall).
  - The Close: Brune killed **sober** with her own receipt spike; Cazal killed **red, by choice**; foreclosure; the Lender speaking through Brune's corpse.
  - An offer the reader believes he might take: the red forever, and Wenna's walking body.
  - His refusal, which is not goodness but payment: he signs, tenders himself, and is weighed. *Paid in full.* He goes down the well.
  - A coda from a survivor who can't find his body, and four quiet words of news: the eels are running.

- **What the reader should remember after finishing:**
  - That the people of Tallow Cross bought the city, without being asked.
  - Brune's last words: "You will be short." (He wasn't.)
  - Rook lighting the Tally Stick fire with the Scarrow Note, not knowing what it is.
  - A man who loved the thing destroying him, and turned it down.

---

## §4. Macro Structure

### Parts

| Movement | Title | Thematic purpose |
|---|---|---|
| **I** (1-14) | **The Receipt** | *What is owed* comes due. A man who has paid for nothing learns there's a bill, who wrote it, and who holds it. Home, the family he failed, the first two collections. Ends with the capital in sight. |
| **II** (15-28) | **The Saint and the Hound** | *Appetite*. Revenge through the hound's mother. The red worsens, the army shows how the House sits in every war, Tallow Cross is walked again, and Lees shows what killing a debtor costs other people. Ends on the midpoint truth: the revenge has been feeding the thing. |
| **III** (29-42) | **Interest** | *What fathers hand down*. Ebbe learns where his life's money came from. Battle, betrayal, capture, the boy's bargain, and the low point: Odo kills Ebbe in a red he chose not to resist. Despair, a talking head, the road into the dying city. Ends with nowhere the red can't reach. |
| **IV** (43-56) | **The Close** | All three themes paid together. The rules of the ending (Full Payment, Weight) are learned, the Ledger is read, the target is met face to face, the dry week, the Close, the offer, the payment. Coda from a survivor. |

### Major turning points (Seven Point Structure, built backward from the resolution)

| Beat | Ch | Day | Position | What happens |
|---|---|---|---|---|
| Hook | 1-3 | 1-3 | 0-5% | A man who has paid for nothing: red on the Lode, a paid woman, a message from home. |
| Plot turn 1 | 4 | 4 | 7% | Opens Wenna's grave, cuts out the receipt, chooses revenge. |
| Pinch 1 | 11 | 8 | 20% | Hild collected at the Sump at Harl, twenty yards ahead of him. |
| Midpoint | 27-28 | 30-31 | 48-50% | Brune's letter; the red is the Lender's collection; Sarrette's Dun; Odo hunts on anyway. |
| Pinch 2 | 37 | 47 | 66% | At Ashby Fold he lets the red come, and kills Ebbe. |
| Plot turn 2 | 43-45 | 57-61 | 77-80% | Perrin gives him Full Payment and Weight; the Ledger shows his weight. |
| Resolution | 53-55 | 73-74 | 95-98% | The Close: Brune, Cazal, foreclosure, the offer, payment in full. |
| Coda | 56 | 74, 81 | 100% | Rook's morning; Lieven's news. |

### Escalation path

Four ladders climb together. A drafting agent should be able to point to the rung each chapter stands on.

1. **The Lender wakes** (visible in the world):
   - **Stirring** (ch 1-23): wells near the House run warm; defaults kill quietly far off.
   - **Waking** (ch 24-36): after Lees, wells breathe warm across the Hollow Shires; ordinary wells become doors; the first Dun (ch 28).
   - **Rising** (ch 37-52): Wellbreath in Corl's streets, quiet deaths nightly, Duns at corners, debtors' black nosebleeds.
   - **Foreclosure** (ch 54): every well in Corl breathes out; about nine thousand die quiet before the note is paid.
2. **The red worsens** (episodes #1-#8; full track in `story-bible/04-the-bloodline-curse.md`):
   - The trigger drops: own wound (ch 1) → a dun on old scars (6) → a graze (15) → a stranger's blood, held off (18) → someone else's blood (26) → blood not on him (32) → doesn't resist (37) → a bitten lip (42, near-red) → a paper cut (46) → by choice (54).
   - Control shrinks and duration grows: three minutes, picks targets → under a minute → six minutes and the first blackout → ten → fifteen → total blackout.
3. **Odo's sober weight grows** (the Rule of Weight, which pays at the end): the reiver at the sluice (8), Ostler's men at the inn (9), Notary Lisle by hand (11), Isaure and the eleven hundred (24), Brune (54). Tallow Cross (294, by sale) underlies all of it.
4. **Battle scale ladder:** fight at the sluice (1) → night raid on a house (6) → inn fight (9) → barge fight (15) → night skirmish (18) → raid on Lees (23) → ambush (26) → pitched battle at Kettle Ford (32-33) → massacre at the wagon camp (37) → archive fight (46) → the Undercroft (54).

### Emotional arc

| Stretch | What the reader feels |
|---|---|
| Ch 1-5 | Thrill, then unease; grief arrives flat and lands hard at the grave. |
| Ch 6-14 | Pursuit, dread, the first collection; a mystery opening into a system. |
| Ch 15-21 | Revulsion (Piet), wretchedness (dry), the past walking toward him (Tallow Cross). |
| Ch 22-26 | Moral vertigo: a saint's kindness, the sober killing, three hundred smiling dead, the red laughing over corpses. |
| Ch 27-28 | The floor drops: his revenge is the thing's harvest. Then cold resolve. |
| Ch 29-36 | Rot and betrayal: shame exposed to Ebbe, battle, abandonment, the boy's bargain, the truest talk in the book. |
| Ch 37-38 | The worst thing. Then despair with no exit. |
| Ch 39-42 | Black comedy (the head), descent into a dying city, the red reaching even sex. |
| Ch 43-50 | A strange quiet: a boy-emperor's kindness, the Ledger's verdict, the enemy's honesty, sobriety, a refused purse. Suspense about a withheld plan. |
| Ch 51-55 | Mounting dread, then catharsis that doesn't comfort: revenge taken, a city dying, temptation, payment. |
| Ch 56 | Aftermath. Exhaustion. A cup drunk for the dead. A shut door. |

### External plot arc

Wenna is collected → Odo comes home → the House comes for the rest of the line, takes Hild → pursuit, Hild collected at Harl → the rules learned, the target named → upriver past Corl → the barge disaster → mercenary service toward Lees → Tallow Cross revisited → the raid on Lees, Isaure killed, eleven hundred dead → the ambush, Tegen leaves → Brune's letter, Sarrette taken → Ebbe learns about the gate → Kettle Ford, betrayal, capture → Ebbe gives himself up → Quarrie's wagon → Ashby Fold, Ebbe killed → Quarrie's head, the road to Corl, under the dead → the dying city → Perrin's rules → the cisterns, the Ledger, the archive fire, Quarrie freed → parley with Brune → dry week, Vos's refused purse, Perrin's beer → Cazal enters, Duns, Perrin dies → the Close → foreclosure, the offer, payment in full → coda.

### Internal transformation arc (Tragic Story Circle, bent at the end)

| Step | Ch | Odo |
|---|---|---|
| The character as he is | 1-3 | Drunk, violent, hiding. Believes the red is a fen curse done *to* him and Tallow Cross wasn't really him. |
| Anticipation | 4-14 | Revenge gives him a direction for the first time in nine years. |
| The dream | 15-24 | It goes his way, in blood: the hound's mother dies by his hand and the hound with her. |
| Frustration | 25-36 | The letter; Sarrette taken; Ebbe learns the truth; betrayal; chains. |
| The nightmare | 37-42 | He chooses the red and kills Ebbe. He can't even die. The red reaches everything. |
| Destruction (bent) | 43-55 | Chosen, and it does something: he takes the truth (what he did with a clear head is his, and heavy) and spends it. |

**The lie he lives:** the red is something done to him; the worst of him is the curse.
**The truth:** the red was never his. What he did with a clear head (the gate, Isaure, Brune) is his entirely.
**End state:** he accepts the truth, and it doesn't save him. It makes him heavy enough to pay.

### Ending design

1. **Ch 52:** Odo climbs all **forty-one** Moot Steps (he has never let a count reach forty), gives up his weapons, keeps his paper.
2. **Ch 53:** Everyone in one room. Cazal begins to sign the First Note's assumption.
3. **Ch 54:** He hands Brune the note and kills her **sober** with her receipt spike ("You will be short."). Cuts his own palm, goes **red by choice**, kills Cazal (whose grant covers nothing held in a hand) and the Tellers. The First Note has no debtor at the Close and **defaults**. Foreclosure starts. The Lender stops his red with a word on the Ledger (*Hold*) and sits Brune's corpse up.
4. **Ch 55:** The offer: be the First Note's debtor, the interest the red forever, and Wenna walking and obedient. He wants it; the scene holds long enough to hurt. He signs in blood (breaking the oath he swore at 16), then tenders **payment in full**: himself. It weighs him (the red isn't counted; Tallow Cross, Isaure and the eleven hundred, Lisle, Brune are). Enough. *Tendered. Weighed. Received. Paid in full.* Every door shuts. He goes down the well with Wenna's receipt in his fist.
5. **Ch 56:** Saul Rook's POV: nine thousand smiling dead, the cracked dry wells, the First Note with a new name in brown and red, the Scarrow Note burned to light a fire. Day 81: Lieven's news (Frith Crane hanged; Fulmere fine; the eels running). A cup of fen-fire for the fen man. The book ends.

**What the ending must not become:** a redemption, a cure, a love story, a victory for the empire, a hint of return. The world is not saved; only the Lender's doors are shut.

### The rules the plot runs on (quick reference for drafting)

Full detail in `story-bible/03-sorcery-and-pacts.md` and `story-bible/04-the-bloodline-curse.md`.

- **A note** has a grant, interest, collateral and principal. Signed in the debtor's blood, brokered by the House.
- **Collection of principal** happens only **at a door** (a well, a Sump, a dry shaft), only **at the turn of the light** (dusk or dawn), with a notary reading the writ. The collected lean forward, smile, fold up, and a receipt floats up.
- **Default:** if a debtor dies anywhere but a door, or a note is destroyed, the note defaults and its **collateral dies quiet**, smiling, within the hour.
- **The red:** the Scarrow Note's interest, paid in killing. Red eyes for days after. **Cold water breaks it.** **Stillness** can hold it off before it takes hold (ch 18, and once more as a near-thing). **Blackouts are ordinary unconsciousness**, never memory magic.
- **Rule of Weight:** the Lender weighs a life by what it took **by its own will**, with a clear head. Red kills are interest, paid as spilt, and **don't count**.
- **Rule of Full Payment:** a debtor may always pay in full at a door, and the Lender must accept.
- **The First Note** (Thibaut Aumery, YC 1) is the Lender's charter in the empire. Every door hangs on it. Close it and every door shuts.
- **Duns:** collected bodies the Lender moves to fetch debtors. They don't bleed. Taking off the hand that holds the receipt stops one (ch 51).
- **The Lender** never speaks aloud. It writes in brown ink near doors, speaks through Duns and (at the end) through Brune's corpse, in ledger phrases with no contractions.
- **Forbidden by the author:** song or sound magic, memory magic, prophecy, chosen ones, free or flashy magic, a cure, love saving anyone.

---

## §5. Character System

Arcs are **Open** (the author designed this collaboratively). Pronunciations are in `story-bible/11-glossary-and-naming.md`.

### Odo Scarrow (OH-doh SKARE-oh) · 44 · protagonist, POV ch 1-55
- **Role:** fen berserker, sellsword, father of the collected girl.
- **Conscious want:** kill Agathe Brune and everyone who had a hand in taking Wenna.
- **Unconscious need:** stop running from Tallow Cross: own it and let it be weighed.
- **Wound / ghost:** YC 302, Tallow Cross. Unpaid for eleven months, flogged that summer, he sold the postern key to Cazal's quartermaster Bastien Roque for forty crowns, stone sober. 294 died. The money raised Wenna. He has never told anyone.
- **Fatal flaw that is also his strength:** appetite (for the red, the drink, the fight) and the refusal to look at himself. It makes him the most dangerous man on any field, and it is exactly what the Lender harvests.
- **Arc:** a drunk who has paid for nothing → a sober man who pays for a city with the worst thing he ever did. Not redeemed, not forgiven. Spent.
- **Lines:** (1) no Scarrow bargains with any power (sworn at 16; **broken in ch 55**); (2) he won't kill a man for telling the truth about him (holds, Prest); (3) he won't kill a child by his own will (holds, and it's worthless).
- **Voice:** few words, unfinished sentences, answers a different question. Fen words when drunk or angry (*mere, drove, staithe, nowt, summat*). Talks about killing as work ("I'll do him." "That's paid."). Never says *sorry* ("aye, well"), *I love you*, or *Tallow Cross* ("the Cross"). Gets polite when lying; breathes through his nose before violence.
- **What he notices:** weapons, exits, drink, blood, money, water. Not clothes or architecture.
- **Tells and habits:** back to the wall; turns a groat (Crown side, Weigher side); never lets a count reach forty; rubs his finger stumps; sharpens the axe when afraid; pats his shirt for the receipt; holds a cup like his father did.

### Agathe Brune (ah-GAHT BROON) · 61 · revenge target
- **Role:** Chief Factor of the Counting House; the Lender's chief human servant.
- **Want:** the books to balance at the Close; a city still standing next spring.
- **Need:** to see a face again (her pact took faces; she has forgotten her son's).
- **Wound:** YC 299 she signed her own son Lucien's writ, walked him to the Wells and read it aloud. She decided it didn't matter how she felt.
- **Flaw / strength:** she does the sum and obeys it. It has held the Lender down for thirty years, and it let her take an eleven-year-old.
- **Arc:** flat. Holds her truth to the end; dies holding it. Her corpse becomes the Lender's mouth.
- **Voice:** formal Corlish, no contractions, clerk's words (*tender, assume, arrears, surety*). Courteous to the point of insult. Never jokes, never says sorry ("That was regrettable."). Turns her head to read the figures above people, not their faces.

### The Lender Below · the true antagonist
- **What it is:** obligation with an appetite, older than gods, under the bend of the Ambry. Wants to be owed and to collect; above all, to foreclose.
- **How it thinks:** exactly, patiently, without cruelty or malice. It never lies. Its offers are true, which is the horror.
- **How it speaks:** never aloud. Brown ink in a clerk's hand; Duns; Brune's corpse. Ledger phrases, no contractions, no emotion: "You are weighed. You are heavy." "She would walk. She would obey."
- **Weakness:** needs doors; must accept full payment; bound by its own terms; the First Note is its charter.
- **End:** not destroyed. Shut out.

### Ebbe Tey (EB-uh TAY) · 15 · nephew, the fourth generation
- **Want:** first to get his mother back and be like his uncle; after Lees, not to become him; after Prest, to save Fulmere and end the red in himself.
- **Need:** a father who tells him the truth.
- **Wound:** clubbed trying to stop Wenna's abductors; watches his mother collected.
- **Flaw / strength:** loyalty that turns into judgment. It makes him brave and it makes him sell his uncle.
- **Arc:** hero-worship → first kill (ch 9) → first red, worse than Odo's (ch 24) → the truth about the gate (ch 30) → gives himself up to save Fulmere (ch 35) → killed by Odo's axe in a shared red (ch 37). Part spoiled.
- **Voice:** fen speech with a boy's bravado that cracks; too many questions. Later very quiet, like his mother: "Is that what you are? Is that what I'll be?"

### Hild Tey (HILD TAY) · 39 · sister
- **Want:** Wenna buried properly, Ebbe kept out of it, Odo gone before the House returns.
- **Wound:** watched her father hang; swore the red would never rise in her.
- **Secret:** knew where the forty crowns came from and never asked. "Don't tell me where it came from."
- **Arc:** door with a fowling spear (ch 3) → taken (6) → collected at Harl (11). Receipt: *two parts of four*.
- **Voice:** fen, very few words, flat as the land. "You're late. You're always late, Odo."

### Hugon Sarrette (HYOO-gon sa-RET) · 58 · ex-notary
- **Want:** to die anywhere but down a well, and to make the House lose something first.
- **Wound:** YC 305 he altered the Ledger to save his brother; eleven died at Wethercote.
- **Flaw / strength:** spite and drink. It makes him useful and doomed.
- **Arc:** under the table (ch 9) → the rules of the House (10, 12) → reads Brune's letter (27) → walked to a well by a Dun (28), making a House joke.
- **Voice:** educated Corlish, mordant, corrects Odo's grammar, quotes maxims ("Paid in full is the only door out."). Never drinks water.

### Tegen Bryok (TEG-en BRY-ok) · 31 · Kennick crossbowwoman
- **Want:** silver for her valley; not to serve beside a madder.
- **Wound:** came through the Tallow Cross postern with Cazal's first wave at 22.
- **Arc:** mocks him at Wethercote (16) → teaches Ebbe the bow (17) → learns the truth from Prest (21) → nearly killed in his red, survives by going still (26) → walks away: "Ask him who opened the postern at Tallow Cross."
- **Voice:** blunt Kennick, mocking, warm underneath. Calls her crossbow "Auntie."

### Doucette Vasse (doo-SET VASS) · 34, looks 50 · the hound
- **Want:** to keep her mother's note in good standing and her mother out of the Wells.
- **Pact:** tastes a note's ink to feel its debtor; **duns** debtors at sight (old wounds split), a month of life a dun.
- **Arc:** takes Wenna (offstage), takes Hild (6), oversees Harl (11), cornered at Lees (23), forced to watch her mother die, then **collected as collateral** in the same moment (24). Odo never gets to kill her.
- **Voice:** clipped, sardonic. Never says a debtor's name: "the part," "the note." "Hold still. It's only interest."

### Mother Isaure Vasse (ee-ZOR VASS) · 66 · the Grey Saint of Lees
- **Want:** to keep curing. She has done the sum: a cure now and a quiet death later beats the Grey now.
- **Pact:** cures the Grey by touch; collateral **everyone she cures**, and her daughter.
- **Arc:** knows Odo by touch and lets him go (22); tells him exactly what killing her will do (24); killed by him sober.
- **Voice:** warm, slow, country Corlish. "my duck." "Kill me and they all go down, my duck."

### Aubert Cazal (oh-BAIR kah-ZAHL) · 48, looks 65 · warlord, would-be emperor
- **Want:** the crown, by assuming the First Note; he has done the sum on his sons' years.
- **Pact:** no missile can strike him; collateral the people of Morel.
- **Connection:** he bought the gate. He knows.
- **Arc:** rides Kettle Ford untouched (32-33) → mocks Odo in chains (34) → enters Corl as Protector (51) → begins to sign (53) → killed by Odo's hands and a blade in the red (54). Morel dies that night.
- **Voice:** dry, educated, amused. "the gate-man," "Sergeant." "Forty crowns. I'd have paid sixty, Sergeant."

### Rainald Quarrie (RAY-nald KWOR-ee) · 57 · the Bailiff
- **Want:** the House to stand; after ch 37, to die.
- **Pact:** surety: he can't die while his note stands; every wound is added to his debt, and he feels all of them.
- **Arc:** takes custody (35) → the wagon (36) → hacked apart, head keeps talking (37) → carried in a sack as guide and explainer (38-46) → keeps his bargain on the road (39) → freed when Odo burns his note (46). His sister's household dies that night; he knew.
- **Voice:** slow, legal, formal; gallows wit that gets blacker as a head. Calls Odo "cully." "Mind the steps. I've only got the one ear that works."

### Margravine Sibille Ancrel (si-BEEL ANK-rel) · 45 · warlord, employer
- **Want:** an independent Wardmarch; Cazal kept off the throne (until a better deal appears).
- **Arc:** hires the Butcher (19-20) → gives him Lees (20-24) → sends him to the front at Kettle Ford (29, 31) → holds back her horse and sells him to the House for the Wardmarch (33). Offstage after.
- **Voice:** plain, devout, cold. "I don't deal with sorcerers, Master Scarrow. I deal with the Almonry. It's chartered."

### Aldo Prest (AL-doh PREST) · 47 · witness
- **Want:** for someone to say it out loud.
- **Arc:** "I saw you with Roque at the wall." (21) → tells Ebbe everything while Odo listens (30). Survives with his 294 names.
- **Voice:** quiet, exact, almost gentle. "Forty crowns. I worked it out. That's about three groats a head."

### Saul Rook (SAWL ROOK) · 52 · the Knacker of Corl, coda POV
- **Want:** money, his trade, to be left alone; a professional's curiosity about the collected dead his pact can't find.
- **Pact:** with the Ragwife: knows where every body lies within a day's walk; may never bury anyone; will one day lie down in a field and be hers.
- **Arc:** smuggles Odo in under the dead (39-40) → room at the Tally Stick (41) → the cisterns and archive, throws Odo into the water (44-46) → sits with him through the dry week (48) → POV of the coda (56).
- **Voice:** cheerful Corl cant, macabre jokes, "cully." "Dead's dead, cully. I just do the carrying."

### Perrin Aumery (PEH-rin OH-muh-ree) · 20, body of 70 · the Grey Emperor
- **Want:** to die before he pays another year, and for the House to lose.
- **Gift:** the First Note's terms, the Rule of Full Payment, the Rule of Weight.
- **Arc:** sends for Odo (43) → his first beer (50) → dies in his sleep the night before the Close (51).
- **Voice:** an old man's rasp with a boy's vocabulary. "If you ever find a man heavy enough, Master Scarrow, he could pay the whole thing."

### Lieven Hellinck (LEE-ven HEL-ink) · 50 · barge-master
- **Want:** profit, and his nephew Piet taught the trade.
- **Arc:** pays Odo off without touching his fingers (1) → takes him upriver on terms (13-14) → Piet dies under Odo's axe (15) → puts him ashore and walks away (16) → brings the last news of the book (56).
- **Voice:** brisk, cheerful, money-minded Strandish. "Salt keeps, Scarrow. So do I. Off my boat."

### Wenna Scarrow · 11 · the collected daughter
Never alive on the page. Present as a body (ch 4), a receipt in Odo's shirt (throughout), a memory (blood on her teeth at nine), a name on a step, and the Lender's last offer. Nobody jokes about her.

### Relationship map

```
                         THE LENDER BELOW
                               │ (notes)
        ┌──────────────────────┼─────────────────────────────┐
   First Note             Scarrow Note                   other notes
   Perrin → (Cazal)       Wenna · Hild · Ebbe · ODO      Brune · Quarrie · Doucette ·
        │                       │                        Isaure · Sarrette · Tellers · Bett
        │                       │
   AGATHE BRUNE (holds every note; uses Odo; target)
        │  hound ── Doucette ── daughter of ── Isaure (collateral: 1,100 cured + Doucette)
        │  bailiff ─ Quarrie ── later Odo's guide, a head in a sack
        │  emperor-to-be ─ Cazal ── bought the gate from ── ODO
        │
   ODO ── sister ── Hild ── son ── Ebbe (mirror; betrays; killed by Odo)
    │ ── daughter ── Wenna (raised on the gate money)
    │ ── employer ── Lieven (Piet killed) ── walks away
    │ ── employer ── Margravine (betrays to the House)
    │ ── comrade ── Tegen (came through the postern; walks away)
    │ ── guide ── Sarrette (taken by a Dun)
    │ ── witness ── Prest (294 names; spared)
    │ ── last ally ── Rook (survives; coda)
    └── the key ── Perrin (dies spent)
```

### Character hierarchy notes (who owns which scenes)

- **Tier 1 (principal):** **Odo.** Every scene but ch 56 is his. Nobody else's thoughts appear; others are opaque until they leave.
- **Tier 2 (major, owning stretches):** Ebbe (3-37), Sarrette (9-28), Brune (by letter 27; in person 47, 53-55), Quarrie (35-46), Rook (39-56; owns 56).
- **Tier 3 (set-piece figures, own one confrontation each):** Hild (3-11), Doucette (6, 11, 22-24), Isaure (22-24), Tegen (16-26), the Margravine (20, 29, 31), Cazal (32-34, 53-54), Prest (21, 30), Perrin (43, 50), Lieven (1, 13-16, 56), Joris Vos (49).
- **Tier 4 (background with one memorable detail):** Piet, Edda Sallis, Cobb Fenby and Tibb, Gyth Pymm, Frith Crane, Mother Gedge, Garm Ostler, Notary Lisle, Cass Dyer, Griet Doorn, Nell Tanner, Bett Hollis, the grey-nailed girl, Chamberlain Thorel, Archprelate Foss. They get a want, a voice and one detail, never an arc. **Bett is never a sex scene and never a relationship.**
- **Oxygen rule:** when Odo's in a room with talkers (Sarrette, Quarrie, Rook, Brune), they talk and he grunts; the scene still belongs to his choice.

---

## §6. Chapter-by-Chapter Plan

**How to read each entry.** Day · place · target words · scale. Then: **Purpose** (what the chapter does for the book); **Entry → exit** (the state change the chapter must complete); **Beats** (the scenes, in order); **Continuity** (objects, wounds, money, knowledge to carry); **Dual surface** (what reads one way now and another later, cross-referenced to §8; "none" where there is none); **Risk** (what could make the chapter fail, and the fix). **Red** and **Sex** flags are called out inside the beats. Every chapter ends on its hook, quoted or described in the last beat. Fuller beat notes per chapter are in `story-bible/08-plot/SPOILERS-chapter-outline.md`.

**Scale key:** *set piece* (a major fight or collection; 3,500-4,000) · *turn* (a revelation or decision; 3,000-3,500) · *passage* (travel, aftermath, quiet; 2,500-3,000).

### Movement I · The Receipt (ch 1-14, Days 1-12)
*Part divider: `manuscript/chapters/part-1.md` → `## Part One — The Receipt`*

- **Ch 1 — "The Lode."** Day 1 · Gedge's Staithe, the Lode · ~3,500 · set piece.
  - **Purpose:** Open with the book's promise and its cost in one fight: the pleasure of Odo's violence and the terror of being near it.
  - **Entry → exit:** a hungover hired guard nobody's afraid of yet → a man Lieven's crew has seen laughing in the red, paid and dismissed.
  - **Beats:** reivers hit the salt barges as they slow at the sluice; a spear in Odo's right thigh; **Red #1** (about three minutes; he picks targets for the first minute, steps around Lieven); seven dead; the axe raised over Piet, who goes rigid, and Odo passes him by; shaking and vomiting in the reeds; Lieven counts three crowns into his hand without touching his fingers. **Hook:** Piet, white to the lips: "Why were you laughing?"
  - **Continuity:** spear wound right thigh (festers to Day 4); red eyes for days; 3 crowns from Lieven; Piet (14) is Lieven's nephew; the seven dead include Frith Crane's brother. Gear: long axe, gully knife, jack, kettle hat, flask.
  - **Dual surface:** the Lender's "coin-weight drop" in his chest with each red death reads as a quirk of the curse; it is interest being paid (§8 #4).
  - **Risk:** a generic fight opener. Fix: fixed landmarks (sluice gate, barge, reeds), the laugh heard from outside, the specific near-miss with Piet, and an aftermath as long as the fight.

- **Ch 2 — "The Pike's Head."** Day 1 night to Day 2 morning · the Pike's Head alehouse · ~2,500 · passage.
  - **Purpose:** Establish appetite: drink, women and the red as one hunger that fills nothing. Deliver the news.
  - **Entry → exit:** a red-eyed man the room fears → a man who has slept fourteen hours and learned his daughter is dead.
  - **Beats:** the room goes quiet; fen-fire until his hands stop; **Sex: Edda Sallis** (fen widow; sees blood under his nails and doubles her price; quick, rough, paid; counts the groats before his boots are on; not afraid of him, which is why he chose her); fourteen hours' sleep; a carter with Hild's message, written by the Hennet assayer's clerk. **Hook:** *Wenna's dead. Posted at Corl. Come home.*
  - **Continuity:** balance after the night: 3 crowns 14 groats. He hasn't been home in fourteen months.
  - **Dual surface:** none.
  - **Risk:** the sex scene reading as reward or romance. Fix: transactional, short, her business going on, nothing tender, nothing that fills him.

- **Ch 3 — "Fen-fire."** Days 2-3 · the droves to Fulmere · ~2,500 · passage.
  - **Purpose:** Show the drinking's purpose (Tallow Cross, unnamed) and bring him to the door he's failed.
  - **Entry → exit:** a drunk on the road → home, at a door that doesn't open for him at once.
  - **Beats:** a day and a half on the droves with a flask and a festering thigh; a drove-side alehouse: the groat turned (Crown side, Weigher side), the count he won't let reach forty, a glance at "the Cross"; Fulmere after dark on Day 3; Hild with a fowling spear, slow to lower it. **Hook:** Ebbe behind her, eye yellow with an old bruise: "Are you going to kill them, Uncle?"
  - **Continuity:** thigh worsening; the coin habit; Ebbe's bruise from trying to stop Wenna's abductors.
  - **Dual surface:** counting to forty (§8 #7).
  - **Risk:** a travel montage. Fix: one alehouse scene that comes near the gate and turns away, and the door.

- **Ch 4 — "One Part of Four."** Day 4, dawn · Fulmere · ~3,500 · turn (Plot turn 1).
  - **Purpose:** The inciting wound made physical, and the choice of revenge.
  - **Entry → exit:** a man who came home late → a man with a receipt in his shirt and a reason to live that is a reason to kill.
  - **Beats:** Hild tells it in a few flat words (the writ, the grey-gloved woman, Wenna taken at night, Ebbe clubbed, the posting, six crowns and the boat and loom sold to bring her home, buried two days ago); "you're always late"; Odo opens the peat grave at dawn; Wenna unmarked, faintly smiling, not her own smile; he cuts the receipt from her palm with his father's gully knife: *Received of the Scarrow Note, one part of four*; reburies her. **Hook:** Hild, washing peat off his hands: "She asked for all Hobb's blood, Odo. That's you. That's my boy."
  - **Continuity:** the receipt goes in his shirt and stays there until ch 55. Wenna collected Day -12, posted Day -11, buried Day 2.
  - **Dual surface:** "one part of four" reads as a cruel bureaucratic mark; it is a count of Hobb's line (§8 #1, #11). "You're always late" (§8 #3).
  - **Risk:** wallowing in the body. Fix: one undiluted beat on her face, then action and Hild's flatness carry it.

- **Ch 5 — "Fulmere."** Day 4, day to dusk · Fulmere · ~3,000 · passage.
  - **Purpose:** Make the 240 people of Fulmere real, because they are the price of everything later; seed the money and the family lie.
  - **Entry → exit:** a mourner at home → an unwanted man whose village wants him gone, with lights on the drove.
  - **Beats:** reeve Cobb Fenby and four eel-men at Hild's door: the House will come back, go; Gyth Pymm spits on the Scarrow step (Ned drew the Drowning Lot this autumn; a Scarrow once refused it); Odo drinks on the staithe watching Tibb set eel-traps; Hild cleans and burns his thigh while they fight about money ("Don't tell me where it came from"); Odo tells Ebbe the family story of the mere-wife; at dusk he stands at the mere and something watches back. **Hook:** after dark, eight or nine riders on the drove and a woman calling Hild's name like a clerk calling a list.
  - **Continuity:** thigh cleaned (Day 4). Fulmere ~240 people. The mere-wife takes one drowning a year (real, separate from the Lender).
  - **Dual surface:** "Don't tell me where it came from" (§8 #3); the mere-wife story (§8 #1); the faces of Fulmere (§8 #14).
  - **Risk:** a village-tour info dump. Fix: every villager arrives with a demand or a grievance; Tibb is one image, not a scene.

- **Ch 6 — "Writ of Collection."** Day 4, night · Fulmere · ~3,500 · set piece.
  - **Purpose:** Sorcery done to his body; the rule of cold water; the second loss.
  - **Entry → exit:** Hild and Ebbe at his side → Hild taken, Odo half-drowned, Ebbe the only one left.
  - **Beats:** Doucette Vasse and eight hirelings under Garm Ostler with a writ for Hild, Ebbe and Odo; the village bars its doors; fight in the dark around the house; Vasse **duns** him at fifty yards (old scars split, the bolt-pit in his left thigh pours); **Red #2** comes before she expects; two dead in seconds; a punt pole knocks him into the dyke; black cold water breaks it; something brushes his legs and lets go; Ebbe drags him out; Hild is gone. **Hook:** Ebbe, soaked, pointing west: "They took her on the Harl drove. She didn't scream. She just went."
  - **Continuity:** reopened scars bleed two days (Ebbe binds them). Of Ostler's eight: two dead here. Cold-water rule shown, not explained.
  - **Dual surface:** the thing in the dyke is the mere-wife's (or the fen's), never named; not the Lender.
  - **Risk:** confusion in a dark fight. Fix: house, dyke and drove as landmarks; Odo always knows where Hild is until he doesn't.

- **Ch 7 — "The Droves."** Day 5 · the Mardle droves · ~2,500 · passage.
  - **Purpose:** Pair Odo and Ebbe; first sign of the red in the boy.
  - **Entry → exit:** an uncle and a nephew who barely know each other → a pair, and Odo afraid of what he's seen in the boy.
  - **Beats:** pursuit on foot along thirty miles of causeway in mist; Ebbe can punt and swim, Odo can't keep up and won't stop; a blackmouth on Ebbe's calf; Odo burns it off; the blood makes the boy shake and bare his teeth, and Odo sees Wenna in him; talk of Hild, Tam, the Lot, what Odo does; Ebbe wants to be like him. **Hook:** at dusk, a sluice-house with a light and a reivers' flat-boat below. Ebbe: "That's Crane's. Those are Lode men, Uncle. They'll want you for the seven."
  - **Continuity:** blackmouth bite on Ebbe's calf.
  - **Dual surface:** Ebbe's bared teeth (§8 #13).
  - **Risk:** travel sag. Fix: the clock (Hild at Harl at dawn on Day 8, though they don't know it yet), the bite, and a conversation that shows the boy's hunger to be his uncle.

- **Ch 8 — "The Sluice-House."** Day 5 night to Day 6 dusk · a sluice-house on the Harl drove · ~3,000 · set piece (small).
  - **Purpose:** The Lode debt comes back; Ebbe proves useful; the lost day that will cost Hild.
  - **Entry → exit:** on Vasse's heels → most of a day behind her, with a blood-feud on the Lode.
  - **Beats:** Frith Crane and five reivers hold the sluice-house with crossbows; blood-price for seven men or Odo's head; Odo knows a graze will bring the red and six in the open will kill him sober; he hates waiting; Ebbe swims under the gates and knocks out the pins; the drove floods; Odo knifes one reiver in the dark, sober and unhurt; they flounder off across the reed-beds; Frith shouts the feud after them. **Hook:** dusk Day 6, the Gibbet and Eel: through the window, Garm Ostler laughing over a jug, and a drunk old man in notary's grey watching the door.
  - **Continuity:** a sober kill (counts toward his weight). Frith Crane alive; hanged at Hennet before Day 81 (ch 56).
  - **Dual surface:** none.
  - **Risk:** a detour that feels like filler. Fix: it costs the day that puts them twenty yards short at Harl; make the reader feel the hours.

- **Ch 9 — "The Gibbet and Eel."** Day 6, night · the Gibbet and Eel inn · ~3,500 · set piece.
  - **Purpose:** Show what Odo is sober: dangerous and glad of it. Ebbe's first kill.
  - **Entry → exit:** a pursuer → a man who has enjoyed killing with a clear head, and a boy who has killed.
  - **Beats:** Odo walks in and kills Ostler and two men **sober** with the gully knife and the axe-haft in a room too low to swing in, takes his time and enjoys it, and the prose doesn't hide it; Ebbe puts a knife in the fourth man's back; vomits in the yard; Mother Gedge (innkeeper) knows him as Jenet's man and tells him to go before the reeve hears. **Hook:** from under a table: "If you're after the grey woman, Master Scarrow, you'll want to know what a writ of collection means. And you'll want to be quick."
  - **Continuity:** Ostler + two by Odo, one by Ebbe (four of the eight dead now; two ride with Vasse). Sober kills count. Jenet Gedge was Odo's wife (d. YC 301).
  - **Dual surface:** these sober kills will appear in the Ledger (§8 #4, #12).
  - **Risk:** cruelty for its own sake. Fix: the enjoyment is the point and it costs: Ebbe sees it, and the next chapter's guide comes out from under the table because of it.

- **Ch 10 — "The Notary Under the Table."** Day 7 · the Gibbet and Eel, then the drove to Harl · ~3,000 · passage.
  - **Purpose:** The first rules of the House, from a funny, bitter, frightened man.
  - **Entry → exit:** ignorant of the system → knowing collection rules and racing a clock.
  - **Beats:** Hugon Sarrette, ex-notary, explains for fen-fire: the Counting House, notes, writs; collection only at a door, only at the turn of the light, with a notary to read; the dry well under Harl Abbey; the notary rides from Corl tonight; Hild goes down at dawn; he won't drink water or go near a well; he'll guide them for spirits and spite; ten miles should take half a day and takes till midnight in fog with a drunk. **Hook:** the abbey's broken arches against the stars, steam rising from the crypt into frost.
  - **Continuity:** Sarrette joins. He never drinks water.
  - **Dual surface:** Sarrette's fear of wells reads as a drunk's quirk; it is the most accurate thing anyone says (§8 #15).
  - **Risk:** lecture. Fix: Sarrette's asymmetry (he talks, Odo grunts), rules given as threats to Hild, and the road pushing against them.

- **Ch 11 — "The Sump at Harl."** Day 8, dawn · Harl Abbey · ~3,500 · set piece (Pinch 1).
  - **Purpose:** The first collection seen with his own eyes, twenty yards too late.
  - **Entry → exit:** a man running to save his sister → a man who watched her go and killed the reader of the writ with his hands.
  - **Beats:** the fallen-stone causeway; Notary Fabien Lisle begins to read; Vasse's two men and her crossbow slow him; Hild at the lip sees him and leans forward; her shoulders put down a weight; she folds onto the stones smiling; a receipt floats up: *two parts of four*; Odo kills one hireling, reaches Lisle and kills him **with his bare hands, sober, slowly**; Vasse escapes on horseback with the last man; Ebbe screams at the well. **Hook:** in Lisle's satchel, the writ: *Odo Scarrow, Ebbe Tey: parts three and four, due at the Close.*
  - **Continuity:** Hild's receipt stays in her palm. The Harl writ goes to Sarrette's coat (down the well with him, ch 28). Lisle's death counts toward Odo's weight.
  - **Dual surface:** voice sample 3 in `story-bible/01-premise-and-tone.md` is this scene's target register.
  - **Risk:** spectacle. Fix: the horror is how little happens; one held image of the smile; no light, no sound from the Sump.

- **Ch 12 — "Hobb's Paper."** Days 8-9 · Harl · ~3,000 · turn.
  - **Purpose:** The curse revealed as a pact; the target named; the maxims planted.
  - **Entry → exit:** a fen curse → a signed note with a holder, and a first step: the hound.
  - **Beats:** burial in the drowned graveyard; Sarrette reads the writ's reference: *the Scarrow Note of YC 210, Hobb Scarrow of Fulmere, debtor*; the mere-wife was a lie; the Close, defaults, collateral (Sarrette doesn't know Fulmere's part); **"Paid in full is the only door out"**; drunk: "Everything hangs on Thibaut's paper"; the note is held at Nine Wells by Agathe Brune; Ebbe asks what happened at Tallow Cross; Odo won't say; Vasse's mother is the plague-saint at Lees. **Hook:** "Then I start with the hound."
  - **Continuity:** Odo and Ebbe know the curse is a House note (Day 9). They don't know the red is the collection (Day 30) or that Fulmere is collateral (Day 42/49).
  - **Dual surface:** "Paid in full is the only door out" (§8 #10); "Everything hangs on Thibaut's paper" (§8 #9).
  - **Risk:** exposition load. Fix: the reveals arrive as blows against Odo's family story; Ebbe's question about Tallow Cross keeps the human cost in the room.

- **Ch 13 — "Saltey Hithe."** Days 10-11 · Saltey Hithe · ~2,500 · passage.
  - **Purpose:** Pride swallowed for passage; the plague's face; Piet set up.
  - **Entry → exit:** on foot and unwelcome → passage upriver on terms.
  - **Beats:** thirty miles to the river; a quiet landing town, plague ribbons on half the doors; a House writ-server reading the autumn's collected names at the customs house (Sarrette knows one); Lieven won't have him; Piet won't come out of the cabin; Odo asks badly; Lieven agrees for the money and the saved salt. **Hook:** "Two crowns. The boy stays aft. And you're dry on my boat, Scarrow, or you swim."
  - **Continuity:** pays 2 crowns (balance 1 crown 12 groats).
  - **Dual surface:** none.
  - **Risk:** repetitive travel. Fix: the bargaining scene is the chapter; the town is three sentences and one image.

- **Ch 14 — "Upriver."** Day 12 · the Ambry · ~2,500 · passage.
  - **Purpose:** Show the capital and its powers from the water; test his patience.
  - **Entry → exit:** dry and itching → in sight of the Chain, still dry, barely.
  - **Beats:** barges, tolls, a plague barge sunk at a weir; Floris Bracke's war-galley downstream, rowed in perfect time by dead men, a gull on one oarsman's head; Corl on its hill, the dome steaming; the Moot Steps with the posted dead laid out; Odo wants to go up them now; Sarrette: inside the walls a debtor is never a mile from a door; he keeps Lieven's terms all day and it costs him. **Hook:** the Water-Chain ahead at dusk, and Tellers in grey boarding the barge in front with crossbows.
  - **Continuity:** first sight of the Steps (where Wenna lay); Bracke's galley (returns ch 51, leaves ch 56).
  - **Dual surface:** none.
  - **Risk:** postcard prose. Fix: everything seen through what he wants (to go up those steps) and what he can't have (a drink).

### Movement II · The Saint and the Hound (ch 15-28, Days 13-31)
*Part divider: `manuscript/chapters/part-2.md` → `## Part Two — The Saint and the Hound`*

- **Ch 15 — "The Water-Chain."** Day 13 · the Water-Chain at Corl · ~3,500 · set piece.
  - **Purpose:** The first blackout, and the first innocent he kills.
  - **Entry → exit:** a passenger on terms → a man who may have killed a boy and doesn't know.
  - **Beats:** an all-night wait; Odo breaks his word, drinking since first light; Tellers board to search; one recognizes him; a bolt grazes his left forearm; **Red #3** on a crowded barge (about six minutes, **first full blackout**); five Tellers dead; he comes back in the river (Sarrette pushed him); Lieven holding Piet, axe wound in his chest; Lieven poles through the opened Chain and flees upstream. **Hook:** Lieven, with the boy's blood on him: "Was it you?" Odo doesn't know.
  - **Continuity:** bolt graze, left forearm. Five Tellers dead: their families die that night (Odo learns this Day 49). Piet dead. Drinking since dawn: this is where the book shows what the drink costs (style guide). The drink doesn't cause the red.
  - **Dual surface:** the Tellers' deaths look like a fight won; they are defaults (§8 #16).
  - **Risk:** the blackout as cheat. Fix: the reader gets fragments up to the black, then cold water and the aftermath; Odo learns what he did by looking, as the reader does.

- **Ch 16 — "Wethercote."** Days 15-16 · Wethercote · ~3,000 · passage.
  - **Purpose:** Enlist; meet Tegen; the reputation that walks ahead of him.
  - **Entry → exit:** put ashore broke → a bonded soldier on the road to Lees.
  - **Beats:** Lieven puts them ashore and refuses another mile; a crown and twelve groats left; the Margravine's muster hiring for the Hollow Shires; the recruiter knows the name: the Butcher of Tallow Cross Square; Odo signs for himself and Ebbe; Sarrette signs as clerk; Tegen mocks his belly, age and hangover, and is the only one who'll sit near him. **Hook:** Tegen: "Tallow Cross, eh? I was there. Other side. I came in through the postern."
  - **Continuity:** Lieven exits (cameo ch 56). Wethercote is where Sarrette's brother's household died (he says nothing yet).
  - **Dual surface:** "the Butcher of Tallow Cross Square" reads as a hero's name; it covers the sale (§8 #2).
  - **Risk:** a recruitment checklist. Fix: one exchange with the recruiter, one with Tegen; the hook does the work.

- **Ch 17 — "Dry."** Days 17-18 · the Hollow Shires march · ~2,500 · passage.
  - **Purpose:** Odo sober and wretched; the land the war has made; Tegen and Ebbe bond.
  - **Entry → exit:** drinking → forced dry and seeing too clearly.
  - **Beats:** the company's spirits run out the first day; shakes, sweats, nightmares of a postern step; empty villages, plague ribbons, a burnt mill, a field rotted standing; Tegen teaches Ebbe the crossbow, mocks Odo through his tremors; Sarrette has a hidden flask and won't share. **Hook:** dusk Day 18, an abandoned village with every door open, and in the lane, dog tracks the size of a man's hand.
  - **Continuity:** Days 2-3 of dry are the worst; by the end, raw clarity.
  - **Dual surface:** the postern-step nightmare (§8 #2).
  - **Risk:** withdrawal as wallow. Fix: keep it physical and external (the land, Tegen's jokes), never a sermon.

- **Ch 18 — "Pit-Dogs."** Days 19-20 · an abandoned village, then the road · ~3,000 · set piece (small).
  - **Purpose:** Stillness shown as the one thing that holds the red; other people's blood can now bring it.
  - **Entry → exit:** the Butcher → the Butcher who hid, and only Tegen guesses why.
  - **Beats:** camp in the walled village; pit-dogs out of the plague pit behind the church; a sentry torn open at the cart lines, blood in torchlight; the red rises at a stranger's blood for the first time; Odo goes still against a cart wheel, hands locked, and lets the fight go on without him; it passes (**red held off**); Tegen kills the lead dog from the church porch; in the morning the company knows he hid. **Hook:** Day 20, Sedgebrook ahead, and in the burnt church doorway a hanged man turning with a board: *SORCERER*.
  - **Continuity:** the holding-off rule works here (see `story-bible/04-the-bloodline-curse.md`); it fails in ch 26 and he refuses it in ch 37. Pit-dogs return at Ashby Fold (ch 36-37).
  - **Dual surface:** "the Butcher hid" reads as cowardice to the company; it's the bravest thing he does in the book (§8 #19).
  - **Risk:** a hero who doesn't fight. Fix: make the stillness harder than any fight on the page.

- **Ch 19 — "Sedgebrook."** Days 20-21 · the Margravine's camp · ~2,500 · passage.
  - **Purpose:** The appetite back; the House's money in every war; Ebbe sees his uncle plainly.
  - **Entry → exit:** dry → drinking again and grateful for it, and seen.
  - **Beats:** 1,800 men, a hanging a week, sutlers' wagons in a ring; pay in Almonry paper; his first drink in four days and the world goes soft; he hates how grateful he is; **Sex: Cass Dyer** (camp follower, back of a wagon, paid, drunk, clumsy, over fast; she's practical, doesn't look at his face, and he likes her for it); Ebbe sees him climb out and says nothing; Tegen says plenty. **Hook:** a rider: the Margravine will see the Butcher of Tallow Cross Square. Now.
  - **Continuity:** balance about 1 crown 8 groats by Day 21.
  - **Dual surface:** Almonry paper paying an army that burns sorcerers (§8 #17).
  - **Risk:** two "appetite" chapters in a row (2 and 19) feeling the same. Fix: here the shame has a witness (Ebbe), and the hands still shake.

- **Ch 20 — "The Margravine."** Day 21, night · Sedgebrook, the burnt church · ~3,000 · turn.
  - **Purpose:** The political board; a deal that gives Odo a road to Lees and the reader a betrayal to fear.
  - **Entry → exit:** a soldier → a man with a raid and a patron who is using him.
  - **Beats:** Sibille Ancrel in the burnt church with the hanged sorcerer still in the doorway; Cazal holds the Hollow Shires, the House backs him, Isaure's cures keep his best soldiers healthy; she wants Lees burned and the saint dead; he wants Lees for Vasse; she'll give him the raid; "I don't deal with sorcerers ... only with the Almonry, which is chartered." **Hook:** "We camp tomorrow at Tallow Cross, Master Scarrow. I'm told you know it."
  - **Continuity:** Cazal's army ~2,500 (including 300 Lean Men). The Margravine's ~1,800.
  - **Dual surface:** "chartered" (§8 #17); her interest in him (§8 #18).
  - **Risk:** a politics lecture. Fix: two people bargaining, each lying a little; the hanged man turning in the doorway.

- **Ch 21 — "Tallow Cross."** Day 22 · the ruin of Tallow Cross · ~3,500 · turn.
  - **Purpose:** The wound walked. Someone alive knows. The reader learns part of the truth.
  - **Entry → exit:** a secret nobody living can name → a witness with a spade and 294 names.
  - **Beats:** camp in the ruin; Odo walks to the north postern in the dark and counts the steps to the market well, and stops at thirty-nine; the cross carved with names; Aldo Prest, one-armed, with a spade: "I saw you with Roque at the wall. I've waited nine years for you to come back."; Odo won't kill a man for telling the truth; gives Prest every coin and walks away; Tegen on watch sees them, later talks to Prest. **Hook:** "Two hundred and ninety-four. I've got all their names. You want to hear them?"
  - **Continuity:** Odo's money: nothing after tonight. Tegen knows the truth from tonight. The reader knows "Roque" and "the wall," not yet the forty crowns or where they went.
  - **Dual surface:** the thirty-nine-step count (§8 #7); the Butcher name (§8 #2).
  - **Risk:** revealing too much too early. Fix: the reader gets the meeting at the wall and the number; the sale and the money wait for ch 30.

- **Ch 22 — "Pilgrims."** Day 23 · Lees, the Grey House · ~3,000 · turn.
  - **Purpose:** Show the faces killing Isaure will cost; the saint knows him and lets him go.
  - **Entry → exit:** a scout → a man who has been touched by the woman he means to kill, and has seen the hound.
  - **Beats:** the raid is tomorrow night; Odo's red eyes pass for fever; in with a file of plague-pilgrims, Ebbe beside him; Tegen in the woods; rows of the sick, the cured as orderlies, a calm worse than a battlefield; a grey-nailed girl of about twelve sweeping the corridor gives Ebbe water; Isaure, blind, lays hands down the rows; touches Odo's face: "You're not sick, my duck. You're owed."; she doesn't call the guard; he counts doors, men, chapel steps. **Hook:** leaving at dusk, a rider in grey gloves on the Brackenden road; Doucette turns her head toward him across a field as if she smells him; he starts toward her; Ebbe holds his arm.
  - **Continuity:** the grey-nailed girl (returns as the Dun, ch 28). Isaure and Doucette both know he's coming.
  - **Dual surface:** the girl with the cup (§8 #5); "You're owed" (§8 #6).
  - **Risk:** sentimentality about the sick. Fix: the cured are calm and a little frightening; the girl is one gesture, unnamed.

- **Ch 23 — "The Grey House."** Day 24 · Lees · ~3,500 · set piece (raid).
  - **Purpose:** The raid; Odo sober on purpose; the chapel door.
  - **Entry → exit:** outside the walls → face to face with the saint and the hound.
  - **Beats:** the Margravine's 200 against Cazal's garrison of 80 and 300 cured who fight without fear; fire in the barns; Odo cuts toward the chapel, sober, Ebbe and Tegen behind; a cured orderly comes at Ebbe with a pitchfork. **Hook:** the chapel door kicked in; the blind saint by a steaming well in the floor; Doucette beside her with a crossbow. Isaure: "Kill me and they all go down, my duck."
  - **Continuity:** Odo stays clear of blood on purpose. Landmarks: barns, yard, horse trough (used ch 24), chapel.
  - **Dual surface:** none.
  - **Risk:** battle soup. Fix: Odo's line through the raid is a straight path to the chapel; everything else is glimpsed.

- **Ch 24 — "The Saint's Note."** Day 24, night · the Lees chapel and yard · ~4,000 · set piece (turn).
  - **Purpose:** The sober killing that defines his weight; the first mass default; Ebbe's red.
  - **Entry → exit:** the hound in reach → the hound dead without his hand on her, eleven hundred dead, and the boy carrying the red.
  - **Beats:** Isaure tells him exactly what will happen (the cured and her daughter are her collateral); Doucette offers to go down the well in her mother's place; Odo makes Doucette watch, as she made him watch Hild, and kills Isaure **sober** with the gully knife; the default collects; Doucette sits down on the chapel floor and smiles; outside, three hundred die at once in their beds and the yard, the girl with the broom among them (one plain sentence); in the same hour, **Ebbe's first red** (no first minute at all): two patients and a Margravine soldier dead before Tegen pins him and shouts; Odo holds him under in a horse trough until it breaks. **Hook:** Tegen, crossbow on Ebbe: "Call off your dog, or I put him down." Doucette's satchel at Odo's feet, unopened.
  - **Continuity:** 1,100 dead across the Hollow Shires (300 here). Isaure's death counts toward his weight. The Lender moves from stirring to waking. Doucette's satchel holds Brune's letter (read ch 27).
  - **Dual surface:** the satchel (§8 #8).
  - **Risk:** the reader excusing him, or the scene becoming spectacle. Fix: he's told, he chooses, the cost is shown in one sentence about the girl, and Ebbe's red lands on top so there's no time to feel avenged.

- **Ch 25 — "Wellbreath."** Days 25-26 · Lees, then Sedgebrook · ~2,500 · passage.
  - **Purpose:** Make the escalation visible; Sarrette's time shortens.
  - **Entry → exit:** a raid won → a world where every well breathes.
  - **Beats:** rows of the smiling dead in morning light; the company won't look at Odo or Ebbe; every well on the march breathes warm into frost; Sarrette grey with fear: "You've woken it a notch, Master Scarrow. More than a notch."; the Margravine pleased (Cazal's cured soldiers died in camp); Sarrette's nosebleed runs black. **Hook:** at Sedgebrook the satchel is opened: a letter under the House seal addressed to Doucette, and Sarrette won't read it in camp: "Not here. Not near a well."
  - **Continuity:** black nosebleeds begin with Sarrette (Odo's from Day 28).
  - **Dual surface:** none.
  - **Risk:** an aftermath that repeats ch 24. Fix: the new information is the wells, not the dead.

- **Ch 26 — "Madder."** Days 27-28 · near Brackenden · ~3,500 · set piece.
  - **Purpose:** The red at someone else's blood, past stillness; Tegen leaves.
  - **Entry → exit:** a man who can hold it → a man who can't, and has lost the one person who'd sit near him.
  - **Beats:** sent to hold the Brackenden road; Cazal's riders ambush the foragers; a Kennick bowman takes a bolt in the throat and sprays Odo's face; stillness isn't enough; **Red #4** (about ten minutes): kills the riders and keeps hacking them dead, laughing; turns on Tegen; she goes dead-still behind her pavise and he passes her by; afterward his right hand won't close; his nose runs black. **Hook:** Tegen draws her pay and tells Ebbe in front of him: "Ask him who opened the postern at Tallow Cross." Odo doesn't stop her.
  - **Continuity:** torn tendons right hand (tremor from now on); black nosebleeds from now on. Tegen exits.
  - **Dual surface:** "madder" (Kennick: a man who loves killing) is said about him and is true.
  - **Risk:** reds starting to feel alike. Fix: the specific escalation is laughing over the dead and the fen trick (stillness) used *against* him by Tegen.

- **Ch 27 — "Brune's Letter."** Days 29-30 · Brackenden alehouse · ~3,000 · turn (Midpoint, part one).
  - **Purpose:** The midpoint reversal: the red is the Lender's collection and Brune has been letting him run.
  - **Entry → exit:** a hunter who thinks he's hurting the House → a man who knows he's been working for it.
  - **Beats:** as far from the well as they can sit; Sarrette reads: *Let the father run. Every red day he runs pays the Scarrow interest and the House's arrears. Take the boy. Bring the father to the Wells at the Close. Cazal will assume. — A.B.*; Sarrette explains: every man Odo killed red, he killed for it; Brune has used him since the Gibbet and Eel; Odo sits with it all night and the next day. **Hook:** Sarrette, rubbing the note-ink under the skin of his wrist: "It's my turn soon, Master Scarrow. They always send someone you know."
  - **Continuity:** Odo, Ebbe and Sarrette know the red is the collection (Day 30). "Cazal will assume" names Cazal (Odo doesn't yet know what it means; the Margravine tells him Day 32-36). Odo keeps the letter.
  - **Dual surface:** pays off the coin-weight drop (§8 #4) and the satchel (§8 #8).
  - **Risk:** a reading-a-letter chapter with no action. Fix: the letter is short; the chapter is Odo's silence and Sarrette's terror, and the hook is a threat.

- **Ch 28 — "The Dun."** Day 31 · Brackenden · ~3,000 · set piece (Midpoint, part two).
  - **Purpose:** Odo chooses to go on; the first Dun takes the man who explained the rules.
  - **Entry → exit:** reacting → hunting (Brune, through Cazal); Sarrette gone.
  - **Beats:** Odo tells them he's going on, through Cazal to Brune; Sarrette, unusually sober, tells his whole story (his brother's note, the altered entry, eleven dead at Wethercote); that night a **Dun** walks out of the dark wearing the grey-nailed girl from the Lees corridor; it speaks Sarrette's name and terms and takes his wrist; Odo fights it sober and loses (no blood, doesn't stop, the axe goes in like a sack of meal); Sarrette goes to the village well making a House joke and leans over the rim. **Hook:** Ebbe: "If every one you kill pays it, Uncle, why are you still going?" Odo: "Because she's at the end of it."
  - **Continuity:** the Harl writ goes down the well in Sarrette's coat. First Dun. Duns don't bleed, so no red.
  - **Dual surface:** pays off the girl with the cup (§8 #5).
  - **Risk:** a horror beat that feels like a new genre. Fix: the Dun speaks only in terms; it's quiet and polite; the horror is the face.

### Movement III · Interest (ch 29-42, Days 32-56)
*Part divider: `manuscript/chapters/part-3.md` → `## Part Three — Interest`*

- **Ch 29 — "A Cup for the Notary."** Days 32-36 · Sedgebrook · ~3,000 · turn.
  - **Purpose:** Fix the target (Cazal, then Brune); show Odo sinking; Ebbe pulling away.
  - **Entry → exit:** grieving Sarrette → committed to the front at Kettle Ford, in debt, with an empty blanket beside him.
  - **Beats:** he drinks for Sarrette and doesn't stop; no money; **Sex: Griet Doorn** (Strandish sutler; brandwine and herself on the same tally; one night among the casks, drunk, both keeping count; she notches the stick before he's out of the wagon; nothing said after); the Margravine: she'll force Kettle Ford and take Morel, wants the Butcher in front; the House means to make Cazal emperor at the Close by giving him the First Note; Cazal is the man who bought the gate; he agrees; Ebbe watches him drink, says nothing, and slips out that night. **Hook:** Ebbe's blanket empty at dawn, tracks going west toward Tallow Cross.
  - **Continuity:** owes Griet 1 crown 3 groats, never paid. Odo now knows what "Cazal will assume" means.
  - **Dual surface:** the Margravine wanting him in front (§8 #18).
  - **Risk:** a third paid-sex scene with nothing new. Fix: credit, not coin; the tally stick as an image of the whole book; it's quick and both of them are counting.

- **Ch 30 — "Two Hundred and Ninety-Four."** Day 37 · Tallow Cross · ~3,500 · turn.
  - **Purpose:** The secret told in full, to the person it hurts most, with Odo listening in the dark.
  - **Entry → exit:** a hidden sale → Ebbe knows everything; the family's whole life was bought with the gate.
  - **Beats:** Odo follows Ebbe and finds him at the market cross with Prest; stands in the dark and hears it all: the bargain at the wall, the forty crowns, the postern, the sack, the money to Fulmere that raised Wenna and paid for Ebbe's letters; Ebbe turns and sees him; Odo doesn't deny it; "Did my mother know?" "Your mother didn't ask."; Prest waits to be killed; Odo doesn't. **Hook:** Ebbe, very quiet, like his mother: "Is that what you are? Is that what I'll be?"
  - **Continuity:** Odo's line #2 holds again. Prest's "about three groats a head." Forty crowns ≈ two years' pay for a sergeant.
  - **Dual surface:** pays off "Don't tell me where it came from" and "you're always late" (§8 #3), the Butcher (§8 #2).
  - **Risk:** a confession that lets Odo explain himself. Fix: Prest tells it; Odo says almost nothing; he never says "sorry."

- **Ch 31 — "The Road to the Sedge."** Days 38-39 · Sedgebrook to Kettle Ford · ~3,000 · passage.
  - **Purpose:** The battle plan and its trap; Ebbe's decision, withheld.
  - **Entry → exit:** silence between them → the eve of battle, Odo as the bait by choice.
  - **Beats:** back in silence; the council of war in a barn: free companies cross first and pin Cazal's foot; the Margravine's horse crosses at the upstream shallows and takes the ridge in the flank; the reserve holds the west bank; Odo sees his company is bait and takes it because Cazal will be on the ridge; scouts report Lean Men at the ruined mill; assayers weighing soldiers' sins on brass scales, men buying absolution with last groats; Odo sharpening the long axe; Ebbe will stay with the baggage and won't say why. **Hook:** dawn Day 40: mist on the Sedge, a scout's dead horse in the ford, the Lean Men in rows on the far bank without fires.
  - **Continuity:** landmarks for ch 32-33: the ford, the dead horse, the mill, the ridge, the upstream shallows, the west bank.
  - **Dual surface:** the reserve "holding the west bank" (§8 #18).
  - **Risk:** a war-council info dump. Fix: people with stakes arguing over lives; Odo's one line that shows he's seen the trap and doesn't care.

- **Ch 32 — "Kettle Ford."** Day 40, morning · Kettle Ford · ~4,000 · set piece (pitched battle, part one).
  - **Purpose:** The book's biggest fight, held tight in one man's view; the red from blood not even on him.
  - **Entry → exit:** on the west bank → across, the far bank taken, the red rising, the horse not coming.
  - **Beats:** open on where Odo is, what he sees, the time of day; 1,800 against 2,500; across waist-deep brown water under crossbow fire, men falling around the dead horse; the bank at the mill in a press of shields and Lean Men who don't tire; blood in the water all round him, none of it his; **Red #5 begins.** **Hook:** in the red's last clear minute he looks back, and the Margravine's horse is still sitting on the west bank, not moving.
  - **Continuity:** Odo's POV only; fixed landmarks named and renamed (mill, ridge, dead horse).
  - **Dual surface:** none.
  - **Risk:** battle soup. Fix: three or four decisive moments, the landmarks, and the reader always knowing which bank he's on.

- **Ch 33 — "The Wrong Bank."** Day 40 · Kettle Ford · ~3,500 · set piece (pitched battle, part two).
  - **Purpose:** The turn of the battle is a betrayal; capture.
  - **Entry → exit:** cutting toward Cazal → collapsed and taken by the Lean Men.
  - **Beats:** in the red he cuts through Cazal's household knights toward Cazal, who rides the line untouched by bolts; the horse never comes; the reserve holds; the free company dies alone on the wrong side; fragments: the mill burning, four knights, the ridge getting no closer; he collapses on the bank, heart failing; the Lean Men take him. **Red #5** (about fifteen minutes). **Hook:** he wakes in chains on the ridge, and a thin courteous Lean Man is offering him bread.
  - **Continuity:** sword cut across the left ribs, heart strain. Long axe taken as evidence for the House (in the Tellers' chest, ch 36). Jack, kettle hat and flask lost. Four knights killed in the red (don't count).
  - **Dual surface:** pays off the Margravine (§8 #18).
  - **Risk:** fragments that lose the reader. Fix: every fragment has a landmark in it.

- **Ch 34 — "The Gate-Man."** Day 41 · Cazal's camp · ~2,500 · turn.
  - **Purpose:** The man who bought the gate, face to face; the betrayal named.
  - **Entry → exit:** a prisoner → a prisoner who knows the Margravine sold him and that Cazal knows everything.
  - **Beats:** chains among Lean Men who don't eat; Cazal visits (tall, white-haired, gloved, amused); the Margravine traded him to the House for the Wardmarch; "the gate-man"; "Forty crowns. I'd have paid sixty, Sergeant."; he'll deliver Odo at the Close, then sign the First Note and be emperor; Odo lunges through the chains; Cazal steps back one pace and watches. **Hook:** a sentry: a fen boy has walked into camp alone and asked for the House's man.
  - **Continuity:** the Lean Men (the Fasting Man's; not the Lender's) never eat.
  - **Dual surface:** none.
  - **Risk:** a villain monologue. Fix: Cazal is brief, dry, and enjoys one cut; the one pace back is the scene.

- **Ch 35 — "The Boy's Price."** Days 42-44 · Cazal's camp · ~3,000 · turn.
  - **Purpose:** Ebbe's betrayal, for the village; the unkillable Bailiff arrives.
  - **Entry → exit:** in Cazal's hands → in Quarrie's, sold by his nephew.
  - **Beats:** Ebbe has given himself up to the House's notary; Odo sees him through the stockade, unchained; Day 42 the notary tells Ebbe what Fulmere is to the note; Day 44 Rainald Quarrie rides in with twelve Tellers (huge, wounded, can't die, a bolt in his shoulder); with slow formal relish he tells Odo what the boy traded: how to hold a Scarrow (keep blood from him, water near him) and his own willing walk to the Wells at the Close, for the Bailiff's word that Fulmere will be safe once the note is paid; Quarrie's word is good, as far as it goes. **Hook:** "The boy's price was cheap. Yours I'll enjoy collecting."
  - **Continuity:** Ebbe knows Fulmere is collateral (Day 42); Odo doesn't yet (Day 49). Twelve Tellers.
  - **Dual surface:** "safe once the Scarrow Note is paid" is true; the trap is the word "paid" (§8 #14).
  - **Risk:** Ebbe's betrayal reading as villainy. Fix: Odo sees him through the stockade, unchained and miserable; the reader understands the trade before Odo does.

- **Ch 36 — "The Wagon."** Days 45-47 · the Crown Road West, eastward to Ashby Fold · ~3,500 · passage (the book's truest conversation).
  - **Purpose:** Uncle and nephew say what's true, sober, through bars.
  - **Entry → exit:** two people who betrayed each other → two people who've said it, neither sorry; the staple nearly loose.
  - **Beats:** the prison wagon at a crawl; chains; a water butt on the wagon bed (Ebbe's advice); Tellers keep blades sheathed near him; Ebbe rides alongside; Odo dry in chains, the worst withdrawal of the book (things at the edge of the firelight, vomiting, racing heart); through the bars: Tallow Cross, Wenna at nine with blood on her teeth, what the red feels like and how much he loves it, Ebbe's fear of it, why Ebbe sold him; neither apologizes; a broken axle holds them a day at Ashby Fold; pit-dogs gather at the plague pit. **Hook:** night at Ashby Fold, thirty pit-dogs out of the dark at the horse lines, and a Teller's blood across the bars into Odo's face.
  - **Continuity:** long axe in the evidence chest on the wagon. He has been working the chain staple loose.
  - **Dual surface:** none.
  - **Risk:** a heart-to-heart in therapy-speak. Fix: fen speech, few words, no apologies, no named feelings; the truths come out sideways.

- **Ch 37 — "What the Red Took."** Day 47, night · Ashby Fold · ~4,000 · set piece (Pinch 2 / low point).
  - **Purpose:** The worst thing, done because he wanted out.
  - **Entry → exit:** a chained man with a nephew → a free man with Quarrie's head, Quarrie's purse and Ebbe's body.
  - **Beats:** the red rises and he does nothing to stop it; doesn't go still; wants out; it tears the staple from the wagon bed; **Red #6**: total blackout almost at once; fragments (dogs, Tellers, the long axe from the evidence chest, Quarrie's mace, the boy's face with the red in it too); dawn, bleeding from the eyes; six Tellers dead; Quarrie in pieces across the green, his head in the grass still talking; Ebbe dead, split by the long axe; no receipt (his part is spoiled). **Hook:** Quarrie's head: "You've cost her a part, cully. She'll have to take you whole now."
  - **Continuity:** dog bites both forearms, right wrist torn by the staple, bleeding from the eyes. Six Tellers (families die). Quarrie's purse: 30 crowns. Takes a dead Teller's grey coat. Ebbe dies outside a door: spoiled.
  - **Dual surface:** none. This is the payoff of every red before it.
  - **Risk:** the blackout letting Odo off. Fix: the choice not to resist is on the page and clear-headed; the gap comes after.

- **Ch 38 — "Dead Drunk."** Days 48-50 · Ashby Fold manor cellar · ~3,500 · turn (dark night).
  - **Purpose:** The arithmetic that removes every exit, even death.
  - **Entry → exit:** a man who wants to die → a man who can't, with a bargain on offer.
  - **Beats:** he buries Ebbe in the sheepfold with his hands, and the long axe with him; finds the manor cellar; drinks two days with Quarrie's head on a barrel; Quarrie, in endless pain, talks: the Tellers were debtors and their families in Corl died the night each of them did; Ebbe's spoiled part leaves the Scarrow Note short; Brune can cover it only with Odo's weight, at a door, at the Close; if Odo dies anywhere else the note defaults and its collateral is **Fulmere**; the gully knife at his own throat, and he doesn't. **Hook:** Quarrie: "You want her? I know a way into the House that isn't a door. Carry me to Corl and I'll show you. Then burn my paper, and let me go."
  - **Continuity:** Odo knows (Day 49): Tellers' families, the shortfall, Fulmere. Long axe buried with Ebbe. Can't stand on Day 48.
  - **Dual surface:** "Brune can cover it only with Odo's weight" (§8 #12).
  - **Risk:** despair that stalls. Fix: Quarrie talks (and jokes) the whole time; each fact closes a door; the hook opens one.

- **Ch 39 — "The Lime Fields."** Days 51-53 · the Crown Road to Corl, the Lime Fields · ~3,000 · passage.
  - **Purpose:** The road with a head in a sack; the head keeps its word; Rook enters.
  - **Entry → exit:** alone on the road → at Corl's walls with a smuggler.
  - **Beats:** three days east, fevered from the bites; Quarrie talks the whole way (law, his sister's household, the House's arithmetic, black jokes); day two a Teller patrol rides west looking for the Bailiff's party; Odo in a ditch with the sack under his coat; the head could call out and doesn't; the Crownlands emptying toward the city; the Lime Fields at dusk (steaming trenches, white lime, crows); Saul Rook, cheerful and lime-burned, names his price: 5 crowns. **Hook:** Rook, folding back a sheet on a cart of plague dead: "In you get, cully. Breathe through your mouth."
  - **Continuity:** pays 5 crowns (25 left). Rook's pact: knows where every body lies; never buries.
  - **Dual surface:** Quarrie's silence in the ditch (§8 #23).
  - **Risk:** comic head undermining the darkness. Fix: the jokes come out of pain; the silence in the ditch is played straight.

- **Ch 40 — "Under the Dead."** Day 53, night · the West Gate, the Knacker's yard · ~2,500 · set piece (tension).
  - **Purpose:** Into the city under the dead, by sound and smell.
  - **Entry → exit:** outside → inside Corl.
  - **Beats:** a cart of plague corpses through the West Gate; Tellers check the load with a pike; a pike goes into the corpse above him; no blood comes; he breathes; Rook chats with the gate-sergeant about the price of lime; through the city at night by sound and smell (bells, wells breathing, a riot somewhere); the Knacker's yard and cellar. **Hook:** Rook tips him onto the cellar floor: "Welcome to Corl, cully. You're on the Steps, you know. Your name. Come and see."
  - **Continuity:** no blood from the dead, so no red.
  - **Dual surface:** none.
  - **Risk:** a short chapter coming in under 2,000. Fix: the gate scene and the night crossing are both real beats; give the crossing its full sensory weight.

- **Ch 41 — "The Moot Steps."** Days 54-55 · Corl: the Moot Steps, the Tally Stick · ~3,000 · passage.
  - **Purpose:** Where Wenna lay; his own name posted; a base in the city.
  - **Entry → exit:** smuggled in → lodged near Brune with his name on a bill.
  - **Beats:** Corl at the end of its rope (bread riots, plague ribbons, street wells breathing warm, river water sold by the barrel); the posted in rows on the Steps, hands up; he stands on the step where Wenna lay, counts the steps, stops at thirty-nine; the House bill: *Odo Scarrow, debtor of the Scarrow Note, to present himself at the Close*; a room over the Tally Stick, where Bett Hollis asks no questions and charges for that too; Rook cleans the dog bites; Odo drinks. **Hook:** he dreams of stairs going down, wakes with his nose running black on the bolster, the street well breathing in time with him.
  - **Continuity:** Bett Hollis introduced (never sex, never a relationship). Bites cleaned Day 54.
  - **Dual surface:** thirty-nine again (§8 #7).
  - **Risk:** a city-tour. Fix: three sentences of city, then the step where Wenna lay.

- **Ch 42 — "The Rag Fair."** Day 56 · Corl: the Rag Fair, the Moot Square · ~3,000 · passage (with a near-red).
  - **Purpose:** Show there's nowhere the red can't reach; observe the Tellers' drill.
  - **Entry → exit:** a man who thought one place was safe → a man who knows none is, with a summons from the emperor.
  - **Beats:** Rook shows him the Rag Fair (ditch gin, stolen grave-goods, a market in plague ribbons); a bread riot in the Moot Square, Tellers breaking it in good order without drawing blades; Odo watches how they move; **Sex: Nell Tanner** in a Rag Fair stew bites his lip hard enough to bleed and **the red comes up** (near-red, not counted); he throws her off, goes rigid against the wall, gets to the rain-butt and puts his head under; it breaks; he pays her double for the fright and she laughs at him. **Hook:** back at the Tally Stick, a palace servant asking for "the debtor Scarrow," with a message from the emperor.
  - **Continuity:** bitten lower lip (swollen two days). Paid double. Rook brought the palace message on Day 56.
  - **Dual surface:** none.
  - **Risk:** the scene played for a laugh at Odo, or as sexual threat. Fix: it's funny to her and not to him; he gets away from her before anything happens; nothing on the page is violence against her.

### Movement IV · The Close (ch 43-56, Days 57-81)
*Part divider: `manuscript/chapters/part-4.md` → `## Part Four — The Close`*

- **Ch 43 — "The Grey Emperor."** Day 57 · the Cold Palace · ~3,500 · turn (Plot turn 2, part one).
  - **Purpose:** Hand Odo the key to the ending without him knowing it's a key.
  - **Entry → exit:** a hunter with no way to win → a man who knows the two rules that will end the book.
  - **Beats:** Perrin, 20 with the body of 70, in a cold room with a boy's toys on the shelf; has read the First Note a hundred times; asks Odo what beer tastes like; the First Note's terms; every door hangs on it; **a debtor may always pay in full**, and the Lender must accept; the Lender **weighs a life by what it took by its own will**; "I've never taken anything. I'm worth nothing to it but my years."; he wants to die before he pays another, and wants the House to lose. **Hook:** "If you ever find a man heavy enough, Master Scarrow, he could pay the whole thing. Nobody ever has."
  - **Continuity:** Odo knows Full Payment and Weight (Day 57). Chamberlain Thorel present.
  - **Dual surface:** "a man heavy enough" (§8 #20).
  - **Risk:** rule-delivery chapter. Fix: Perrin is a lonely, funny boy in an old body; the rules come out as his hopes.

- **Ch 44 — "Below."** Days 58-61 · under Corl · ~3,500 · passage (descent).
  - **Purpose:** Show what the Lender lies under: the city's whole foundation. The way in.
  - **Entry → exit:** above ground → at the water-stair under the archive.
  - **Beats:** ten crowns to Rook for the cisterns; through the culvert from the Knacker's yard into the old cisterns; two days underground (flooded galleries; plague dead dumped down shafts in the bad years, which Rook's pact counts aloud whether he wants it to or not; pockets of warm Wellbreath that gutter the lamp); the drowned shrine of the Ford-Father: a broken stone face, mouth a dry shaft, cracked across; Quarrie explains the old god lay over the deep like a lid until Thibaut's priests broke him to open the Wells; Odo puts his hand on the cracked stone. **Hook:** night of Day 61, the water-stair, lamplight under a door at the top, and the dry smell of a great many books.
  - **Continuity:** pays Rook 10 crowns (13 left).
  - **Dual surface:** the cracked lid (§8 #26).
  - **Risk:** a dungeon crawl. Fix: three of them talking in the dark (Rook counting bodies, Quarrie explaining, Odo silent), one held image at the shrine.

- **Ch 45 — "The Black Ledger."** Day 61, night · the Counting House archive · ~3,000 · turn (Plot turn 2, part two).
  - **Purpose:** Odo sees his weight in a clerk's hand.
  - **Entry → exit:** a man who knows the rules → a man who knows what he weighs.
  - **Beats:** up among miles of shelves; Quarrie tells him how to find his account; interest paid in the red, enormous; weight by will: *Tallow Cross: 294, by sale. Isaure Vasse and collateral: 1,100. The notary at Harl.* The men at the Gibbet, the reiver at the sluice; "The red's not counted, cully. That was paid as it was spilt. This is what you did with a clear head."; nearly enough to pay for a city. **Hook:** he turns a page of the Scarrow file and the note's edge slices his thumb: a bead of blood, and the red coming up from a paper cut.
  - **Continuity:** Rook hears it read (he knows about the gate from Day 61). "Nearly" is the crucial word: Brune is the last weight.
  - **Dual surface:** pays off the sober kills (§8 #12) and the Butcher (§8 #2).
  - **Risk:** a list instead of a blow. Fix: the Ledger lines are few, in italics, in a clerk's flat hand; the chapter is Odo reading *by sale*.

- **Ch 46 — "Paper."** Day 61 night to dawn Day 62 · the archive · ~3,000 · set piece.
  - **Purpose:** The red from a paper cut; the archive fire; a bargain kept.
  - **Entry → exit:** in the archive with Quarrie → out with the Scarrow Note, Quarrie dead, the Lender rising.
  - **Beats:** **Red #7** (about five minutes): four Tellers on night watch die among the shelves; a lamp goes over; a stack of notes catches; every burned note a default, families dying in their beds across Corl; Rook drags him to the cistern stair and throws him into black water; it breaks; shaking, Odo keeps his bargain: finds Quarrie's note and burns it in front of the head; twenty-one years of wounds land at once and the head dies in a second, ruined; Odo takes the **Scarrow Note** from its shelf and goes back down into the dark. **Hook:** at dawn a House notary at the Tally Stick door with a white truce-cloth: the Chief Factor asks for a parley on the Moot Steps at noon.
  - **Continuity:** paper cut right thumb, burns left hand. A dead Teller's falchion taken. About sixty notes burned (Bett's among them). Quarrie's sister's household dies that night. The Scarrow Note goes in his shirt beside Wenna's receipt.
  - **Dual surface:** Bett's note burns here unseen (§8 #25).
  - **Risk:** two fights in an archive feeling like one. Fix: the fire is the real antagonist; the cistern breaks the red; the burning of Quarrie's note is the scene.

- **Ch 47 — "Parley."** Day 62 · the Moot Steps · ~3,500 · turn.
  - **Purpose:** The target face to face, honest and unbending; a promise the reader can't read.
  - **Entry → exit:** a hunter → a man who has said "I'll come."
  - **Beats:** under truce, on the step where Wenna lay; Agathe Brune: small, grey, polite, eyes clouded; "I see a very large number."; why she took Wenna (the sum, plainly); her son Lucien, whom she walked to the Wells herself; the sum of the city; Cazal's assumption; the shortfall Ebbe left; her offer: come to the Wells at the Close with the note and be collected, and Fulmere lives, the city lives, the House goes on, no revenge; she doesn't beg: "I do not need you to forgive me. I need you to be at the Wells at the Close." **Hook:** "I'll come." The reader doesn't know if he's lying; neither does she; his figures don't change.
  - **Continuity:** the truce holds by a thread; he could reach her. Brune never contracts a word.
  - **Dual surface:** "I'll come" (§8 #24); his figures unchanged (§8 #21).
  - **Risk:** a villain explaining herself into sympathy, or Odo explaining himself at all. Fix: she talks in sums; he gives almost nothing; the tension is the distance between his hands and her throat.

- **Ch 48 — "The Dry Week."** Days 63-67 · the room over the Tally Stick · ~3,000 · passage (withheld decision).
  - **Purpose:** Sober by choice; the plan made offstage in his head.
  - **Entry → exit:** drinking → sober, clear and decided, the decision withheld.
  - **Beats:** he stops drinking; the prose goes clean and hard; Rook sits with him (the dead, fen-fire, the Ragwife, the field Rook will lie down in one day); he walks the city (the Steps, wells breathing in every street, a Dun at a corner with its hand out); tells no one his plan; the reader sees him do arithmetic with charcoal on the wall, then scrape it off. **Hook:** Rook: "There's a Strandish gentleman downstairs asking for you. He's paying in salt-marks."
  - **Continuity:** dry from Day 63 to the end. Balance about 12 crowns 14 groats.
  - **Dual surface:** the charcoal arithmetic (§8 #22).
  - **Risk:** a quiet chapter that sags, or that gives the plan away. Fix: show the sums without the numbers; let the sobriety itself change the prose.

- **Ch 49 — "Salt-Marks."** Day 68 · the Tally Stick · ~2,500 · turn.
  - **Purpose:** The oldest temptation refused; the order of the Close learned.
  - **Entry → exit:** a man with no map of the Close → a man who knows who stands where, having refused a second purse.
  - **Beats:** Joris Vos, Bracke's envoy, ahead of the galley; Grevel's interest (Cazal with the First Note holds the river; the Salt Board is finished); a purse of salt-marks and passage to the Strand if Odo makes sure Cazal never finishes signing; Odo looks at the purse a long time: "I've been paid for a gate before."; pushes it back; Vos, puzzled, tells him anyway how the Close is ordered (who stands where, when the Ledger is read, when the new debtor signs). **Hook:** in the morning, a House bill nailed to the door in Brune's own hand: *Five days, Master Scarrow. Your figures are unchanged.*
  - **Continuity:** Odo knows the order of the Close (Day 68).
  - **Dual surface:** "Your figures are unchanged" (§8 #21).
  - **Risk:** a convenient info-giver. Fix: Vos tells him because he's puzzled and still hopes; the refusal is the chapter.

- **Ch 50 — "The Last Aumery."** Days 69-70 · the Cold Palace · ~3,000 · passage.
  - **Purpose:** The last kindness in the book; the signing rule; Perrin's death foretold.
  - **Entry → exit:** a debtor visiting an emperor → two men who know one of them won't see the Close.
  - **Beats:** a jug of the Tally Stick's small beer under his coat; Perrin's first beer, a face, asks for more; fathers, Thibaut, being spent a year at a time; a debtor signs in his own blood; "I'll not be at the Close."; Perrin asks what Odo means to do; Odo doesn't say; Perrin doesn't press; Chamberlain Thorel puts him out. **Hook:** Rook on the stairs, night of Day 70: "Cazal's camped at the West Gate with three thousand men. They'll let him in at dawn."
  - **Continuity:** a jug of beer (balance 12 crowns 12 groats; Bett stops charging him). Signing in blood (needed for ch 55).
  - **Dual surface:** "a debtor signs in his own blood" (§8 #20).
  - **Risk:** sentiment. Fix: Perrin's humor; the beer is bad; nobody says what the visit means.

- **Ch 51 — "Duns."** Days 71-72 · Corl · ~3,500 · set piece.
  - **Purpose:** The city's nights belong to the Lender; Odo learns to stop a Dun; Perrin dies.
  - **Entry → exit:** waiting → the night before the Close with no debtor on the First Note.
  - **Beats:** Cazal enters as Protector; Bracke's galley ties up at the river-gate; Duns walk debtors to wells at night; one comes for Bett Hollis (her note burned in the archive fire; her sister's boy died quiet that night); Odo fights it in the street, sober and frightened, because it doesn't bleed; takes off its hand with the Teller's falchion and the receipt falls in the gutter; night of Day 72, Perrin dies in his sleep. **Hook:** the cathedral's great scale rung for a dead emperor at midnight, and every well in Corl breathes out at once.
  - **Continuity:** Cazal with 3,000 (field army filled out from the Morel garrison). First Note open. No red (Duns don't bleed).
  - **Dual surface:** pays off Bett's note (§8 #25).
  - **Risk:** a Dun fight repeating ch 28. Fix: this time he wins, and how (the hand that holds the receipt) is the new information.

- **Ch 52 — "The Doors."** Day 73, dawn to sundown · Corl · ~2,500 · passage (the walk in).
  - **Purpose:** The last chance to run, refused; forty-one steps.
  - **Entry → exit:** armed in a lodging → unarmed in the House, going down.
  - **Beats:** the city holds its breath; Odo washes, eats, doesn't drink; leaves the rest of Quarrie's purse for Bett "for the room"; climbs the Moot Steps, all forty-one this time; at the House's doors gives up the falchion and the gully knife; the Tellers find the Scarrow Note and Wenna's receipt and leave them (debtors bring their paper); the long stair down. **Hook:** the Undercroft doors open: candlelight, and nine steaming shafts in a ring.
  - **Continuity:** unarmed. Gully knife taken by the Tellers here.
  - **Dual surface:** pays off counting to forty (§8 #7).
  - **Risk:** coming in short. Fix: give the morning its rituals (washing, eating, the purse) and each step its weight; the count is the climax of the chapter.

- **Ch 53 — "The Close."** Day 73, sundown · the Undercroft of Nine · ~3,000 · set piece (staging).
  - **Purpose:** Everyone in one room; the ritual begins; the pen in Cazal's hand.
  - **Entry → exit:** at the door → before Brune with his paper in his hand.
  - **Beats:** nine shafts in a ring, a hundred beeswax candles, the First Note chained on its iron Lectern, the Black Ledger open; Brune at her portable desk with inkhorn and **receipt spike**; three factors, Tellers along the walls, Cazal and his guards, Joris Vos, Archprelate Foss as witness; the Ledger read to the Wells, brown figures welling up on the page; Cazal steps to the Lectern and takes up the pen. **Hook:** Brune: "The Scarrow Note, Master Scarrow." He takes it out of his shirt. "I've brought your paper."
  - **Continuity:** the receipt spike on the desk (fixed in the reader's eye before ch 54). Where everyone stands (from Vos, ch 49).
  - **Dual surface:** "I've brought your paper" (§8 #24).
  - **Risk:** a staging chapter with no turn. Fix: the turn is internal (the reader knows he has a plan and not what it is); every object on Brune's desk gets one line.

- **Ch 54 — "Red Interest."** Day 73, night · the Undercroft · ~4,000 · set piece (climax).
  - **Purpose:** Revenge taken sober; the red by choice; the city starts to die; the Lender speaks.
  - **Entry → exit:** a debtor with his paper → a man who has killed Brune and Cazal, broken the Close, and been stopped by the thing itself.
  - **Beats:** he hands her the note; she reaches for it; he takes the receipt spike and puts it through her eye, **sober**, with a clear head; she sees it coming as a number changing: "You will be short."; Cazal's pen stops mid-name; the Tellers come; Odo cuts his own palm on the spike and lets the red come (**Red #8, by choice**); Cazal's grant covers nothing held in a hand; Odo kills him at the Lectern with his hands and a Teller's sword, and Tellers around the Wells; the First Note has no debtor at the Close: default; foreclosure (brown light, every well in Corl breathing out, people in the streets sitting down where they stand and smiling); the red stops, not by water or a blow: a word wells up on the Ledger page, *Hold*; Odo holds; Brune's body sits up with the spike in its eye. **Hook:** Brune's corpse, in her voice, in a ledger's words: "Odo Scarrow. You are weighed. You are heavy. We have terms to offer."
  - **Continuity:** self-cut left palm; a Teller's stab, left side. Brune's kill counts (the last weight); Cazal's doesn't. Cazal's note defaults (Morel dies that night).
  - **Dual surface:** "You will be short" (§8 #27).
  - **Risk:** the climax as power fantasy. Fix: the sober kill is quiet and fast; the red is ugly; the foreclosure arrives in the middle of his triumph and takes it away.

- **Ch 55 — "Paid in Full."** Day 73 night to dawn Day 74 · the Undercroft · ~4,000 · turn (resolution).
  - **Purpose:** The offer he wants; the payment he makes instead.
  - **Entry → exit:** alive and offered everything → paid in full and gone.
  - **Beats:** the Lender's offer through Brune's mouth: sign the First Note, be its debtor, the interest the red paid as it's spilled, forever, no Close, no term, all the killing he wants, balanced; and "one part of four," his daughter, walking and obedient, in his keeping: "She would walk. She would obey."; Odo wants it, the red most of all, and the scene holds long enough to hurt; he signs the First Note in his own blood (his oath broken); then tenders **payment in full**: himself; the Lender must accept; it weighs him; the red isn't counted; *Tallow Cross, 294, by sale.* Isaure and the eleven hundred. The notary at Harl. Brune, with a clear head; it's enough; *Tendered. Weighed. Received. Paid in full.*; the brown light goes out; the breathing stops; he climbs onto the iron rim of the nearest well with Wenna's receipt in his fist and goes down, and sees, for one line, the long room of shelves at the bottom. **Hook:** none. The last line of Odo's story.
  - **Continuity:** the Scarrow Note dropped on the floor. Wenna's receipt goes down with him. The First Note on the Lectern: Cazal's half-signature, Odo's in blood, *Paid in full*.
  - **Dual surface:** pays off §8 #9, #10, #11, #12, #20, #22.
  - **Risk:** (1) a cheap redemption; (2) the reader not believing he might say yes. Fix: (1) his motive is spite and refusal, not goodness; nothing is forgiven; what pays is his crimes. (2) Hold the offer; let him want it in his body; let the Lender be exact and true.

- **Ch 56 — "The Knacker."** Days 74 and 81 · Corl: the streets, the Undercroft, the Tally Stick · ~3,000 · coda. **POV: Saul Rook.**
  - **Purpose:** The world after, through a survivor who can't find the body. A shut door.
  - **Entry → exit:** a city after the Quiet Night → a cup drunk for the fen man.
  - **Beats:** morning; Rook's carts around the Counting House: about nine thousand dead, all smiling; Cazal's army leaderless and looting; Bracke's galley gone downriver at dawn; the Archprelate alive in the Undercroft, unable to speak; at noon Rook goes down: nine shafts cracked across, dry and cold; Brune with the spike in her eye; the First Note with a new name at the bottom in brown and red; his pact can find every body in Corl, and can't find the fen man's; on the floor, an old paper with brown writing he can't read (the Scarrow Note); he takes it; at the Tally Stick he uses it to light the fire; a week later (Day 81) Lieven Hellinck's barge comes up with eels and salt, the first from the Mardle since the Close; Lieven tells the story of a fen berserker on the Lode to anyone who'll listen; mentions that Frith Crane was hanged at Hennet for reiving, and that Fulmere is fine: the eels are running; Rook buys a cup of fen-fire and drinks it for Odo. **Hook:** none. The book ends.
  - **Continuity:** the only chapter not in Odo's head. Rook knows about the gate (Ledger, Day 61) and tells no one on the page. Bett alive.
  - **Dual surface:** pays off Fulmere's faces (§8 #14), Rook's pact and the collected (§8 #28), the Scarrow Note (§8 #1).
  - **Risk:** a sequel hook, a moral, or Rook explaining Odo. Fix: no hint the Lender returns; no summary of what it meant; Rook doesn't know enough to explain, and the last image is a cup.

---

## §7. Style Guide

The full rulebook is `story-bible/09-style-guide.md`; the target prose is the three voice samples in `story-bible/01-premise-and-tone.md`. Read both before every drafting session. The essentials:

- **POV and distance:** close third on Odo, single POV, ch 1-55. Ch 56 is close third on Saul Rook. The prose never knows what Odo doesn't: no "little did he know," no other minds. Other people's feelings appear only as what he sees and hears.
- **Tense:** past.
- **Dialogue:**
  - Odo talks least: short lines, unfinished, answering a different question.
  - Asymmetry: Sarrette, Quarrie and Rook talk; Odo grunts. Brune speaks in full sentences; he cuts her off.
  - Nobody explains their feelings fully or says what a scene means.
  - "Said," and attribution only where needed. Few action beats, specific ones.
  - Every major character is recognizable by voice alone (text-to-speech has no visual cues): see the voice notes in §5.
  - In-world swears, oaths and idioms only (*By the Weight; black water; arrears; paid in full; posted; go red*). Plain old swears are fine (*shit, piss, bastard, arse*).
- **Pacing:**
  - Every chapter ends on a hook: a turn, a threat or a bad decision. Never a summary.
  - Quiet scenes are needed (drink, travel, aftermath), stay brief, and change something.
  - Travel is never a map tour: every journey has a danger, a cost or a conversation that hurts.
  - Set pieces split across chapters at their turns (Lees 22-24, Kettle Ford 31-33, the archive 45-46, the Close 52-55).
  - Fights are short (most under a page of real time). The aftermath gets as much room as the fight.
- **Tone and register:** pulp classic, but dark. The surface is swagger; the floor is rot. Gallows humor and flat understatement, a few lines a chapter at most, more in the middle (Sarrette, Quarrie's head), almost none in the last five chapters. Nobody jokes about Wenna, the collected children or Tallow Cross. The book never winks. Plain Anglo-Saxon words in Odo's sections; Corlish characters (Brune, Sarrette, Cazal) can be Latinate in dialogue (the class line).
- **Sentence rhythm:**
  - Action: short sentences, fragments allowed, one action per sentence at speed; one long one to show chaos; then short again.
  - Quiet: longer, looser, the senses, a dry joke; still plain, never lyrical.
  - Aftermath: flat, exact, a list of what he finds.
  - Vary paragraph length; a one-line paragraph is a punch, not a habit.
- **Exposition:** lore comes out when a scene needs it, in a character's mouth or an object, never a narrator's lecture. A place gets no more than three sentences of introduction. One or two dominant details per scene. Smell and temperature carry the sorcery; sound carries the fights; touch carries the drink.
- **The rage (four phases):** the rise (a few physical lines); the first minute (coherent, he can still choose); the deep part (fragments, red and black, sound underwater, the coin-weight drop with each death, his laugh heard from outside, gladness shown through the body); the gap and the return (white-space break; he learns what he did by looking). The reader always knows where he is. Blackouts are ordinary unconsciousness, never memory magic. Each episode worse than the last in a specific way.
- **The drinking:** shown (the cup, the count, the coin), never narrated as "he was drunk." Every drinking scene comes near the gate and turns away. Never comedy, never a sermon. Not tied to the curse.
- **Sorcery:** wrongness first (a well breathing warm in frost, wet copper, the urge to count); quiet; cost on the page every time; nothing glows, crackles or hums; ordinary people's reactions carry the dread; the Lender's speech is ledger phrasing with no contractions.
- **Combat:** clarity first (where he is, what's in his hands, who's coming, what's around him); fixed landmarks named and renamed; no choreography dumps (two or three decisive moments); every fight changes something; wounds stay (track them); weapons at story level, never technique.
- **Content parameters (author's settings):**
  - **Violence:** explicit and graphic, with consequences. Cruelty must cost or change something; if it could be cut without loss, cut it.
  - **Sex:** four scenes (Edda Sallis ch 2, Cass Dyer ch 19, Griet Doorn ch 29, Nell Tanner ch 42). Real and dirty, explicit and physical, never romance. No love, no relationships, no love interest, no one twice, never with an ally. Adult and willing; the women set the price; each gets a want, a voice and one detail. A few hundred words to a page or two inside the chapter. Blunt words, not euphemism or purple prose.
  - **Never on the page:** sexual violence (it exists in the world's history, e.g. the sack of Tallow Cross, and is never shown or used as a device); minors anywhere near a sex scene.
  - **Children's deaths:** off the page or in one plain sentence, never spectacle.
  - **Darkness:** let a horror land for one undiluted beat, then move. The worst things (Wenna's body, the Lees default, Ebbe's death, the Quiet Night) each get one such beat.
  - **Language:** in-world and period-plain. No modern slang or therapy-speak.
- **Avoid (full lists in the style guide):**
  - AI filler: *delve, tapestry, testament, palpable, visceral, resonate, unravel, a sense of, a wave of, couldn't help but, let out a breath, time seemed to slow, the weight of [abstract]* (this book uses "weight" literally), and the rest.
  - Constructions: "not X, but Y" at most once a scene; no rhetorical question-then-answer; no "almost/nearly" hedges; vary rule-of-three; **em dashes at most one per 500 words**; ellipses at most one a scene; participle openings at most one a page; no summary last paragraphs.
  - Modern idioms: *okay, process, trauma, triggered, closure, boundaries, toxic, valid, heal, journey, reach out, kid, mom, sorry* (Odo never says it), and the rest.
  - Fantasy clichés: apostrophe names, "ancient evil stirs," prophecies, chosen ones, glowing eyes or runes, crackling energy, hooded strangers, wise wizards, elves/dwarves/orcs/dragons, raven omens, "steel sang" (nothing sings in this book), smirks, "orbs."
  - The author's hard rules: no song or sound magic, no memory magic, no cheap redemption, no "love saves him," the curse is not a blessing, no tidy cure, no evil-empire-vs-rebels.
- **Markdown conventions:**
  - One chapter per file: `manuscript/chapters/chNN.md` (two digits: `ch01.md` … `ch56.md`).
  - Each chapter file holds exactly **one** heading: `### Chapter N — Title` (the repo's heading format; e.g. `### Chapter 1 — The Lode`).
  - Part dividers: `manuscript/chapters/part-1.md` … `part-4.md`, each holding one `## Part N — Title` heading (e.g. `## Part One — The Receipt`) and nothing else, or a one-line epigraph.
  - Scene breaks: a blank line, a centered `* * *`, a blank line. (Text-to-speech reads it as a pause.)
  - Italics for written text the characters read (receipts, writs, letters, Ledger lines, bills): *one part of four*. Italics sparingly for emphasis.
  - No bold in prose. No footnotes. Plain straight paragraphs; no indentation markup.

---

## §8. Dual-Clue Ledger

Every planted element that reads one way on the surface and another later. Chapter numbers refer to §6. Status as of the plan: **R** = resolved on the page; **DU** = deliberately unresolved.

| # | Clue / element | Surface reading | Deeper reading | Introduced | Developed | Status |
|---|---|---|---|---|---|---|
| 1 | The mere-wife story of the Scarrow curse | Family legend: a fen spirit cursed Hobb's line | A lie covering a signed House note; the real mere-wife is separate and only takes the Lot | 5 | 12, 56 (the note burned) | R (ch 12) |
| 2 | "The Butcher of Tallow Cross Square"; the postern-step nightmares | A hero's name for the man who held the square in the red | He sold the postern; the red in the square came after | 16 | 17, 21, 26, 30, 34, 45 | R (ch 30, 45) |
| 3 | Hild: "You're always late" / "Don't tell me where it came from" | A sister's bitterness about an absent brother and his money | She knew the forty crowns were blood money and never asked; it raised Wenna and paid for Ebbe's letters | 4, 5 | 30 | R (ch 30) |
| 4 | The coin-weight drop in his chest with each red death | A sensation of the curse | Interest being paid to the Lender, kill by kill | 1 | 6, 15, 26, 27 | R (ch 27) |
| 5 | The grey-nailed girl who gives Ebbe water | A kindness in a hospital corridor | Her face on the first Dun, because Odo's killing of Isaure collected her | 22 | 24 (dies) | R (ch 28) |
| 6 | Isaure: "You're not sick, my duck. You're owed." | A blind saint's riddle | She knows him by what he owes: he's a debtor come for her, not a patient, and she lets him go | 22 | 23 | R (ch 24) |
| 7 | Counting to forty; stopping at thirty-nine | A drunk's tic | The forty steps from postern to well on the night he sold the gate; at the end he climbs all forty-one Moot Steps | 3 | 21, 41 | R (ch 52) |
| 8 | Doucette's unopened satchel | Loot from the dead | Brune's letter: let the father run | 24 | 25 | R (ch 27) |
| 9 | Sarrette: "Everything hangs on Thibaut's paper" | A drunk notary's bitterness | The First Note is the Lender's charter; closing it shuts every door | 12 | 43, 50 | R (ch 55) |
| 10 | House maxim: "Paid in full is the only door out" | A creditor's threat | The Rule of Full Payment: the one term the Lender can't refuse, and the ending | 12 | 43 | R (ch 55) |
| 11 | The receipt: *one part of four* | A cruel bureaucratic mark | A count of Hobb's living line; the last part pays more than the note | 4 | 11 (*two parts*), 37 (spoiled part), 55 | R (ch 55) |
| 12 | His sober kills (sluice reiver, Ostler's men, Lisle, Isaure) | A hard man doing hard work | Weight: the only coin the Lender counts at the end; Brune is the last weight | 8, 9, 11 | 24, 38, 45 | R (ch 55) |
| 13 | Ebbe's bared teeth at the blackmouth's blood | Fear and fever | The red rising in the fourth generation, worse than Odo's | 7 | 24 | R (ch 24, 37) |
| 14 | The faces of Fulmere (Cobb, Tibb, Gyth) | Local color; hostile neighbors | The Scarrow Note's collateral, ~240 lives; Ebbe sells his uncle for them; "safe once the note is paid" | 5 | 35, 38 | R (ch 56: the eels are running) |
| 15 | Sarrette never drinks water or goes near a well | A drunk's superstition | Wells are doors; after Lees any well can be | 10 | 25, 27 | R (ch 28) |
| 16 | Tellers killed in fights | Enemy soldiers | Debtors whose families die the night they do | 15 | 37, 46 | R (ch 38) |
| 17 | Almonry paper paying the army; "It's chartered" | Ordinary war finance; a devout woman's line | The House sits in every war and the Margravine trades with the thing she claims to burn | 19 | 20 | R (ch 33-34) |
| 18 | The Margravine wanting the Butcher in front; the reserve "holding the west bank" | A commander using her best shock-man | She has sold him to the House for the Wardmarch | 20 | 29, 31 | R (ch 33-34) |
| 19 | "The Butcher hid" at the pit-dogs | Cowardice | Stillness, the only thing that holds the red; the bravest thing he does | 18 | 26 (fails), 37 (refused) | R (ch 37) |
| 20 | Perrin: "a man heavy enough"; "a debtor signs in his own blood" | A dying boy's wistful talk | The mechanism of the ending: sign, then pay in full with weight | 43 | 45, 50 | R (ch 55) |
| 21 | Brune: his figures "don't change" / "Your figures are unchanged" | A taunt: he can't escape the sum | His decision is already made and her sight can't read intent | 47 | 49 | R (ch 54) |
| 22 | The charcoal arithmetic on the wall, scraped off | Brooding | He is adding his weight and planning the Close | 48 | — | R (ch 55) |
| 23 | Quarrie's head stays silent in the ditch | Luck | Quarrie keeps his bargains; he wants to die more than he wants the House to win | 39 | 44, 45 | R (ch 46) |
| 24 | "I'll come." / "I've brought your paper." | Surrender | True, and the cover for killing her | 47 | 53 | R (ch 54) |
| 25 | Bett Hollis, the widow who asks no questions | Background | Her note burns in the archive fire; a Dun comes for her | 41 | 46 | R (ch 51) |
| 26 | The Ford-Father's cracked stone face | Old ruin | The lid that was broken to open the Wells; the Nine Wells crack and run dry at the end | 44 | — | R (ch 56) |
| 27 | Brune: "You will be short." | A dying accountant's certainty | She's wrong; killing her was the last weight he needed | 54 | — | R (ch 55) |
| 28 | Rook's pact finds every body | A grim trade gift | It can't find the collected, and can't find Odo | 39 | 44 | DU (where Odo is: the reader glimpses the shelves, ch 55; Rook never knows) |

---

## §9. Production Assumptions

- **Trim size:** 6 × 9 in. At ~175,000 words this runs roughly 560-620 pages in print; 6 × 9 keeps the spine and page count sane. (5.5 × 8.5 would push past 700 pages.)
- **Manuscript file convention:** one file per chapter, `manuscript/chapters/ch01.md` … `ch56.md`; order lives in `manuscript/manifest.md` (never rename files to reorder). Part dividers `part-1.md` … `part-4.md` go in the manifest before ch 1, 15, 29 and 43.
- **Planned assembly order:**
  ```
  manuscript/front/01-title.md
  manuscript/front/02-copyright.md
  manuscript/front/03-dedication.md
  manuscript/front/04-epigraph.md
  manuscript/chapters/part-1.md
  manuscript/chapters/ch01.md … ch14.md
  manuscript/chapters/part-2.md
  manuscript/chapters/ch15.md … ch28.md
  manuscript/chapters/part-3.md
  manuscript/chapters/ch29.md … ch42.md
  manuscript/chapters/part-4.md
  manuscript/chapters/ch43.md … ch56.md
  manuscript/back/01-acknowledgments.md
  manuscript/back/02-author-note.md
  ```
- **Front matter:**
  - **Title page:** *Red Interest*, author name.
  - **Copyright:** standard notice (author fills in name and year; also set `title`, `author` and `rights` in `manuscript/metadata.yaml`).
  - **Dedication:** the author's call; leave as a placeholder until they write it.
  - **Epigraph:** suggested in-world, the House maxim: *"Paid in full is the only door out." (Maxim of the Almonry of Nine Wells)*. The author may replace it.
- **Back matter:**
  - **Acknowledgments:** the author's to write.
  - **Author note:** optional, the author's call.
- **Images, tables, footnotes, appendices:** none in the manuscript. No map, glossary or dramatis personae in the book by default (the bible has them; the author can choose to add a map or a pronunciation list later). No footnotes.
- **EPUB and PDF:** generated by `scripts/build.sh` (pandoc) from the manifest and `manuscript/metadata.yaml`. Build after each movement to catch formatting problems early (one heading per file, scene-break rendering).

---

## §10. Quality Gates

Every chapter must pass all six before it counts as done.

1. **Scene circuit check** (`writing-fractal-scene-architect`): every scene completes a circuit of change; the chapter's exit state differs from its entry state as planned in §6; the chapter ends on its hook.
2. **Character hierarchy check** (`writing-character-hierarchy`): Odo dominant; tier-2 talkers talk without taking the scene; tier-4 figures get a want, a voice and one detail and no more; no minor character promoted by accident; Bett never a sex scene.
3. **Prose suppression check** (`writing-prose-suppression`): banned words and constructions swept (style guide lists, §7); em dashes ≤ 1 per 500 words; no modern idioms; no summary last paragraph; no named emotions where the body can show them.
4. **Editorial pass** (`.ai/rules/editorial-pass.md`):
   - **Narratologist:** structure, pacing, hook, scene order, the red's escalation step.
   - **Psychologist:** Odo's state (drunk, hungover, dry, sober by choice) consistent and credible; grief, withdrawal and violence rendered without therapy-speak or wallowing.
   - **Consistency auditor:** day, place, wounds, money, gear, who-knows-what checked against `story-bible/10-continuity-tracker.md`.
5. **Blueprint continuity:** the chapter matches §6 (purpose, entry → exit, beats, continuity, hook), and its word count is **between 2,000 and 4,000**. Any deviation is intentional and logged (see §12).
6. **Handoff entry and canon mutation check:** `CHANGELOG_AI.md` handoff entry written with the canon mutation check **PASS** (or a logged, author-approved change), and `MEMORY.md` updated if a durable fact changed.

---

## §11. Risk Review

**Story risks**
- **Odo too repellent to follow.** Mitigation: keep his want (Wenna) and his humor on the page, let the reader enjoy what he's good at, and give him lines he won't cross that hold.
- **The ending reads as redemption.** Mitigation: his motive is spite and refusal, nothing is forgiven, and what pays is his crimes, said plainly in ch 55.
- **The reader doesn't believe he might take the Lender's offer.** Mitigation: the red is shown as the best feeling he has ever had in every episode, and ch 55 holds the offer long enough to hurt.
- **Brune flattens into a villain.** Mitigation: her sum is right, she collected her own son, and she never lies to him.

**Pacing risks**
- **Movement II drags between Lieven and Lees (16-21).** Mitigation: every chapter there has a new pressure (dry, pit-dogs, Sedgebrook's appetite, the Margravine's deal, Tallow Cross) and a hook toward Lees.
- **Movement IV's quiet chapters (47-50) stall before the Close.** Mitigation: each one changes his knowledge or refuses a temptation, and the clock (Brune's five-day bill, Cazal at the gate) runs under them.
- **Set pieces feel rushed or bloated at 4,000 words.** Mitigation: split at the turns as planned (Lees 22-24, Kettle Ford 32-33, the archive 45-46, the Close 53-55).
- **Chapters come in under 2,000.** Mitigation: add a real beat from the outline's material (aftermath, the road, a conversation), never padding.

**Reader-confusion risks**
- **The debt system feels like homework.** Mitigation: rules arrive as threats to someone (Hild at Harl, the letter, Fulmere), never as lectures, and §4's quick reference keeps the drafting agent consistent.
- **Red blackouts lose the reader.** Mitigation: fragments always carry a landmark, and the return shows what he did.
- **The POV break at ch 56 jars.** Mitigation: Rook is established as a talker and a witness from ch 39, and the coda opens on his name and his carts.
- **Why Odo doesn't just die to spite the House.** Mitigation: ch 38 makes the cost explicit: dying anywhere but a door kills Fulmere.

**Continuity risks**
- **Day count and travel times drift.** Mitigation: each chapter heading in §6 carries its Day; check the master timeline in the tracker every session.
- **Wounds, money and gear drift (the long axe, the gully knife, the falchion, coin balances).** Mitigation: the inventory tables in `10-continuity-tracker.md` are checked in gate 4.
- **Who knows what leaks early (the gate, Fulmere as collateral, Full Payment).** Mitigation: the "Who knows what" table is checked before any dialogue reveal.
- **Red episode numbering or escalation repeats.** Mitigation: the spacing table at the end of the outline; every red names its specific escalation.

**Sensitivity risks** (author's settings, not gates)
- **Sex reads as romance, or as degrading props.** Mitigation: the four scenes follow the style guide (adult, willing, priced, each woman a person with her own business, nothing tender, nothing that fills him).
- **Children's deaths become spectacle.** Mitigation: one plain sentence, every time.

**Production risks**
- **Length overshoots or undershoots the 150k-200k range.** Mitigation: log each chapter's word count in the handoff; after each movement, compare against the §2 table and adjust the next movement's chapters inside 2,000-4,000.
- **Heading or file-format errors break the build.** Mitigation: one `### Chapter N — Title` heading per file, part files with one `##` heading, and a test build after each movement.

---

## §12. Stage 2 Drafting Instructions

- **Tool and model:** draft in Claude Code (or an equivalent agentic setup) using the strongest long-context model available to you. Use a fresh session per chapter so each chapter gets the full context budget.
- **Session startup (every chapter):**
  1. Read `AGENTS.md`, `MEMORY.md`, the top entry of `CHANGELOG_AI.md`, and the writing rules in `.ai/rules/`.
  2. Read this blueprint's §6 entry for the chapter, plus the chapters on either side.
  3. Read the chapter's entry in `story-bible/08-plot/SPOILERS-chapter-outline.md`, `story-bible/09-style-guide.md`, and the voice samples in `story-bible/01-premise-and-tone.md`.
  4. Check `story-bible/10-continuity-tracker.md` for the Day: wounds, money, gear, who knows what.
  5. Read the previous chapter's last two pages so the new one picks up its hook.
  6. State the selected agent team (default: `writing-fractal-scene-architect`, `writing-character-hierarchy`, `writing-prose-suppression`, `marketing-book-co-author`; editorial: `academic-narratologist`, `academic-psychologist`, `marketing-narrative-consistency-auditor`).
- **Continuity across sessions with `CHANGELOG_AI.md`:** every session ends with a full handoff entry at the top: the chapter drafted, its word count, the gate results, any deviation from §6, any new minor fact (a tavern's name, a minor character's detail), and the next chapter's hook to pick up.
- **Using `MEMORY.md`:** record only durable facts: drafting progress (last chapter done, running word count per movement), author preferences, and any author-approved canon change. Not chapter summaries.
- **Drafting order:** sequential, ch 1 → ch 56. One chapter = one file = one session = one commit. Add each chapter (and each part divider when its movement starts) to `manuscript/manifest.md` in the same commit.
- **Quality gate procedure per chapter:**
  1. Plan the scenes (fractal scene architect) and the cast tiers (character hierarchy) before writing.
  2. Draft the chapter into `manuscript/chapters/chNN.md`.
  3. Run the prose-suppression sweep and fix.
  4. Run the editorial pass (narratologist, psychologist, consistency auditor) and fix.
  5. Count words (2,000-4,000); check the hook; check the one-heading rule.
  6. Write the handoff with the canon mutation check, update the manifest and `MEMORY.md`, commit.
  7. After the last chapter of each movement, run `scripts/build.sh` and a movement-level consistency audit.
- **If a chapter departs from the blueprint:**
  - **Small** (a beat reordered, a line of dialogue moved, a minor character renamed, length within range): allowed; log it in the handoff and, if it's a fact, in the continuity tracker.
  - **Significant** (a chapter split or merged, an event moved between chapters, anyone's fate, knowledge timing, or rule changed): stop, write up the proposed change with its knock-on effects across later chapters, and get the author's approval before drafting further. Then update the bible (`decisions-log.md`, the outline, the tracker) and this blueprint in the same session.
  - **Never** change on your own: the ending, Odo's lines and which he breaks, who dies and when, the Rule of Weight or Full Payment, the content parameters, or the author's hard rules.

---

## Author approval

- [ ] Blueprint reviewed
- [ ] Changes requested and made
- [ ] **Blueprint approved — Stage 2 cleared**

Author sign-off: [Your name / date]
