# TripletDesk: Student Annotator Manual

Welcome to the project! Your job as an annotator is to help reconstruct **archaeological contexts in high-altitude environments** (like Chomolungma / Mt. Everest) from **non-archaeological historical sources**—expedition diaries, published memoirs, gear lists, newspaper articles, letters, and oral histories.

Because we cannot easily excavate at 8,000 meters, these texts are our primary evidence for **what objects, camps, and bodies were on the mountain, what condition they were in, who carried or left them, and what happened to them over time.**

This manual explains both **how to use TripletDesk** and **why we annotate things the way we do**, so your decisions stay consistent even when texts are messy or contradictory.

---

## 1. Four Big Ideas Before You Start

Before you tag your first sentence, keep these four rules in mind:

1. **You are recording *claims* (“Factoids”), not deciding absolute truth.**
   Historical sources exaggerate, misremember, and disagree. If Source A says *“three oxygen cylinders were cached at Camp VIII”* and Source B says *“no oxygen remained at Camp VIII,”* **do not pick a winner.** Record both claims with their witnesses, dates, and quotes.
2. **Who *wrote* it ≠ who *annotated* it ≠ who *witnessed* it.**
   * **Annotator:** You! (Set your name or initials at the top right.)
   * **Witness / Attributed To:** The historical person or source making the claim (e.g., *Tenzing Norgay*, or *Capt. John Hunt*).
3. **One real-world thing can have many names (and two different things can share one name).**
   *“South Col”* and *“the highest col”* are two **mentions** of one **Canonical Entity**. Conversely, *“Camp IV”* in 1953 and *“Camp IV”* in 1996 might be two *different* physical camps that share the same label. We resolve aliases together and keep homonyms apart.
4. **Brokenness and change over time are central data.**
   In contemporary archaeology, **empty, frozen, crushed, abandoned, buried, and repurposed** objects tell us how people actually behaved under extreme stress. We record **Condition** on each *mention* in a passage so a tent’s 1953 `intact_functional` state isn’t erased when a 1960 account finds it `collapsed_destroyed`.

---

## 2. Quick-Start Checklist (Every Session)

1. **Set your Annotator ID:** On the **`Annotate`** tab, look at the top right and type your initials or handle into **`Annotator:`** (for example, `jsmith`).
2. **Check for a yellow backup banner:** If you migrated an older v2 workspace and see a yellow migration bar, review any duplicate entities first before clicking **`Confirm v3 & Clear v2 Backup`**.
3. **Back up at the end of every session:** TripletDesk stores your work locally inside your browser (not on a cloud server). Before closing down for the day—or before switching computers—click **`Export Data`** → **`Workspace Bundle (.json)`** → **`Download`** and save a copy to your project folder.

---

## 3. Step-by-Step Workflow

### Step 1: Load a Source Document (`Annotate` Tab)

1. Click **`Add .txt / .md`** to upload a transcript or text file, or click **`New Note`** to paste text directly.
   * *Note:* Loading a new file **adds** it to your workspace dropdown; it does **not** erase your other documents.
2. Fill out the **Source Metadata Bar** right below the top controls:
   * **Title:** Clear short title (e.g., *Hunt 1953 Diary — May 26*).
   * **Author / narrator:** Who wrote or spoke this source.
   * **Source date:** When the document was written/published (e.g., `1953-05-26` or `c. 1933`).
   * **Source kind:** Pick the closest match (`diary_or_log`, `published_memoir`, `oral_history`, `press_report`, `logistics_manifest`, `medical_or_scientific`, `correspondence`, `photo_or_map_caption`, `secondary_synthesis`, or `other`).
   * **Default epistemic stance:**
     * `Firsthand observation` — eyewitness writing about what they directly saw/did.
     * `Administrative / logistics` — gear manifests, inventory lists, radio logs.
     * `Secondhand / hearsay` — reporting what *someone else* said or rumored.
     * `Retrospective account` — memoirs/interviews recorded years later.
     * `Unspecified` — when you aren’t sure yet.

> **Need to fix a typo in the text?** Click **`Edit Text`**, make your correction, and click **`Save & Re-Anchor`**. TripletDesk automatically checks the words surrounding every tag so annotations move cleanly to their new position. If a phrase appears twice and TripletDesk isn’t sure which one you meant, a yellow **Ambiguous** alert will appear—simply click the passage button you intended.

---

