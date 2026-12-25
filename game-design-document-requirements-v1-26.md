# Game Design Document (GDD) & Anforderungsspezifikation

Da die Zielplattform noch offen ist (Godot/GDScript oder C#/.NET), ist dieses Dokument **engine-agnostisch** aufgebaut. Es enthält alle exakten Datenmodelle, Formeln, Balancing-Werte, Freischaltbedingungen und Zustandslogiken aus `main_4.js` (Version 1.26, Save-Version 2), sodass das Spiel 1:1 neu implementiert werden kann.

---

## 1. Game Design Document (GDD)

### 1.1 Überblick & Kernschleife

* **Genre:** Postapokalyptisches Idle-/Incremental-Aufbauspiel mit Echtzeit-Wetteranbindung und Text-Events.
* **Setting:** Jahr 2045 nach Klimakollaps, Ressourcenkriegen und Pandemie. Der Spieler baut eine kleine Überlebendengruppe zu einer verteidigungsfähigen Stadt aus.
* **Kernschleife (Core Loop):**
  1. Ressourcen manuell sammeln (`+1` pro Klick) oder passiv im **1-Sekunden-Tick** produzieren.
  2. **Gebäude** errichten, um Einkommen pro Sekunde (`/s`) zu generieren.
  3. **Verbesserungen (Improvements)** bauen, um Lagerkapazitäten und Verteidigungskraft zu erhöhen.
  4. **Progression-Meilensteine** erreichen, um Strom, Zivilisation (Forschung/Verwaltung), Militär, Expeditionen und Verteidigung freizuschalten.
  5. Auf **Wetterbedingungen** und **zeitgesteuerte Events** reagieren, um Engpässe (Hunger, Durst, Stromausfall) und Angriffe zu überstehen.

### 1.2 Ressourcen & Kapazitäten

Alle Ressourcen starten mit einem Basis-Maximum von `100` (Ausnahme: `defensePower` hat kein Maximum).

| ID | Anzeigename | Startwert | Basis-Max | Besonderheit |
| :--- | :--- | :---: | :---: | :--- |
| `food` | Food | 10 | 100 | Basisverbrauch (`0.05/s`, ab 35 Trailern `0.15/s`). |
| `water` | Water | 10 | 100 | Basisverbrauch (`0.05/s`, wetterabhängig). |
| `scrap` | Scrap | 0 | 100 | Normale Ressource. |
| `wood` | Wood | 0 | 100 | Normale Ressource, Brennstoff für Generatoren. |
| `electronics` | Electronics | 0 | 100 | Normale Ressource. |
| `meds` | Medical Supplies | 0 | 100 | Wird bei Grippe-Events konsumiert. |
| `electricity` | Electricity | 0 | 100 | Ab 15 Trailern sichtbar. Speicher = Batteriekapazität. |
| `researchPoints` | Research Points | 0 | 100 | Ab 55 Trailern sichtbar. |
| `adminPoints` | Administrative Points | 0 | 100 | Ab 55 Trailern sichtbar. |
| `weapons` | Weapons | 0 | 100 | Militär-Freischaltung erforderlich. |
| `soldiers` | Soldiers | 0 | 100 | Militär-Freischaltung erforderlich. |
| `defensePower` | Defense Power | 0 | – | Statisch berechnet (kein `/s`-Zuwachs). |

### 1.3 Progression & Freischaltbedingungen (Gating)

* **Strom (`hasUnlockedElectricity`):** $\ge 15$ `trailer`. Schenkt sofort **+2 `generator`**.
* **Erhöhter Nahrungsverbrauch (`hasIncreasedFoodConsumption`):** $\ge 35$ `trailer` $\rightarrow$ `foodConsumptionRate = 0.15`.
* **Zeitgesteuerte Events (`hasUnlockedTimedEvents`):** $\ge 50$ `trailer`.
* **Zivilisation (`hasUnlockedCivilization`):** $\ge 55$ `trailer` (schaltet `school`, `townhall`, `apartmentComplex`, `waterSupplySystem`, Forschung & Verwaltung frei).
* **Batterie-Upgrades (`hasUnlockedBatteries`):** $\ge 25$ `generator`.
* **Militär (`hasUnlockedMilitary`):** $\ge 15$ `apartmentComplex` UND $\ge 15$ `townhall`.
* **Flusspumpe (`hasUnlockedRiverPump`):** $\ge 20$ `apartmentComplex` UND $\ge 30$ `waterSupplySystem`.
* **Expeditionen (`hasUnlockedExpeditions`):** $\ge 5$ `armory` UND $\ge 5$ `barracks`.
* **Wasserkraft (`hasUnlockedWaterPower`):** $\ge 15$ `apartmentComplex` UND ($> 100$ `solarpanel` UND $> 100$ `windmill`) *oder* ($> 200$ `solarpanel` UND $> 200$ `windmill` UND $> 200$ `lightWindmill`).
* **Großer Wohnkomplex (`hasSeenBAPUnlock`):** $\ge 35$ `apartmentComplex` UND `hasUnlockedWaterPower`.
* **Verteidigungskraft (`hasUnlockedDefensePower`):** $\ge 15$ `armory` UND $\ge 15$ `barracks` UND $\ge 5$ `bigApartmentComplex`.

### 1.4 Gebäude (Buildings)

Alle Gebäude sind unbegrenzt baubar, sofern nicht anders angegeben (`maxAmount: 1`). Kauf erfolgt in 1er-, 10er-, 100er- oder 1000er-Schritten (All-or-Nothing-Prüfung).

| ID | Kosten | Produktion (/s) | Verbrauch (/s) | Freischaltung / Limit |
| :--- | :--- | :--- | :--- | :--- |
| `garden` | wood: 10, scrap: 5 | food: 0.1 | – | Start |
| `waterCollector` | wood: 15, scrap: 10 | water: 0.2 | – | Start |
| `scrapcollector` | wood: 20 | scrap: 0.1 | food: 0.02 | Start |
| `lumberyard` | scrap: 15 | wood: 0.15 | food: 0.03 | Start |
| `tinkerer` | scrap: 35 | electronics: 0.05 | food: 0.02, elec: 0.05, scrap: 0.02 | Start |
| `trailer` | scrap: 10, elec.: 15, food: 25 | scrap: 0.05 | food: 0.02 (+0.2 Strom im Budget) | Start |
| `medlab` | wood: 25, scrap: 40, elec.: 15, water: 25 | meds: 0.02 | food: 0.03 | Start |
| `generator` | wood: 50, scrap: 30, elec.: 20 | electricity: 0.25 | wood: 0.5 | `hasUnlockedElectricity` |
| `lumberjackcamp` | wood: 150, scrap: 230, elec.: 60 | wood: 0.35 | elec: 0.05, food: 0.05, water: 0.01 | Start |
| `gatherers` | wood: 250, scrap: 330, elec.: 10 | wood: 0.18, elec: 0.12, scrap: 0.32 | elec: 0.05, food: 0.3, water: 0.2 | Start |
| `pigfarm` | wood: 550, scrap: 230 | food: 0.45 | water: 0.75 | Start |
| `solarpanel` | elec.: 550, scrap: 330 | electricity: 0.35 | – | Start (Tag & Wolken) |
| `windmill` | elec.: 350, scrap: 530 | electricity: 0.25 | – | Start (Wind $> 3\text{ m/s}$) |
| `lightWindmill` | elec.: 250, scrap: 300 | electricity: 0.1 | – | Start ($1.5 < \text{Wind} \le 6$) |
| `desal` | elec.: 350, scrap: 530, wood: 200 | water: 0.45 | elec: 0.02 | Start |
| `school` | wood: 550, scrap: 230, elec.: 250 | researchPoints: 0.25 | elec: 0.05 | `hasUnlockedCivilization` |
| `townhall` | elec.: 650, scrap: 1330, wood: 900 | adminPoints: 0.02 | elec: 0.05 | `hasUnlockedCivilization` |
| `apartmentComplex` | elec.: 250, scrap: 1230, wood: 1400 | scrap: 0.05, wood: 0.05, elec: 0.05 | elec: 0.15, food: 0.15, water: 0.05 | `hasUnlockedCivilization` |
| `waterSupplySystem` | elec.: 550, scrap: 2530, wood: 800 | water: 0.85 | elec: 0.15 | `hasUnlockedCivilization` |
| `armory` | elec.: 850, scrap: 2230, wood: 2400 | weapons: 0.02 | elec: 0.25, wood: 0.08, scrap: 0.15, elec.: 0.04 | `hasUnlockedMilitary` |
| `barracks` | elec.: 350, scrap: 2530, wood: 2170 | soldiers: 0.02 | elec: 0.15, food: 0.4, water: 0.05 | `hasUnlockedMilitary` |
| `expeditionHQ` | elec.: 2250, scrap: 4530, wood: 7170 | – | elec: 1.65 | `hasUnlockedExpeditions`, **max 1** |
| `waterFromTheRiver` | elec.: 1550, scrap: 4530, wood: 1300 | water: 1.25 | elec: 0.35 | `hasUnlockedRiverPump` |
| `powerFromTheRiver` | elec.: 4550, scrap: 7530, wood: 4300 | electricity: 3.25 | – | `hasUnlockedWaterPower` |
| `scrapHunters` | elec.: 3550, scrap: 2530, wood: 1300 | scrap: 0.85 | food: 0.4, water: 0.25, elec: 0.25 | `hasUnlockedWaterPower` |
| `hugeFarm` | scrap: 4530, wood: 5300, water: 1590 | food: 1.35 | water: 0.85, elec: 0.25 | `hasUnlockedWaterPower` |
| `technicianHub` | elec.: 5000, scrap: 3450, wood: 5210 | electronics: 2.35 | elec: 0.75, scrap: 0.25 | WaterPower & $\ge 25$ `apartmentComplex` |
| `bigApartmentComplex` | elec.: 3000, scrap: 16450, wood: 12210 | scrap: 0.85, elec: 0.75 | elec: 0.75, food: 0.60, water: 0.40 | WaterPower & $\ge 35$ `apartmentComplex` |
| `armyQuarter` | elec.: 12320, scrap: 26120, wood: 21510 | soldiers: 0.04 | elec: 0.75, food: 0.60, water: 0.40 | $\ge 65$ `bigApartmentComplex` & $\ge 75$ `barracks` |
| `cityCouncil` | elec.: 12650, scrap: 29330, wood: 14900 | adminPoints: 0.05 | elec: 0.35 | $\ge 65$ `bigApartmentComplex` & $\ge 75$ `townhall` |
| `specialForcesHQ` | elec.: 32650, scrap: 39330, wood: 42900 | soldiers: 0.08 | elec: 0.85 | $\ge 15$ `armyQuarter` & $\ge 15$ `cityCouncil` |
| `fieldMedicAcademy` | wood: 25500, scrap: 45210, elec.: 15490 | `-10%` Expeditionsverluste | – | $\ge 1$ `expeditionHQ` & $\ge 5$ `specialForcesHQ`, **max 1** |
| `masterLoggers` | elec.: 7900, scrap: 38150, wood: 25230 | wood: 1.85 | elec: 0.95, food: 0.80, water: 0.30 | $\ge 100$ `lumberjackcamp` & $\ge 25$ `bigApartmentComplex` |
| `cattleRanch` | elec.: 12270, scrap: 32045, wood: 51760 | food: 1.5 | elec: 1.35, water: 1.35 | $\ge 200$ `pigfarm` & $\ge 35$ `bigApartmentComplex` |

### 1.5 Verbesserungen (Improvements)

| ID | Kosten | Effekt (pro Einheit) | Strom/s | Freischaltung |
| :--- | :--- | :--- | :---: | :--- |
| `silo` | wood: 75, scrap: 80 | food Max +125 | – | Start |
| `watertanks` | wood: 50, scrap: 50 | water Max +50 | – | Start |
| `scrapyard` | wood: 35, water: 80 | scrap Max +55 | – | Start |
| `woodpile` | wood: 35, scrap: 15 | wood Max +85 | – | Start |
| `safehouse` | wood: 35, water: 80 | electronics Max +25 | – | Start |
| `upgradeBatteries` | elec.: 50, scrap: 75 | electricity Max +25 | – | `hasUnlockedBatteries` |
| `medicineCabinet` | wood: 250, scrap: 375 | meds Max +45 | – | Start |
| `library` | elec.: 200, scrap: 550, wood: 560 | researchPoints Max +125 | – | `hasUnlockedCivilization` |
| `filingCabinet` | elec.: 600, scrap: 1550, wood: 960 | adminPoints Max +75 | – | `hasUnlockedCivilization` |
| `readStrategyBooks` | researchPoints: 550 | soldiers Max +25 | – | `hasUnlockedMilitary` |
| `extendArmory` | wood: 2950, scrap: 3375 | weapons Max +25 | – | `hasUnlockedMilitary` |
| `storageFacilities` | wood: 2550, scrap: 3940 | wood, food, water, scrap, elec. Max +1000 | – | Start |
| `defenseTurrets` | scrap: 4500, elec.: 2700 | defensePower +0.05 | 0.02 | `hasUnlockedDefensePower` |
| `militaryAcademy` | wood: 5550, scrap: 9940, research: 500 | weapons, soldiers Max +300 | – | $\ge 15$ `extendArmory` & $\ge 15$ `readStrategyBooks` |
| `electricFence` | scrap: 9500, elec.: 5700 | defensePower +0.15 | 0.15 | $\ge 40$ `defenseTurrets` |
| `undergroundStorage` | scrap: 12500, wood: 25315 | wood, food, water, scrap, elec. Max +7000 | 0.15 | $\ge 100$ `storageFacilities` |
| `largeBatteries` | elec.: 500, scrap: 750 | electricity Max +250 | – | $\ge 75$ `upgradeBatteries` |
| `extraLargeBatteries` | elec.: 2000, scrap: 3000 | electricity Max +1000 | – | $\ge 75$ `largeBatteries` |
| `ultraLargeBatteries` | elec.: 20000, scrap: 30000 | electricity Max +10000 | – | $\ge 75$ `extraLargeBatteries` |

### 1.6 Forschung (Researches)

Jede Forschung ist wiederholbar (`amount` erhöht sich; Effekte werden multiplikativ gestapelt). Kauf in 1er- oder 10er-Schritten.

* `improveGardens` (wood 200, water 350, research 75): `garden` food $\times 1.01$.
* `improveWaterCollectors` (wood 300, scrap 125, research 85): `waterCollector` water $\times 1.01$.
* `improveLumberYard` (wood 450, scrap 250, research 90): `lumberyard` wood $\times 1.01$.
* `enforceSavingMindset` (research 225, admin 150): Alle Verbräuche $\times 0.99$.
* `improveGenerators` (wood 550, scrap 750, research 240): `generator` electricity $\times 1.01$.
* `improveLumberjackCamp` (wood 34250, scrap 12350, research 950): `lumberjackcamp` wood $\times 1.01$ (sichtbar ab 300 `lumberjackcamp`).
* `improveMasterLoggers` (wood 44250, scrap 32350, research 1250): `masterLoggers` wood $\times 1.01$ (sichtbar ab 50 `masterLoggers`).

---

## 2. Exakte Spielmechaniken & Formeln

### 2.1 Stromsystem & Generatoren

* **Tagzeit:** `06:00 <= Stunde < 21:00` (lokale Systemzeit).
* **Solar-Effizienz (`cloudCover`):**
  * `0`: 100 % | `<= 25`: 90 % | `<= 50`: 75 % | `<= 84`: 50 % | `> 84`: 8 %. Bei Nacht: 0 %.
* **Wind:**
  * `windmill`: aktiv wenn `windSpeed > 3`.
  * `lightWindmill`: aktiv wenn `1.5 < windSpeed <= 6`.
* **Stromverbrauch:** Summe aus `(building.amount * building.consumes.electricity)` + `(improvement.amount * improvement.consumes.electricity)` + `(trailer.amount * 0.2)`.
* **Automatische Generator-Regelung:**
  * Hysterese / Umschaltverzögerung: `GENERATOR_TOGGLE_DELAY_SEC = 5`.
  * Holz-Horizont: `GENERATOR_WOOD_HORIZON_SEC = 5`.
  * Ziel-Ladefenster für freie Batteriekapazität: `BATTERY_CHARGE_WINDOW_SEC = 30`.
  * Holzverbrauch pro Generator: `0.5 * consumptionModifier` pro Sekunde.
* **Blackout-Schaltung:** Fällt `electricity <= 0`, wird `electricityConsumersDisabled = true` (alle stromabhängigen Gebäude stoppen). Erholung erst, wenn `electricity >= totalElectricityConsumed` (für den aktuellen Tick) und `> 0`.
* **Batterielaufzeit:** Bei Defizit `stored / (consumption - production)`, sonst $\infty$.

### 2.2 Überlebens-Drosselung (Hunger / Durst)

* Wenn `food <= 0` und Nettoänderung `< 0`: `foodShortageActive = true`.
* Wenn `water <= 0` und Nettoänderung `< 0`: `waterShortageActive = true`.
* **Produktionsmultiplikatoren:**
  * `food`: `0.75` bei `foodShortage`, sonst `1.0`.
  * `water`: `0.75` bei `waterShortage`, sonst `1.0`.
  * Alle anderen Ressourcen: `0.75` wenn **beide** aktiv sind, `0.85` wenn **einer** aktiv ist, sonst `1.0`.

### 2.3 Verteidigungskraft (Defense Power)

$$
\text{baseDefense} = \begin{cases} \frac{2 \cdot \text{soldiers}}{10} & \text{wenn } 2 \cdot \text{soldiers} \le \text{weapons} \\ \frac{2 \cdot \text{soldiers} - \text{weapons}}{10} & \text{sonst} \end{cases}
$$

$$
\text{defensePower} = \max\left(0, \text{baseDefense} + \sum (\text{improvement.amount} \cdot \text{improvement.raisesBy})\right)
$$

### 2.4 Wetter-System

* API-Abfrage alle 5 Minuten (OpenWeatherMap, `units=metric`). Fallback-Koordinaten bei Geolocation-Fehler: `47.88, 12.42` (Chiemsee).
* **Effekte:**
  * `temp > 30`: Wasserverbrauch +20 % (`1.2`).
  * `temp < 5`: Nahrungsproduktion -10 % (`0.9`).
  * `condition == "Rain"`: Wasserproduktion +15 % (`1.15`).
  * `condition == "Clear"`: Holzproduktion +10 % (`1.1`).
  * `condition == "Snow"`: Nahrung, Wasser, Holz -5 % (`0.95`).

### 2.5 Zeitgesteuerte Events & Angriffe

* Prüfung alle 5 Minuten (`300.000 ms`), nur wenn kein Event aktiv ist und keine Benachrichtigung offen ist.
* Ist seit dem letzten `communityAttack` $\ge 1$ Stunde vergangen (und `hasUnlockedDefensePower && soldiers > 0`), wird `communityAttack` erzwungen.
* **Event-Typen:** `consumeResource`, `productionModifier`, `addResource`, `removeResource`, `communityAttack` (mit drei Defense-Power-Stufen: `<50`, `<=200`, `>200` sowie `bigAttack` ab `defensePower > 400` mit Stufen `<500`, `<1000`, `>=1000`).

### 2.6 Expeditionen

Nur eine aktive Expedition gleichzeitig. Der Spieler sendet 10 %, 50 % oder 90 % von `min(floor(soldiers), floor(weapons))`. Einheiten und Waffen werden sofort abgezogen und Überlebende nach Ablauf gutgeschrieben.

* `scavenging`: Kosten (admin 250, food 800, water 1200), Dauer 4 Min.
  * 12 % leer ausgegangen | 58 % Ressourcen ohne Kampf | 15 % Ressourcen + Kampf (bis 15 % Verlust) | 15 % Niederlage (bis 55 % Verlust).
* `pillage`: Kosten (admin 450, food 1200, water 1600), Dauer 10 Min.
  * 33 % Ressourcen + 2–28 % Verlust | 34 % Bestechung ohne Kampf | 33 % Totalverlust.
* **Field Medic Academy:** Reduziert Verluste mit Faktor `0.9`.

---

## 3. Funktionale & Nicht-Funktionale Anforderungen (für Godot / C#)

### 3.1 Architektur-Empfehlung (Engine-agnostisch)

Für eine saubere Umsetzung in **C# (.NET / Godot C#)** oder **GDScript** sollte das Spiel strikt in drei Schichten getrennt werden:

1. **Data / Definitions (`Definitions.cs` / JSON / Resources):** Unveränderliche Stammdaten für Ressourcen, Gebäude, Verbesserungen, Forschungen, Events, Expeditionen und Achievements.
2. **Simulation / Core (`GameSimulation.cs`):** Reiner, zustandsbehafteter Service ohne UI-Abhängigkeiten. Enthält `Tick(double deltaSeconds)`, `PurchaseBuilding(id, count)`, `PurchaseImprovement(id, count)`, `StartExpedition(id, percent)`, `CalculateProductionRates()`, `CalculateElectricity()`, `CheckAchievements()`.
3. **UI / Presentation (`GameUI`):** Reagiert nur auf Events/Signale (`StateUpdated`, `NotificationRequested`, `AchievementUnlocked`).

### 3.2 Funktionale Anforderungen (FR)

* **FR-01 (Game Loop):** Fixer Tick-Timer (1.0 s). Während ein Notification-Modal sichtbar ist, pausiert die Simulation; die pausierte Zeit wird beim Schließen auf `activeEvent.startTime` addiert.
* **FR-02 (Ressourcen- & Budgetberechnung):** Echtzeit-Berechnung von Netto-Raten (`/s`) pro Ressource inklusive einer detaillierten Aufschlüsselung (Produzenten/Verbraucher) für die Budget-Ansicht.
* **FR-03 (Bulk-Kauf):** Atomare All-or-Nothing-Prüfung für 1x, 10x, 100x und 1000x Käufe. Beim Kauf müssen alle übersprungenen Schwellenwerte/Unlocks exakt wie beim Einzelkauf ausgelöst werden.
* **FR-04 (Persistenz & Save-Versionierung):**
  * Save-Format v2 als JSON-Objekt `{ "version": 2, "gameState": { ... } }`.
  * Abwärtskompatibilität zu ungekapselten v1-Saves.
  * **Keine Offline-Progression:** Beim Laden werden `lastTick` und ggf. ungültige `lastSaved`-Werte auf `now` normalisiert.
  * **Idempotente Neuberechnung:** Lagerkapazitäten (`recalculateStorageCapacities`) und Wetter-/Event-Effekte (`restoreSavedEffects`) werden beim Laden frisch aus den Definitionsdaten rekonstruiert (da Funktionen nicht serialisiert werden).
  * **Import/Export:** Validierung aller Datentypen, Limits (`maxAmount`) und IDs vor dem Überschreiben des laufenden Spielstands.
  * Auto-Save alle 60 Sekunden.
* **FR-05 (Event-Log & Achievements):**
  * Ringpuffer für die letzten **200** Log-Einträge mit Zeitstempel.
  * Achievement-Prüfung alle **10 Sekunden** mit Tier-Anzeige (1–3 Sterne) und sofortiger Auszahlung von Ressourcen- oder Gebäude-Belohnungen.
* **FR-06 (Wetter-Integration):** Asynchroner HTTP-Client mit Timeout, Retry nach 5 s und Fallback auf feste Koordinaten. *Wichtig:* API-Key nicht im Client-Code hartcodieren, sondern über Config/Umgebungsvariable laden oder optional abschaltbar machen.

### 3.3 Hinweise zur Migration in Godot oder C#

* **Wichtige Bug-Vermeidung aus dem Originalcode:**
  * In `main_4.js` werden `electricity`, `researchPoints`, `adminPoints`, `weapons` und `soldiers` sowohl auf oberster Ebene als auch in `resources[id]` gespeichert. **In der Neuimplementierung nur eine Single Source of Truth (`resources[id]`) verwenden.**
  * In `tick()` wurden `soldiers` und `adminPoints` teilweise doppelt verbucht (einmal über `calculateProductionRates` und einmal im Zivilisations-Block). **Produktion für jede Ressource nur an genau einer Stelle berechnen.**
  * Das Achievement `youLoveRedTape` hat im Original dieselbe Bedingung wie `theWarrior` (`soldiers >= 7500`). Bei Bedarf beibehalten oder im Balancing anpassen.
  * Den `API_KEY` für OpenWeatherMap aus Sicherheitsgründen aus dem Quellcode entfernen und konfigurierbar machen.