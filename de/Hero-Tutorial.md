# Helden-Tutorial: Java und Bedrock

**Sprache:** [English](../Hero-Tutorial.md) · [Türkçe](../tr/Hero-Tutorial.md) · [Español](../es/Hero-Tutorial.md) · [Português (BR)](../pt-br/Hero-Tutorial.md) · **Deutsch** · [Русский](../ru/Hero-Tutorial.md) · [简体中文](../zh-cn/Hero-Tutorial.md)

[Zurück zur Startseite](../README.md) (der Rest des Wikis ist auf Englisch)

Diese Seite führt dich von einer frischen Installation bis zum Spielen mit deinem eigenen Helden. Teil 1 ist Minecraft **Java Edition** (Fabric, NeoForge oder Forge; Minecraft 26.3, 26.4, 1.21.1 oder 1.20.1): Dort baust du Helden im Spiel nur mit der Maus. Teil 2 ist Minecraft **Bedrock Edition**: Dort spielst du Helden mit dem Add-on.

Im Spiel sind die Studio-Menüs auf Englisch; diese Anleitung nennt die Knöpfe genauso in **Fettschrift**.

| | Java Edition (Mod 2.1.1) | Bedrock Edition (Add-on 1.1.1) |
|---|---|---|
| Neuen Helden im Spiel bauen | Ja: MVHC Studio (F8) | Nein: Bedrock-Heropack als Dateien erstellen (Teil 2, Schritt 6) |
| Mit Helden spielen | Ja | Ja: die sechs Beispielhelden |
| Kräfte, HUD, Fähigkeitenbaum | Ja | Ja |

> **Das Bedrock-Add-on ist noch ein früher Stand.** Rechne mit Fehlern und Ecken und Kanten, und melde bitte jedes Problem auf der CurseForge-Seite.

---

## Teil 1: Java Edition

### 1. Installation

1. Installiere **Minecraft 26.3 oder 26.4** (Fabric Loader 0.20.1+ mit Fabric API oder NeoForge, Java 25), **1.21.1** (Fabric mit Fabric API, NeoForge oder Forge, Java 21) oder **1.20.1** (Fabric mit Fabric API oder Forge, Java 17).
2. Lege die Multiverse-Heroes-Core-Jar (und unter Fabric die Fabric API) in `.minecraft/mods/`.
3. Starte das Spiel und öffne eine **Einzelspielerwelt**.

Die Mod bringt keine Helden mit: Du baust sie selbst. Wie, erklärt der Rest dieses Teils.

### 2. Einfachen Modus öffnen

Drücke **F8**. Das Studio öffnet **Mein Held** (My Hero, einfacher Modus): sechs Karten, die **Fertig** (Ready) werden, sobald sie fertig sind. Die 3D-Vorschau rechts zeigt deinen Helden, während du ihn änderst. Hier musst du weder JSON schreiben noch Knoten anfassen. Seit 2.1.1 ist der einfache Modus auf Deutsch; in Klammern steht der englische Name für ältere Versionen.

![Einfacher Modus: sechs Karten und Live-3D-Vorschau](../images/tutorial/java_simple_mode.jpg)

### 3. Karte 1: Name & Farbe (Name & Color)

Gib den Namen des Helden ein und wähle seine Hauptfarbe.

### 4. Karte 2: Aussehen (Appearance)

Wähle eines von drei Aussehen:

- **Dein eigener Skin:** Der Held nutzt deinen Minecraft-Skin.
- **PNG importieren:** eine 64×64-Skin-Datei.
- **Selbst malen:** öffnet den Pixel-Editor. **Mirror** malt beide Seiten gleichzeitig, **Guide** zeigt, welcher Teil der Textur zu welchem Körperteil gehört, und die zwei Ebenen (Basis und Überzug) eignen sich für eine Jacke oder eine Maske.

![Pixel-Editor mit Spiegel, Körperteil-Hilfe, Ebenen und 3D-Vorschau](../images/tutorial/java_pixel_editor.jpg)

### 5. Karte 3: Anzug & Items (Suit & Items)

Füge Anzugteile hinzu: Helm, Brustpanzer, Hose und Stiefel. **Erst das Tragen des Anzugs macht den Spieler zu deinem Helden**, also füge mindestens ein Teil hinzu. Jedes Teil bekommt ein eigenes Symbol, das du ebenfalls malen kannst.

### 6. Karte 4: Kräfte (Powers)