### Step 2: Tag Entities & Record Their Condition

1. **Highlight or double-click** any meaningful phrase in the **Source Document** (you can also highlight a smaller phrase inside an already-tagged phrase—for example, `"South Col"` inside `"Camp VIII on the South Col"`).
2. A **blue floating bar** pops up at the bottom of your screen:
   * **First, set `Condition` (if the passage mentions one):**
     Leave as `Unspecified` if the text says nothing about physical state, or choose:
     * `Intact / Functional` · `Full / Stocked` · `Depleted / Empty`
     * `Damaged / Worn` · `Broken / Failed` · `Collapsed / Destroyed`
     * `Abandoned / Discarded` · `Cached / Stashed` · `Repurposed / Modified`
     * `Buried / Frozen` · `Scattered / Displaced` · `Removed / Recovered`
   * **Second, check if this entity *already* exists:**
     Look at **`Resolve to existing canonical entity`** and type a few letters. If `"the ridge camp"` refers to the `"Camp VIII"` you already tagged earlier (even in another document!), click `Camp VIII` instead of making a duplicate. TripletDesk will automatically save `"the ridge camp"` as an alias of `Camp VIII`.
   * **Otherwise, create a new Canonical Entity:**
     Click one of the 17 **Entity Type** buttons.

#### Entity Type Cheat-Sheet (Tricky Distinctions)

| If the text mentions… | Choose this Type | Why? |
| :--- | :--- | :--- |
| An individual climber, guide, or journalist | `person` | Individual living or historical actor. |
| `"the Sherpas"`, `"icefall doctors"`, `"support team"` | `labor_group` | Keeps collective labor teams visible instead of erasing them into a single leader. |
| Alpine Club, expedition committee, newspaper | `organization` | Institutional bodies and sponsors. |
| `"Camp VIII"`, `"Advance Base Camp"`, `"bivouac"` | `camp` | Specific occupation or staging sites. |
| `"South Col"`, `"Western Cwm"`, `"Khumbu Glacier"` | `location` | Natural landforms and geographic places. |
| `"Geneva Spur route"`, `"Southeast Ridge"` | `route` | Named climbing lines or trails. |
| Fixed ropes, ladders, bridges, anchors, huts | `infrastructure` | Built or installed semi-permanent structures. |
| Oxygen bottles, tents, stoves, crampons, radios | `materiel` | Portable gear and equipment. |
| Rations, tea, chocolate, kerosene, cooking fuel | `food` | Consumables and fuel provisions. |
| Empty wrappers, scrap metal, human waste, trash | `waste_or_refuse` | Items explicitly framed as refuse or debris scatters. |
| Deceased climber bodies or burial remains | `human_remains` | Biological remains—kept separate from living `person` actors. |
| Memorial cairns, plaques, chortens, markers | `memorial` | Built commemorative monuments (separate from `human_remains`). |
| `"7,900 meters"`, `"14 cylinders"`, `"-30°C"` | `measurement` | Quantities, elevations, weights, temperatures. |
| Blizzard, gale, avalanche, serac fall, crevasse | `environmental_condition` | Weather and physical mountain hazards. |
| Frostbite, snow blindness, HAPE, exhaustion | `medical_condition` | Physical/medical trauma or illness. |
| `"May 26, 1953"`, `"1924"`, `"Earlier"` | `date` | Explicit dates, years, or relative time words. |

#### Adding Condition Notes or Manual Entities
* **Adding a detail note:** On the right-hand **Document Mentions** panel, click the small pencil icon (`✎`) on any chip to update its `Condition` or type a short **`Condition note`** (e.g., `"valve iced shut"`, `"spliced into fixed line"`).
* **Entity not in the text?** Use the form at the bottom of **Document Mentions** (`Add unanchored/manual phrase...`) to add an implied entity without a highlight. You can still link manual entities into factoids.

---

### Step 3: Connect Two Entities into a Factoid

1. **Drag** a Subject entity chip (either in the document text or in the right-hand palette) and **drop** it onto an Object entity chip. *(Or **click** Subject, then **click** Object.)*
2. The **Record Factoid Assertion** window opens. Fill it out top to bottom:
   * **Subject ↔ Object:** Double-check direction! Use the **`⇄` Swap** button if you dragged backwards (e.g., `Camp VIII → established → Tenzing` should be swapped to `Tenzing → established → Camp VIII`).
   * **Predicate:** Start typing or pick from the list.
     * **`Schema match` (green):** Recommended predicate for those two entity types.
     * **Yellow warning (“Similar existing predicate found”):** Stop and reuse the existing term! Never create `located_in` or `situated at` when `located in` already exists—synonym sprawl breaks graph analysis.
     * If you genuinely need a new relation, check **`Add rule (...) to Schema`** (or discuss with your project lead first).
   * **Polarity:**
     * **`Affirmed`:** The source states this is true/happened.
     * **`Denied`:** The source explicitly states this did *not* happen or was *absent* (e.g., *"No oxygen cylinders were cached at Camp VIII"* → `oxygen cylinders — cached at → Camp VIII` marked **`Denied`**).
     * **`Uncertain`:** Hedged, rumored, or speculative (*"possibly reached the col"*, *"reputedly abandoned"*).
   * **Witness / Attributed To:** Defaults to the document’s author. **Change this** if the text is quoting someone else (e.g., if Hunt’s book says *"Tenzing reported that the tent was torn"*, set `Attributed To` to `Tenzing Norgay`).
   * **Claimed Time & ISO Dates (`Start` / `End`):**
     * **Claimed Time (Text):** Human-readable timing from the passage (e.g., `"Week 2, May 1953"` or `"earlier that morning"`).
     * **ISO Start / End (`YYYY`, `YYYY-MM`, or `YYYY-MM-DD`):** **Fill this in whenever you know the approximate calendar window.** If a tent is recorded at `Camp III` from `1953-05-01` to `1953-05-07` and at `Camp IV` from `1953-05-08` to `1953-05-14`, ISO dates tell TripletDesk that **the tent moved**—not that the sources contradict each other!
   * **Verbatim Quote:** TripletDesk automatically extracts the sentence(s) covering both entities (smart enough not to cut off at `"Mt."`, `"Capt."`, or `"27,000 ft."`). Only trim or edit if the auto-quote grabbed an unrelated neighboring clause.

---

### Step 4: Clean Up & Resolve Entities (`Entities` Tab)

Visit the **`Entities`** tab periodically to keep your corpus clean:
* **Merge duplicates:** Check the boxes next to two or more entries that refer to the same real-world thing (for instance, `"Tenzing"` and `"Tenzing Norgay"`, or items listed under **Suggested Duplicate Entity Merges**) and click **`Merge`**. All aliases, mentions, and factoids combine automatically.
* **Made a mistake merging?** Click the **`Undo`** button in the amber top strip immediately, **or** open the entity in the right-hand inspector, find the mis-assigned mention in **Observed States & Mentions Across Sources**, and click **`Split`** to break it back out into its own canonical entity (essential for homonyms like two different `"Camp IV"`s in different decades!).
* **Browse by condition:** Use the **`All conditions`** filter to inspect every `broken_failed`, `abandoned_discarded`, or `repurposed_modified` item across your entire corpus.

---

### Step 5: Check Your Work (`Validation` Tab)

Before finishing a document or exporting data, open **`Validation`** and clear any red or amber issues:

1. **Anchor Integrity Alerts:** Fix any `ambiguous` or `broken` quotes caused by text edits.
2. **Predicate Consolidation Suggestions:** If you accidentally created a near-duplicate predicate (`carried up` vs. `carried`), click **`Merge`** to standardize it.
3. **Audit Table Filters:** Filter by **`Violations`** (`Type mismatch`) or **`Unregistered`** predicates:
   * Click a suggested blue **`Use <predicate>`** button to fix a wrong predicate, click **`✎`** to swap Subject/Object or edit, or click **`Add Rule`** if the schema legitimately needs that connection.
4. **Source Contradictions & Disputes:**
   * **`CONTRADICTION` (red):** One source *affirms* and another *denies* the same claim (or asserts two different locations at overlapping dates).
   * **`DISPUTE` (amber):** One source *affirms* (or *denies*) while another is *uncertain*.
   * **Action:** Verify you entered the polarities and ISO dates accurately—**do not delete valid opposing testimony!** If the two claims actually happened on different weeks or years, add ISO `Start`/`End` dates to each factoid and the false conflict will disappear automatically.

---

## 4. Saving, Backing Up & Exporting (`Export Data`)

Click **`Export Data`** in the top-right header whenever you need to back up or share your work:

| Export Tab | When to Use It | Important Notes |
| :--- | :--- | :--- |
| **Workspace Bundle (`.json`)** | **Daily backups** or handing work to a supervisor/teammate. | Lossless! Saves all documents, mentions, conditions, aliases, schema, and factoids. Re-import via `Import .json` on the `Annotate` tab. |
| **Factoids JSONL (`.jsonl`)** | Downstream Python / SQLite / network analysis. | One complete factoid per line with quotes, witnesses, stances, and verification flags. |
| **JSON-LD (`CRM/FPO`)** | Linked Open Data / semantic web repositories. | Maps entities and factoids to CIDOC-CRM (`E13`, `E20`, `E21`, `E22`, `E53`, `E55`, `E39`, `E31`) and FPO with separate queryable polarity & quote fields. |
| **AmpliGraph CSV (`.csv`)** | Training Knowledge Graph Embeddings (KGE). | See projection rules below. |

### Why AmpliGraph CSV Has Extra Controls
Machine learning embedding models assume every row in a flat CSV is a **true positive fact**.
* In **`Flat Canonical` mode**, TripletDesk **never exports `Denied` claims** (otherwise the model would learn that absent gear was present!) and excludes `Uncertain` claims by default.
* If you *want* embeddings to learn from negations and uncertainty, switch to **`Polarity-Qualified` mode**, which automatically includes all polarities as `affirmed::predicate`, `denied::predicate`, and `uncertain::predicate`.
* You can also filter by **Document**, **Epistemic Stance**, or **Date** to compare different viewpoints (for example, training one embedding on *logistics/firsthand* logs and another on *memoirs/press*).
* If you check **`Project observed entity conditions`**, TripletDesk emits `(entity, "has condition", condition)` rows strictly from your filtered documents and warns you that condition chronology is flattened in a static CSV.

---

## 5. Common Mistakes to Avoid

* **Mistake 1: Tagging a whole clause as one entity.**
  Tag `"Tenzing Norgay"` (`person`) and `"Camp VIII"` (`camp`) separately—don’t tag `"Tenzing Norgay established Camp VIII"` as one giant entity.
* **Mistake 2: Leaving `Attributed To` blank or wrong on quoted speech.**
  If a journalist writes *"Sherpa X claimed the cache was empty,"* the witness is **Sherpa X** (and stance is `secondhand_or_hearsay`), not just the journalist.
* **Mistake 3: Putting `Denied` claims in `Affirmed` with a negative predicate like `"did not find"`.**
  Keep the predicate positive (`cached at`, `carried`, `located in`, `recovered`) and set **Polarity = `Denied`**. That way, TripletDesk can automatically detect contradictions against sources that *affirm* the same predicate!
* **Mistake 4: Creating a new Canonical Entity for every mention of `"South Col"`.**
  Always check **`Resolve to existing canonical entity`** in the floating bar first.
* **Mistake 5: Forgetting ISO dates when an object or camp moves.**
  If an expedition moves tents or gear from Camp II to Camp III over two weeks, add `ISO Start` and `ISO End` dates so the Validation tab recognizes **movement** instead of flagging a **contradiction**.

---

## 6. Further Info: Factoids, AmpliGraph & Archaeological Knowledge Graphs

If you are curious about the research traditions and computational methods behind TripletDesk, these concepts and readings explain how your annotations connect to the bigger picture.