Wähle die fertigen Kraftkarten, die du möchtest. Für eine neue Kraft öffnest du **Power Recipe** und wählst vier Karten:

1. **Comes from (Ursprung):** Hand, gehaltener Gegenstand, Boden oder Augen.
2. **Shape (Form):** Strahl, Ring um dich, Projektil, Kegel oder Explosion vor dir.
3. **Motion (Bewegung):** sofort, fliegt, zielsuchend oder Umlaufbahn.
4. **Effect (Wirkung):** Schaden, Rückstoß, Betäubung, Feuer oder Selbstheilung.

Klicke auf eine Karte, um sie zu ändern (Rechtsklick geht zurück). Stelle dann Farbe, Schaden, Abklingzeit und Reichweite ein und drücke **Apply recipe**.

![Power Recipe: vier Karten ergeben eine spielbare Kraft](../images/tutorial/java_power_recipe.jpg)

### 7. Karte 5: Kreativ-Tab (Creative Tab)

Wähle, in welchem Kreativ-Tab dein Anzug und deine Gegenstände erscheinen. Ziehe die Gegenstände in die gewünschte Reihenfolge. Du kannst weitere Tabs hinzufügen und jedem einen Namen und ein Symbol geben.

![Kreativ-Tab-Editor](../images/tutorial/java_creative_tabs.jpg)

### 8. Karte 6: Testen (Try It)

Die letzte Karte prüft, ob alles bereit ist. Drücke **Speichern & anziehen** (Save & Wear Suit): Das Paket wird in `.minecraft/mvhc/<dein Paket>/` gespeichert, sofort in die Welt geladen und dir der Anzug angezogen. **Nur speichern** (Save Only) speichert, ohne ihn anzuziehen.

### 9. Spiel deinen Helden

Das Heldenpanel erscheint oben links mit Leben, Energie, deinen Kraftkarten und ihren Tasten sowie den eigenen Leisten des Helden.

![Helden-HUD-Panel](../images/tutorial/java_hud.jpg)

| Taste | Aktion |
|---|---|
| **R F C X V** | Kräfte 1 bis 5 |
| **B** | Kraftliste: welche Kraft auf welcher Taste liegt |
| **[** | Kraftset wechseln |
| **]** | Fähigkeitenbaum |
| **\\** | Heldenauswahl |
| **F7** | HUD-Designer |
| **F8** | MVHC Studio |
| **F9** | Fotomodus |