### A. Factoids & Source-Centered Historical Modeling
* **What is a factoid?** Originally developed by digital humanists at King’s College London (for projects like the *Prosopography of Anglo-Saxon England* and *The People of Medieval Scotland*), a **factoid** is a structured assertion representing a *spot in a source* that says something about people, places, or things. Rather than forcing historians to resolve every disagreement up front into one “official” story, the factoid approach binds every claim to its witness and source so competing interpretations stay transparent.
* **Why it matters for textual/historical archaeology:** Non-archaeological texts are partial and uneven. Reifying claims as factoids prevents “triplet soup”—mixing rumors, retrospective memoirs, and primary inventories into one undifferentiated bucket—and lets researchers query *who claimed what, when, and on what authority*.
* **Key Readings:**
  * King’s College London, *Factoid Prosopography* (About & Ontology): <https://www.kcl.ac.uk/factoid-prosopography/about> and <https://www.kcl.ac.uk/factoid-prosopography/ontology>
  * Michele Pasin & John Bradley (2015), *"Factoid-Based Prosopography and Computer Ontologies: Towards an Integrated Approach"*, *Digital Scholarship in the Humanities* 30(1): 86–97 (<https://doi.org/10.1093/llc/fqt037>)
  * William J. Turkel (2026), *"Knowledge Graphs, Semantic Search, and Factoids" (Parts 1 & 2)*:
    * Part 1: <https://williamjturkel.net/autonomous-history-hacks/posts/20261220-knowledge-graphs-semantic-search-and-factoids-part-1.html>
    * Part 2: <https://williamjturkel.net/autonomous-history-hacks/posts/20261221-knowledge-graphs-semantic-search-and-factoids-part-2.html>

### B. Knowledge Graphs & Ontologies in Archaeology
* **What is a Knowledge Graph?** A knowledge graph represents information as a directed, labeled network of **entities** (nodes) and **relationships** (edges), governed by an **ontology** (a shared rulebook defining what types of things exist and how they can connect).
* **Why Archaeology Needs Ontologies (CIDOC-CRM & CRMarchaeo):** Archaeological interpretation depends on *context*—where an object lay, what deposit surrounded it, what natural or human event disturbed it, and how it was documented.
  * **CIDOC-CRM** is the international ISO standard ontology for cultural heritage, built around *events*, *actors*, *places*, and *observations* rather than isolated object catalogs.
  * **CRMarchaeo** extends CIDOC-CRM specifically for stratigraphic formation, excavation, and physical modification processes (similar to a formal semantic version of a Harris Matrix).
* **Contemporary Archaeology of “Impossible” Places:** Projects like *The Archaeology Impossible Project* (<https://archaeologyimpossible.github.io>) adapt space-archaeology and contemporary-archaeology methods to extreme environments like Chomolungma. We treat historical texts, logistics, and discarded materiel as an archaeological assemblage revealing human adaptation under duress, brokenness, and labor inequalities.
* **Key Readings:**
  * *The Archaeology Impossible Project*: <https://archaeologyimpossible.github.io>
  * CIDOC-CRM & CRMarchaeo Specifications (ICS-FORTH / CIDOC CRM SIG): <https://cidoc-crm.org/sites/default/files/cidoc_crm_version_7.1.3.pdf> and <https://cidoc-crm.org/sites/default/files/CRMarchaeo_v2.1.1%28site%29.pdf>

### C. AmpliGraph & Knowledge Graph Embeddings (KGE)
* **What is AmpliGraph?** Created by Luca Costabello and colleagues at Accenture Labs Dublin, **AmpliGraph** is an open-source Python library (built on TensorFlow) for **Knowledge Graph Embeddings (KGE)**.
* **How KGE Works (in plain language):** AmpliGraph takes a 3-column CSV of `(subject, predicate, object)` statements and trains a machine-learning model (such as `TransE`, `DistMult`, `ComplEx`, `HolE`, or `RotatE`) that maps every entity and relation into a high-dimensional geometric space. Entities that play structurally similar roles sit near one another, allowing researchers to:
  * **Predict missing links** (e.g., suggesting unrecorded connections between camps, actors, and gear),
  * **Cluster entities** by latent structural behavior, and
  * **Spot structural anomalies or near-duplicates** across large corpora.
* **AmpliGraph in Archaeology & Heritage Research:** In *The New Organigram Project*, digital archaeologists **Graham et al.** used AmpliGraph on statements extracted from newspapers, auction catalogs, and public leaks to model networks in the illicit antiquities trade and surface hidden provenance patterns. That same workflow—careful textual extraction → disciplined schema → clean KGE projections—is what we're doing here.
* **Key Readings:**
  * AmpliGraph Documentation & Repository: <https://docs.ampligraph.org> (<https://doi.org/10.5281/zenodo.2595043>)
  * Donna Yates & Shawn Graham (2023), "Reputation laundering and museum collections: patterns, priorities, provenance, and hidden crime", *International Journal of Heritage Studies* (method section detailing *The New Organigram Project* and AmpliGraph) https://www.tandfonline.com/doi/full/10.1080/13527258.2023.2284740
  * Shawn Graham, Yates D, El-Roby A, Brousseau C, Ellens J, McDermott C. "Relationship Prediction in a Knowledge Graph Embedding Model of the Illicit Antiquities Trade". *Advances in Archaeological Practice*. 2023;11(2):126-138. https://doi.org/10.1017/aap.2023.1