Alle Tasten lassen sich unter Optionen → Steuerung ändern. Helden ohne Anzug kannst du auch in der **Heldenauswahl** (`\`) wählen.

![Heldenauswahl](../images/tutorial/java_hero_select.jpg)

### 10. Weiter geht's

- **Hero Wizard** (F8 → **Wizard**): Starte mit einem von sechs Archetypen (fliegende Energie, Tempo, Tank, Kämpfer, Elementarist, Technik) und erhalte mit wenigen Klicks einen spielbaren Helden.

  ![Hero Wizard](../images/tutorial/java_wizard.jpg)

- **Expertenmodus** (Knopf **Experte**, Expert): Jede Kraft ist ein Knotengraph. Verbinde *Key pressed* → *Punch* → *Particles* → *Play sound*, und du hast eine Bewegung. Siehe [MVHC Studio](../MVHC-Studio.md) und [Node Reference](../Node-Reference.md).

  ![Knoten-Editor](../images/tutorial/java_node_editor.jpg)

- **Von Hand:** Ein Heropack ist ein Ordner mit JSON-Dateien. [Your First Hero](../Your-First-Hero.md) baut denselben Helden im Texteditor.
- **Teilen:** Dein Paket ist ein normaler Ordner in `.minecraft/mvhc/`. Packe ihn als Zip oder exportiere ein versiegeltes `.mvhcpack` (siehe [Sharing and Pack Protection](../Sharing-and-Protection.md)).
- **Etwas stimmt nicht?** Führe `/mvhc issues` aus: Es nennt Datei und Grund. Nach dem Bearbeiten von Dateien von Hand: F8 → **Reload** (oder **Strg+R** oder `/mvhc reload`).

---

## Teil 2: Bedrock Edition

### 1. Add-on installieren

1. Lade **MultiverseHeroesCore-Bedrock-1.1.1.mcaddon** im Tab **Files** auf CurseForge herunter. Du brauchst Minecraft Bedrock **1.26.60 oder neuer**.
2. Öffne die Datei. Minecraft startet und importiert das Verhaltens- und das Ressourcenpaket.
3. Erstelle eine Welt (oder bearbeite eine), öffne **Verhaltenspakete** und aktiviere **Multiverse Heroes Core**. Das Ressourcenpaket kommt mit.
4. Schalte Cheats ein, wenn du `/give` oder Operator-Befehle nutzen willst. Im Kreativmodus kommst du am einfachsten an die Anzüge.

Beim Betreten erklärt ein **Controls**-Bildschirm die Steuerung (mehr in Schritt 4).

### 2. Einen Anzug holen

Das Bedrock-Add-on enthält sechs Helden: **Aegis Drone, Astral Weaver, Solar Sentinel, Storm Monk, Titan Vanguard** und **Volt Strider**. Suche im Kreativinventar nach dem Namen des Helden, um seine Anzugteile zu finden.

![Suche im Kreativinventar: der Storm-Monk-Anzug](../images/tutorial/bedrock_inventory.jpg)

### 3. Werde zum Helden

Zieh die Anzugteile an, die der Held braucht, oder lass das Menü das erledigen:

1. Führe **`/mvhc:menu`** aus. Der Bildschirm **Hero Equipment** zeigt alle Helden.
2. Klicke einen Helden an. Rechts siehst du seine Werte und welche Anzugteile du hast (zum Beispiel *Equipped: 0 / 4 required*).
3. Drücke **Wear from inventory**. Sobald alle Teile angelegt sind, steht beim Helden **Current hero**.

![Hero Equipment: einen Helden wählen](../images/tutorial/bedrock_menu.jpg)

![Alle vier Teile angelegt: Storm Monk ist der aktuelle Held](../images/tutorial/bedrock_menu_worn.jpg)

### 4. Steuerung

Add-ons können keine neuen Tasten anlegen, deshalb nutzen die Kräfte die normale Steuerung:

| Eingabe | Aktion |
|---|---|
| Mit leerer Hand schlagen (ohne etwas zu treffen) | Gewählte Kraft einsetzen |
| Schleichen + schlagen | Nächste Kraft wählen |
| Zweimal schleichen | Gewählte Kraft einsetzen (beim zweiten Mal halten für gehaltene Kräfte) |
| In der Luft springen | Sprungkraft des Helden |
| `/mvhc:act p1` … `/mvhc:act p9` | Kraft 1 bis 9 einsetzen |
| `/mvhc:act next` | Nächste Kraft wählen |
| `/mvhc:menu` | Heldenmenü |
| `/mvhc:skills` | Fähigkeitenbaum |

Tipp: Lege `/mvhc:act p1` … `p5` in den Tastatureinstellungen des Spiels auf die Makrotasten, dann hast du Krafttasten wie unter Java.

![Der Controls-Bildschirm im Spiel](../images/tutorial/bedrock_controls.jpg)

### 5. Spielen

Das Heldenpanel zeigt dein Leben, die Kraftkarten (die gewählte ist hervorgehoben) und die Leisten des Helden, etwa **Chi** bei Storm Monk.

![Storm Monk setzt Palm Strike ein, mit Heldenpanel](../images/tutorial/bedrock_hud_power.jpg)

Weitere Befehle: `/mvhc:skills` (Fähigkeitenbaum), `/mvhc:photo` (Fotomodus), `/mvhc:accessibility reduce_motion on` (ruhigere Bildschirmeffekte). Die vollständige Liste steht unter [Commands and Settings](../Commands-and-Settings.md).

### 6. Eigene Helden auf Bedrock

Seit Add-on 1.0.4 kannst du auf Bedrock eigene Heropacks erstellen und laden, ganz ohne Java. Ein Bedrock-Heropack ist ein eigenes Add-on (ein Verhaltenspaket und ein Ressourcenpaket) und nutzt dasselbe Helden-JSON wie Java. Starte mit der Vorlage und folge [Bedrock Heropacks](../Bedrock-Heropacks.md). Was auf Bedrock funktioniert und was sich noch von Java unterscheidet, steht unter [Bedrock Parity](../Bedrock-Parity.md).

### Fehler melden

Das Bedrock-Add-on ist noch ein früher Stand. Wenn etwas kaputtgeht, melde es bitte auf der CurseForge-Seite mit deiner Bedrock-Version, dem Helden und der Kraft, die du benutzt hast, und was passiert ist. Ein Screenshot hilft sehr.
