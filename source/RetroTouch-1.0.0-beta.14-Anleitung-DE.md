# RetroTouch 1.0.0-beta.14 — Einbau- und Bedienungsanleitung

## 1. Was RetroTouch ist

RetroTouch ist eine Touch-Overlay-Bibliothek für Android-Spiele. Sie liegt über der vorhandenen
`View`, `SurfaceView`, `GLSurfaceView`, SDL-Fläche oder einem JNI-gesteuerten Renderer. RetroTouch
übernimmt Darstellung, Multitouch, Layout-Editor und Speicherung. Das Spiel behält seine eigene
Eingabelogik und ordnet die abstrakten RetroTouch-Rückmeldungen seinen bestehenden Tasten, Achsen
oder nativen Funktionen zu.

Unterstützt werden Android 4.1 (API 16) bis Android 16 (API 36), ohne Laufzeitabhängigkeiten und
ohne AndroidX-Zwang. RetroTouch steht unter der MIT-Lizenz.

Die Beta wurde in Breathless mit gleichzeitigem Laufen, Drehen und Schießen, eingerastetem RUN,
Menüsteuerung und Controller-Erkennung auf echter Hardware erprobt. Als nächste Engines folgen
Unreal und Unreal Tournament 99.

## 2. Aufgabenteilung

RetroTouch übernimmt:

- echtes Multitouch anhand der Android-Pointer-IDs;
- bis zu 16 Buttons, zwei Bewegungssticks, zwei Look-Flächen und zwei digitale Steuerkreuze;
- normalisierte Layouts für unterschiedliche Seitenverhältnisse;
- getrennte Layouts für `GAMEPLAY` und `NAVIGATION`;
- den Modus `OFF` mit vollständig durchgereichten Touch-Ereignissen;
- Layout-Editor und Speicherung pro Spiel;
- optionale, vom Spiel vorgegebene Farben;
- einen optionalen zweiten Analogstick mit eigener Rückmeldung;
- optionales gleichzeitiges FIRE und LOOK;
- Erkennung vorhandener Hardware-Controller.

Das Spiel übernimmt:

- verfügbare Aktionen und Beschriftungen;
- optional die Farben von Buttons, Sticks und Steuerkreuzen;
- Standardpositionen der Bedienelemente;
- Zuordnung der Callbacks zu Java, JNI, SDL oder der Engine-Eingabequeue;
- Auswahl des aktuellen Overlay-Modus;
- Spielregeln wie den RUN-Doppeltipp;
- regelmäßige Controller-Prüfung, falls Touch bei vorhandenem Controller verschwinden soll.

## 3. AAR einbinden

`RetroTouch-1.0.0-beta.14.aar` hierhin kopieren:

```text
app/libs/retrotouch.aar
```

Im `build.gradle` des App-Moduls ergänzen:

```groovy
dependencies {
    implementation files('libs/retrotouch.aar')
}
```

Keine RetroTouch-Javaquellen zusätzlich in das Spiel kopieren. Die kleine spielspezifische Bridge
bleibt Teil des Spiels. Bei einem kompatiblen Update muss dadurch nur die AAR ersetzt und das Spiel
neu gebaut werden.

## 4. RetroTouch über die Spielansicht legen

Eine `FrameLayout`-Wurzel verwenden, zuerst das Spiel und zuletzt RetroTouch hinzufügen:

```java
FrameLayout.LayoutParams fill = new FrameLayout.LayoutParams(
        FrameLayout.LayoutParams.MATCH_PARENT,
        FrameLayout.LayoutParams.MATCH_PARENT);

FrameLayout root = new FrameLayout(this);
root.addView(gameView, fill);

RetroTouchView retroTouch = new RetroTouchView(this);
root.addView(retroTouch, fill);
setContentView(root);
```

Das letzte Element wird über dem Spiel gezeichnet. In `RetroTouchMode.OFF` ist RetroTouch unsichtbar
und nimmt keine Berührungen an. Die bereits vorhandene Menü-Touchsteuerung oder „Tippen zum
Überspringen“ funktioniert dann unverändert.

## 5. Aktionen und Gameplay-Layout anlegen

Action-IDs sind die dauerhafte Verbindung zwischen Layout und Spiel. Empfehlenswert sind kleine
Buchstaben, Ziffern und Unterstriche. Nur Aktionen registrieren, die das Spiel wirklich verarbeitet.

```java
retroTouch.registerAction("fire", "Fire");
retroTouch.registerAction("use", "Use");
retroTouch.registerAction("run", "Run");
retroTouch.registerAction("weapon_next", "Next\nWeapon");
retroTouch.registerAction("menu", "Menu");

List<RetroTouchControl> gameplay = new ArrayList<RetroTouchControl>();
gameplay.add(RetroTouchControl.lookZone(
        "look", 0.72f, 0.48f, 0.56f, 0.78f));
gameplay.add(RetroTouchControl.moveStick(
        "move", 0.16f, 0.76f, 0.25f));
gameplay.add(RetroTouchControl.button(
        "fire_button", "fire", "Fire", 0.89f, 0.71f, 0.15f));
gameplay.add(RetroTouchControl.button(
        "use_button", "use", "Use", 0.77f, 0.80f, 0.11f));

retroTouch.setGameplayLayout(
        new RetroTouchLayout("eindeutige_spiel_id", gameplay));
```

Positionen und Größen sind von `0.0` bis `1.0` normalisiert. `x` und `y` bezeichnen die Mitte des
Bedienelements. Die Spiel-ID muss eindeutig und dauerhaft bleiben, da sie Teil des Schlüssels für
gespeicherte Benutzerlayouts ist.

Buttonbeschriftungen verwenden in jedem Spiel die kompakte Breathless-Schrift. RetroTouch misst
jeden Text, bricht ihn bei Bedarf automatisch auf höchstens zwei ausgewogene Zeilen um und
verkleinert die Schrift weiter, bis die vollständige Beschriftung in den Button passt. Mit `\n`
kann das Spiel einen bestimmten Umbruch erzwingen; spielspezifische Sonderfälle sind nicht nötig.

Beschriftungen aus genau einem Zeichen, etwa `A`, `B`, `X`, `Y`, `Z`, `L` oder `R`, zeichnet
RetroTouch doppelt so groß (Schriftgröße = Radius × 0,68) und ohne die Obergrenze von 16 dp. Der
Buchstabe wächst und schrumpft mit dem Button, auch im Editor mit `SMALL` / `LARGE`, und sitzt
optisch genau in der Kreismitte: RetroTouch zentriert die tatsächliche Zeichenfläche, nicht die
Grundlinie. Längere Beschriftungen wie `FIRE` oder `OK` bleiben unverändert.

Seit beta.8 wählt RetroTouch die Form eines Buttons automatisch nach seiner Beschriftung:

| Beschriftung | Form |
|---|---|
| `START`, `SELECT`, `MENU` | kompaktes Rechteck (1,2 × 0,6 des Durchmessers eines runden Buttons gleicher Größe) |
| `L`, `R`, `ZL`, `ZR`, `L1`, `R1`, `L2`, `R2`, `LB`, `RB`, `LT`, `RT` | etwas größeres Rechteck (1,5 × 0,75) |
| alle anderen | rund wie bisher |

Rechtecke haben leicht abgerundete Ecken und werden auf ihrer Fläche plus einem kleinen Rand
getroffen. Groß- und Kleinschreibung spielt keine Rolle. Das Spiel kann die Form pro Aktion selbst
festlegen, etwa für einen rechteckigen GameCube-`Z`-Button:

```java
retroTouch.setButtonShape("z", RetroTouchButtonShape.SHOULDER);  // RECTANGLE, ROUND
retroTouch.setButtonShape("z", RetroTouchButtonShape.AUTO);      // wieder automatisch
```

`setDefaultLayout()` bleibt als kompatibler Alias für `setGameplayLayout()` erhalten.

## 6. Eigene Farben (optional)

Ohne Farbangaben zeichnet RetroTouch alles im bisherigen Grau, Pixel für Pixel wie in beta.4.
Farben gibt – genau wie die Beschriftung – das Spiel vor. Spieler können sie im Editor nicht
ändern; `ALPHA` regelt weiterhin nur die Deckkraft.

`RetroTouchColors` fasst vier Farben zusammen:

| Farbe | Button | Steuerkreuz | Bewegungsstick |
|---|---|---|---|
| Füllfarbe | Fläche | Felder | Knopf in der Mitte |
| Farbe beim Drücken | gedrückt oder eingerastet | gedrückte Richtung | Knopf, solange er gehalten wird |
| Randfarbe | Ring | Rahmen der Felder | äußerer Ring |
| Schriftfarbe | Beschriftung | Pfeile | `MOVE` |

Die Grundfläche des Sticks zeichnet RetroTouch automatisch als dunkle Variante der Füllfarbe.

```java
// Nur die Füllfarbe: Farbe beim Drücken, Rand und gut lesbare Schrift werden berechnet.
RetroTouchColors gruen = RetroTouchColors.of(Color.rgb(31, 166, 74));

// Füllfarbe, Farbe beim Drücken und Schriftfarbe vorgeben; der Rand wird berechnet.
RetroTouchColors rot = RetroTouchColors.of(
        Color.rgb(217, 43, 43), Color.rgb(255, 130, 130), Color.WHITE);

// Alle vier Farben vorgeben.
RetroTouchColors lila = new RetroTouchColors(
        Color.rgb(106, 79, 193), Color.rgb(170, 150, 235), Color.WHITE, Color.WHITE);
```

`Color` ist `android.graphics.Color`. Statt `Color.rgb(...)` funktionieren auch
`Color.parseColor("#1FA64A")` oder `0x1FA64A`. Der Alphakanal einer Farbe wird ignoriert, damit
die Deckkraft beim Spieler bleibt. Bei nur einer Füllfarbe wählt RetroTouch auf hellen Flächen
automatisch dunkle Schrift, sonst weiße.

Farben lassen sich an drei Stellen angeben. Die genaueste Angabe gewinnt:

1. **Am Bedienelement** – als letzter, optionaler Parameter von `button(...)`, `moveStick(...)`
   oder `dPad(...)`:

   ```java
   gameplay.add(RetroTouchControl.button(
           "a_button", "a", "A", 0.86f, 0.66f, 0.16f, gruen));
   gameplay.add(RetroTouchControl.moveStick(
           "move", 0.16f, 0.76f, 0.25f, RetroTouchColors.of(Color.rgb(90, 90, 90))));
   ```

2. **An der Aktion** – gilt für jeden Button mit dieser Aktion, auch für Buttons, die der Spieler
   mit `ADD` anlegt oder mit `ACTION` umbelegt:

   ```java
   retroTouch.registerAction("a", "A", gruen);
   retroTouch.registerAction("b", "B", rot);
   ```

3. **Als Grundfarbe** für alle Buttons, Steuerkreuze und Sticks ohne eigene Farbe:

   ```java
   retroTouch.setDefaultColors(RetroTouchColors.of(Color.rgb(40, 104, 200)));
   retroTouch.setDefaultColors(null); // zurück zum eingebauten Grau
   ```

Rangfolge: Bedienelement → Aktion → Grundfarbe → eingebautes Grau.

Für Buttons empfiehlt sich die Farbe an der Aktion, also dort, wo auch die Beschriftung herkommt.
Eine Farbe am Bedienelement bleibt dagegen am Bedienelement, auch wenn der Spieler es mit `ACTION`
auf eine andere Aktion umstellt. Für Sticks und Steuerkreuze gibt es nur die Angabe am
Bedienelement oder die Grundfarbe.

Farben werden nicht im Benutzerlayout gespeichert. RetroTouch übernimmt sie bei jedem Laden neu
vom Spiel; Farben am Bedienelement werden über die Control-ID aus dem aktuellen Standardlayout
zugeordnet. Bereits gespeicherte Layouts bleiben dadurch unverändert gültig, und eine geänderte
Farbe in einem Spielupdate erscheint sofort auch bei Spielern mit eigenem Layout.

Beispiel für eine GameCube-ähnliche Belegung:

```java
retroTouch.registerAction("a", "A", RetroTouchColors.of(Color.rgb(31, 166, 74)));
retroTouch.registerAction("b", "B", RetroTouchColors.of(Color.rgb(217, 43, 43)));
retroTouch.registerAction("x", "X", RetroTouchColors.of(Color.rgb(208, 208, 208)));
retroTouch.registerAction("y", "Y", RetroTouchColors.of(Color.rgb(208, 208, 208)));
retroTouch.registerAction("z", "Z", RetroTouchColors.of(Color.rgb(106, 79, 193)));
retroTouch.registerAction("start", "Start"); // ohne Farbe: bleibt grau
```

X und Y erhalten wegen der hellen Fläche automatisch dunkle Schrift.

Nur den Rand (Ring) anders einfärben, die übrigen Farben bleiben:

```java
retroTouch.registerAction("a", "A",
        RetroTouchColors.of(Color.rgb(31, 166, 74)).withBorderColor(Color.rgb(255, 215, 0)));
```

## 7. Zweiter Analogstick (optional)

Der Bewegungsstick meldet sich wie bisher über `onMove`. Braucht ein Spiel einen zweiten,
eigenständigen Stick, etwa den C-Stick eines GameCube-Controllers, registriert es eine
**Stick-Aktion**:

```java
retroTouch.registerStickAction("c_stick", "C", RetroTouchColors.of(Color.rgb(245, 200, 0)));
```

Im Standardlayout legt das Spiel den Stick als Button mit dieser Aktion an; RetroTouch macht daraus
automatisch einen Stick. Farben am Bedienelement bleiben erhalten.

```java
gameplay.add(RetroTouchControl.button("c_stick", "c_stick", "C", 0.80f, 0.70f, 0.20f));
```

Der Stick meldet seine Auslenkung über `RetroTouchStickListener.onStick(actionId, x, y)`: Werte von
`-1.0` bis `1.0`, y nach unten, beim Loslassen `0, 0`. Der Listener implementiert dafür zusätzlich
`RetroTouchStickListener`. Eine anonyme Klasse `new RetroTouchAdapter() { ... }` kann das nicht,
deshalb eine benannte Klasse verwenden:

```java
final class TouchBridge extends RetroTouchAdapter implements RetroTouchStickListener {
    @Override public void onMove(float x, float y) {
        nativeTouchMove(x, y);
    }

    @Override public void onStick(String actionId, float x, float y) {
        if ("c_stick".equals(actionId)) nativeTouchCStick(x, y);
    }
}

retroTouch.setListener(new TouchBridge());
```

Weitere Regeln:

- Ein Stick zeigt seine Beschriftung; ein einzelner Buchstabe steht groß auf dem Knopf. Im
  ICONS-Stil zeigt der Knopf das Icon der Stick-Aktion (`registerStickAction(id, label, colors,
  icon)`, beta.12), sonst ihre Beschriftung.
- Im Editor wird ein Button zum Stick, wenn der Spieler mit `ACTION` die Stick-Aktion wählt;
  weiteres `ACTION` macht ihn wieder zum Button.
- Ein Layout hat höchstens zwei Sticks (Bewegungsstick mitgezählt) und 16 Buttons. `ACTION`
  überspringt, was diese Grenzen sprengen würde. Ein Button, der wegen der Grenze kein Stick
  werden kann, bleibt ohne Funktion. `setMaxSticks(n)` (beta.12) erlaubt bis zu 8 Sticks;
  vorhandene Sticks bleiben, wenn die Grenze gesenkt wird.
- Stick-Aktionen kommen nie über `onAction`. Mit `ADD` angelegte Buttons erhalten die erste
  normale Aktion.
- `isStickAction(id)` sagt, ob eine Aktion eine Stick-Aktion ist. `registerAction(id, ...)` macht
  eine Stick-Aktion wieder zu einer normalen Aktion. `registerActions(...)` ersetzt alle Aktionen
  und entfernt dabei auch alle Stick-Aktionen.
- `resetInputState()` meldet für jede Stick-Aktion `0, 0`.
- Listener ohne `RetroTouchStickListener` erhalten von diesen Sticks nichts.

**Finger auf und ab (beta.12).** Ein Listener, der zusätzlich `RetroTouchStickTouchListener`
implementiert, erfährt, wann ein Finger einen Stick berührt und wann er ihn verlässt, auch wenn er
in der Mitte ruht, wo `onStick` `0, 0` meldet. So lässt sich „R halten, solange der Finger auf AIM
liegt“ einfach umsetzen:

```java
retroTouch.setMaxSticks(4); // Bewegungsstick + C + AIM + KNIFE
retroTouch.registerStickAction("cstick", "C", yellow);
retroTouch.registerStickAction("aimstick", "AIM", null, RetroTouchIcon.CROSSHAIR);
retroTouch.registerStickAction("knifestick", "KNIFE", null, RetroTouchIcon.KNIFE_HORIZONTAL);

final class Sticks extends RetroTouchAdapter
        implements RetroTouchStickListener, RetroTouchStickTouchListener {
    @Override public void onStick(String actionId, float x, float y) { /* Neigung, -1..1 */ }
    @Override public void onStickDown(String actionId) { /* z. B. R halten, solange auf AIM */ }
    @Override public void onStickUp(String actionId) { /* R loslassen */ }
}
retroTouch.setListener(new Sticks());
```

- Der Bewegungsstick meldet eine leere Aktions-ID (`""`).
- `resetInputState()`, Modus- und Layoutwechsel und das Öffnen des Editors senden `onStickUp` für
  jeden gehaltenen Stick. Ziehen im Editor sendet nichts.
- Zwei Sticks mit derselben Aktion melden jeweils für sich.

## 8. Icon-Stil (optional)

Neben Beschriftungen (`LABELS`) kann RetroTouch Buttons mit Icons zeichnen (`ICONS`): ein
Linien-Icon in der Schriftfarbe, ein dickerer Rand (7 % der kürzeren Seite) und bei gehaltenen
Buttons ein goldener Rand mit äußerem Ring. Setzt ein Spiel nichts davon, sieht alles genau wie in
beta.9 aus, und der Editor zeigt keinen Design-Schalter.

```java
// Offer both styles: the editor then shows a style toggle for the player.
retroTouch.setAvailableButtonStyles(RetroTouchButtonStyle.LABELS, RetroTouchButtonStyle.ICONS);
retroTouch.setDefaultButtonStyle(RetroTouchButtonStyle.ICONS);   // until the player chooses
retroTouch.setStyleToggleLabels("Labels", "Icons");               // optional, translated by the game

// Actions with icons; an action without an icon keeps its label in both styles.
retroTouch.registerAction("a", "A", null, RetroTouchIcon.HAND);
retroTouch.registerAction("l", "L", null, RetroTouchIcon.KNIFE_HORIZONTAL);
retroTouch.setActionIcon("l", RetroTouchIcon.CROSSHAIR);          // e.g. for alternate controls

// Shapes with an aspect ratio (width / height); the size is the height.
gameplay.add(RetroTouchControl.button("btn_l", "l", "L", 0.10f, 0.16f, 0.12f,
        null, RetroTouchButtonShape.ROUNDED_RECT, 1.95f));
// Shape and aspect per action, so that L buttons added with ADD or remapped with ACTION match.
retroTouch.setButtonShape("l", RetroTouchButtonShape.ROUNDED_RECT);
retroTouch.setButtonAspect("l", 1.95f);
gameplay.add(RetroTouchControl.button("btn_start", "start", "Start", 0.44f, 0.90f, 0.085f,
        null, RetroTouchButtonShape.CAPSULE, 2.1f));

// Colors for normal, pressed and latched buttons (pressed and latched are derived if omitted).
retroTouch.setDefaultColors(new RetroTouchColors(
        Color.rgb(46, 43, 37), Color.rgb(74, 67, 56), Color.rgb(181, 139, 85), Color.rgb(240, 223, 184))
        .withPressedColors(Color.rgb(74, 67, 56), Color.rgb(217, 168, 106), Color.rgb(255, 241, 208))
        .withLatchedColors(Color.rgb(58, 51, 38), Color.rgb(232, 192, 122), Color.rgb(255, 241, 208)));

// Read or set the style, e.g. from the game's own menu; the choice is saved per game.
RetroTouchButtonStyle style = retroTouch.getButtonStyle();
retroTouch.setButtonStyle(RetroTouchButtonStyle.LABELS);
retroTouch.setStyleListener(new RetroTouchStyleListener() {
    @Override public void onButtonStyleChanged(RetroTouchButtonStyle newStyle) {
        // the player switched in the editor: update the game's own menu setting
    }
});
```

- **Eingebaute Icons:** `HAND`, `FOOTPRINTS`, `USER`, `BRIEFCASE`, `MAP`, `KNIFE_HORIZONTAL`,
  `CROSSHAIR`, `CARTRIDGE_HORIZONTAL`, `CIRCLE_PAUSE`, `MENU`, `CHEVRON_UP`, `CHEVRON_DOWN`,
  `CHEVRON_LEFT`, `CHEVRON_RIGHT`. Eigene Icons: `RetroTouchIcon.fromPaths(24, "M4 6h16", ...)` mit
  SVG-Pfaddaten; `withScale(1.2f)` zeichnet eines größer. Lucide-Lizenz: `THIRD_PARTY_NOTICES.md`.
- **Icon-Größe:** 55 % des Kreisdurchmessers, 61 % der Rechteckhöhe (höchstens 80 % der Breite),
  mal der Zusatzskalierung des Icons.
- **Formen:** `ROUND`, `RECTANGLE`, `SHOULDER`, `ROUNDED_RECT` (Ecken 35 % der Höhe) und `CAPSULE`
  (Halbkreise). Sie gelten in beiden Designs und werden auf ihrer Form getroffen.
- **Seitenverhältnis:** Ein Bedienelement im Standardlayout mit eigenem Seitenverhältnis und
  derselben Aktion behält es; alle anderen Buttons der Aktion, auch mit `ADD` angelegte oder mit
  `ACTION` umbelegte, nutzen `setButtonAspect(actionId, aspect)`, sonst 1:1.
- **Wahl:** Das Design des Spielers wird privat pro Spiel gespeichert, getrennt von den Layouts.
  `RESET` ändert es nicht. Bietet das Spiel ein gespeichertes Design nicht mehr an, gilt wieder das
  Standard-Design. Der Design-Schalter ist kein Bedienelement und wird nie im Layout gespeichert.
- **Gehört dem Spiel:** Icons, Formen, Seitenverhältnisse und Farben kommen bei jedem Laden vom
  Spiel und stehen nicht im gespeicherten Layout. Ein umbelegter Button zeigt das Icon der neuen
  Aktion.
- **Aussehen ICONS:** Das Steuerkreuz ist ein Kreuz mit Chevrons; Bewegungsstick und Look-Fläche
  zeigen keine Beschriftung, ein Stick einer Stick-Aktion zeigt ihr Icon oder ihre Beschriftung
  auf dem Knopf (beta.12). Der Rand liegt innerhalb des Buttons, daher verschiebt oder vergrößert der
  Design-Wechsel nichts; nur der Ring gehaltener Buttons ragt darüber hinaus und kann am
  Bildschirmrand abgeschnitten werden.
- `RetroTouchColors.withBorderWidth(0.05f)` setzt eine andere Randbreite für den Stil `ICONS`.

### 8.1 Skins (optional, beta.13)

Skins sind benannte Gesamt-Looks des Overlays, z. B. RE, GC, PS2 und XBOX. Ab zwei Skins schaltet die Stil-Taste im Editor zwischen ihnen um:

```java
RetroTouchColors black = new RetroTouchColors(Color.rgb(25, 25, 28), Color.rgb(60, 60, 66),
        Color.rgb(110, 110, 118), Color.rgb(200, 200, 205)).withBorderWidth(0.05f);
RetroTouchColors grey = new RetroTouchColors(Color.rgb(205, 205, 210), Color.rgb(235, 235, 240),
        Color.rgb(120, 120, 130), Color.rgb(60, 60, 70));

RetroTouchSkin re = new RetroTouchSkin("re", "RE", RetroTouchButtonStyle.ICONS);

RetroTouchSkin gc = new RetroTouchSkin("gc", "GC", RetroTouchButtonStyle.LABELS)
        .setStickGate(RetroTouchStickGate.OCTAGON)
        .setLook("a", new RetroTouchLook().withLabel("A").withColors(RetroTouchColors.of(Color.rgb(30, 170, 120))))
        .setLook("x", new RetroTouchLook().withLabel("X").withColors(grey)
                .withShape(RetroTouchButtonShape.KIDNEY).withRotation(100))
        .setLook("l", new RetroTouchLook().withLabel("L").withColors(grey)
                .withShape(RetroTouchButtonShape.BUMPER));

RetroTouchSkin ps2 = new RetroTouchSkin("ps2", "PS2", RetroTouchButtonStyle.ICONS)
        .setDefaultColors(black)
        .setDpadStyle(RetroTouchDpadStyle.FOUR_BUTTONS)
        .setDpadIcons(RetroTouchIcon.ARROW_UP, RetroTouchIcon.ARROW_DOWN,
                RetroTouchIcon.ARROW_LEFT, RetroTouchIcon.ARROW_RIGHT)
        .setMoveStickLook(new RetroTouchLook().withLabel("L3"))
        .setLook("a", new RetroTouchLook().withIcon(RetroTouchIcon.SYMBOL_CROSS)
                .withColors(black.withIconColor(Color.rgb(110, 150, 230))))
        .setLook("zl", new RetroTouchLook().withLabel("L2").withShape(RetroTouchButtonShape.TRIGGER));

RetroTouchSkin xbox = new RetroTouchSkin("xbox", "XBOX", RetroTouchButtonStyle.LABELS)
        .setMoveStickLook(new RetroTouchLook().withLabel("LS"))
        .setLook("l", new RetroTouchLook().withLabel("LB").withShape(RetroTouchButtonShape.BUMPER))
        .setLook("zl", new RetroTouchLook().withLabel("LT").withShape(RetroTouchButtonShape.TRIGGER));

retroTouch.registerSkin(re);   // die Stil-Taste im Editor schaltet in dieser Reihenfolge
retroTouch.registerSkin(gc);
retroTouch.registerSkin(ps2);
retroTouch.registerSkin(xbox);
retroTouch.setDefaultSkin("re");
retroTouch.setSkinListener(new RetroTouchSkinListener() {
    @Override public void onSkinChanged(String skinId) {
        // der Spieler hat im Editor gewechselt: eigene Menü-Einstellung anpassen
    }
});
```

**Skins**
- `registerSkin(skin)` speichert eine Kopie; ein Skin mit gleicher ID ersetzt den alten an seiner Stelle. `clearSkins()`, `getSkins()`, `setDefaultSkin(id)`, `setSkin(id)`, `getSkin()` und `setSkinListener(...)` arbeiten wie die Methoden des Button-Stils.
- Ab zwei Skins schaltet die Stil-Taste im Editor in Registrierungsreihenfolge durch und zeigt den Namen des Skins. Ein einzelner Skin gilt ohne Taste.
- Die Wahl des Spielers wird pro Spiel unter einem eigenen Schlüssel gespeichert, getrennt von den Layouts; `RESET` lässt sie unverändert. Ein unbekannter gespeicherter Skin fällt auf den Standard-Skin zurück, sonst auf den ersten.
- Solange Skins registriert sind, bestimmen sie das Aussehen: `getButtonStyle()` liefert den Basis-Stil des aktiven Skins, und der Labels/Icons-Umschalter entfällt.

**Aussehen je Aktion** (`RetroTouchLook`, alle Werte optional)
- `withLabel`, `withIcon`, `withColors`, `withShape`, `withAspect`, `withRotation(grad)` und `withOffset(dx, dy)`.
- Inhalt: Icon des Looks, sonst Beschriftung des Looks, sonst in ICONS-Skins das Icon der Aktion, sonst die Beschriftung der Aktion.
- Farben: Look, dann Element, Aktion, die Steuerkreuz-Farben des Skins (bei Steuerkreuzen), die Standardfarben des Skins, die Standardfarben der View, eingebautes Grau.
- `withRotation` dreht die Form (z. B. eine Niere für X und Y); die Beschriftung bleibt aufrecht und die Berührung folgt der gedrehten Form.
- `withOffset` verschiebt Beschriftung oder Icon um Anteile der Button-Höhe.

**Formen**
- `KIDNEY` (Seitenverhältnis 1,6), `BUMPER` (2,2) und `TRIGGER` (0,8). Die Größe ist die Höhe.
- Sie funktionieren auch ohne Skins über `setButtonShape` oder die Element-Fabrik.

**Farben und Icons**
- `RetroTouchColors.withIconColor(farbe)` / `withIconColors(normal, gedrückt, eingerastet)` geben Icons eine eigene Farbe, z. B. ein blaues Kreuz auf schwarzem Button. Ohne sie nutzen Icons wie bisher die Textfarben.
- `RetroTouchIcon.asFilled()` füllt die Flächen eines Icons.
- Neue eingebaute Icons: `SYMBOL_CROSS`, `SYMBOL_CIRCLE`, `SYMBOL_SQUARE`, `SYMBOL_TRIANGLE` und die gefüllten `ARROW_UP`, `ARROW_DOWN`, `ARROW_LEFT`, `ARROW_RIGHT`.

**Sticks und Steuerkreuz**
- `setMoveStickLook(look)` setzt eine Beschriftung oder ein Icon wie „L“ oder „LS“ auf den Knopf des Bewegungssticks; Looks von Stick-Aktionen tun das für ihre Sticks.
- `setStickGate(OCTAGON)` zeichnet eine achteckige Führung, der der Knopf folgt; die gemeldeten Werte bleiben gleich.
- `setDpadStyle(FOUR_BUTTONS)` zeichnet vier einzelne runde Tasten; `setDpadIcons(...)` und `setDpadColors(...)` legen ihre Icons und Farben fest. Die Eingabe des Steuerkreuzes bleibt gleich.

**Zentrierung**
- In Skins und bei den neuen Formen stehen Beschriftungen und Icons mittig auf ihrer tatsächlichen Zeichenfläche, nicht nach Schriftmetrik. Das gilt für Text wie `L2`, `RT`, `START`, `SELECT` und für Symbole.

**Kompatibilität**
- Ein Spiel ohne Skins sieht genau aus wie mit beta.12.
- Skins, Looks und Formen werden nie in gespeicherten Layouts abgelegt.

## 9. Callbacks mit dem Spiel verbinden

Alle Callbacks laufen im Android-UI-Thread:

```java
retroTouch.setListener(new RetroTouchAdapter() {
    @Override public void onAction(String actionId, boolean pressed) {
        nativeTouchAction(actionId, pressed);
    }

    @Override public void onMove(float x, float y) {
        nativeTouchMove(x, y);
    }

    @Override public void onLook(float deltaX, float deltaY) {
        nativeTouchLook(deltaX, deltaY);
    }

    @Override public void onEditorStateChanged(boolean editing) {
        nativeSetTouchEditorOpen(editing);
    }
});
```

- `onAction`: `pressed=true` beim Aufsetzen, `false` beim Loslassen oder Abbrechen.
- `onMove`: normalisierte Achsen von `-1.0` bis `1.0`; der sichtbare Ringrand entspricht 100 %.
- `onLook`: relative Bewegung und keine absolute Bildschirmposition.
- `onEditorStateChanged`: Das Spiel kann während der Bearbeitung pausieren oder eigene Eingaben
  unterdrücken.

JNI-Spiele übertragen diese Werte in ihren bestehenden Eingabestatus oder ihre Ereignisqueue.
Keine aufwendige native Spiellogik synchron im UI-Thread ausführen. Drücken und Loslassen immer
behandeln und gehaltene Zustände beim Pausieren der Activity löschen.

## 10. Dauerfeuer beim Drehen

Den Mittelpunkt des FIRE-Buttons innerhalb der Look-Fläche platzieren und die Aktion freigeben:

```java
retroTouch.setLookWhileHoldingAction("fire", true);
```

Der gleiche Finger kann FIRE gedrückt halten und durch Ziehen weiterhin relative Blickbewegungen
erzeugen. FIRE wird erst beim Loslassen oder Abbruch deaktiviert. Andere Buttons funktionieren
normal weiter. Ein zweiter Finger kann gleichzeitig den linken Bewegungsstick bedienen.

## 11. RUN-Doppeltipp und sichtbare Einrastung

Der RUN-Doppeltipp ist absichtlich eine Regel des jeweiligen Spiels und nicht fest in RetroTouch
verdrahtet. Im Action-Callback zwei RUN-Tipps innerhalb des gewünschten Zeitfensters erkennen,
den Immer-laufen-Zustand umschalten und die optische Markierung setzen:

```java
retroTouch.setActionLatched("run", immerLaufenAktiv);
```

Ein eingerasteter RUN-Button wird zwei Alpha-Stufen kräftiger dargestellt. Das Spiel sollte
Immer-laufen nur bei ausgelenktem Bewegungsstick anwenden und den Zustand an denselben Stellen wie
andere gehaltene Eingaben zurücksetzen, etwa bei Pause, Levelwechsel oder Programmende. Dadurch
bleibt RetroTouch auch für Spiele mit anderer RUN-Logik universell.

## 12. Optionales Navigations-Overlay

Spiele mit bereits vorhandener Touch-Menüsteuerung überspringen diesen Abschnitt und verwenden im
Menü `OFF`. Andernfalls:

```java
retroTouch.registerAction("menu_ok", "OK");
retroTouch.registerAction("menu_back", "Back");

List<RetroTouchControl> navigation = new ArrayList<RetroTouchControl>();
navigation.add(RetroTouchControl.dPad(
        "navigation", 0.18f, 0.72f, 0.30f));
navigation.add(RetroTouchControl.button(
        "ok", "menu_ok", "OK", 0.86f, 0.68f, 0.14f));
navigation.add(RetroTouchControl.button(
        "back", "menu_back", "Back", 0.73f, 0.82f, 0.11f));

retroTouch.setNavigationLayout(
        new RetroTouchLayout("eindeutige_spiel_id_navigation", navigation));
```

Das Steuerkreuz sendet `RetroTouchNavigation.UP`, `.DOWN`, `.LEFT` und `.RIGHT`, intern die IDs
`nav_up`, `nav_down`, `nav_left`, `nav_right`. Diese werden auf die bereits vorhandene Menüsteuerung
des Spiels gelegt.

Den Modus nur bei einer Statusänderung des Spiels umschalten:

```java
retroTouch.setMode(RetroTouchMode.OFF);        // Original-Touch geht ans Spiel
retroTouch.setMode(RetroTouchMode.GAMEPLAY);   // FPS-Steuerung
retroTouch.setMode(RetroTouchMode.NAVIGATION); // D-Pad und frei belegbare Buttons
```

Gameplay- und Navigationslayout werden getrennt gespeichert. Kein Spiel muss alle Modi verwenden.
Für UT99 empfiehlt sich zunächst `OFF` in den vorhandenen Touch-Menüs und `GAMEPLAY` im Level.

## 13. Hardware-Controller

Soll RetroTouch nur ohne vorhandenen Controller sichtbar sein:

```java
RetroTouchMode gewuenschterModus = imLevel
        ? RetroTouchMode.GAMEPLAY
        : RetroTouchMode.OFF;

boolean controllerVorhanden = RetroTouchControllers.isControllerConnected();
retroTouch.setMode(controllerVorhanden
        ? RetroTouchMode.OFF
        : gewuenschterModus);
```

Die Prüfung regelmäßig im ohnehin vorhandenen Status-Update des Spiels wiederholen; Breathless
verwendet ungefähr 200 ms. Dadurch funktionieren An- und Abstecken ohne Neustart. Geprüft werden
Androids Quellen `GAMEPAD` und `JOYSTICK`, nicht Herstellernamen. Das umfasst eingebaute Handheld-
Bedienelemente sowie Xbox-, PlayStation-, USB-, Bluetooth- und generische Controller.

`notifyControllerInput()` ist eine andere, optionale Funktion: Nach einer Controllereingabe wird
RetroTouch drei Sekunden ausgeblendet. Bei strikter Erkennung nach Controller-Verfügbarkeit sollte
dies mit `setAutoHideOnController(false)` abgeschaltet werden, damit es nur eine klare Regel gibt.

## 14. Layout-Editor und Bedienung

Das Settings-Symbol öffnet den Editor. Ein Element auswählen und anschließend:

- `ADD`: Button hinzufügen, maximal 16;
- `ACTION`: zur nächsten vom Spiel registrierten Aktion wechseln;
- `SMALL` / `LARGE`: ausgewähltes Element verkleinern oder vergrößern;
- `ALPHA`: fünf Transparenzstufen durchschalten;
- `DELETE`: ausgewähltes Element entfernen;
- `RESET`: Standardlayout des Spiels wiederherstellen, nach einer Rückfrage mit `OK` / `CANCEL`;
- `SAVE`: aktuelles Layout speichern und Editor verlassen.

Elemente lassen sich direkt verschieben. Auch der Settings-Button kann ausgewählt, verschoben,
mit `SMALL` / `LARGE` skaliert und über `ALPHA` transparenter oder sichtbarer gemacht werden. Er
ist der dauerhafte Zugang zum Editor und kann deshalb nicht gelöscht werden: Bei ausgewähltem
Settings-Button ist `DELETE` sichtbar deaktiviert und ohne Funktion.

Der weiße Auswahlrahmen liegt eng um das sichtbare Element: quadratisch um runde Buttons, Sticks
und Steuerkreuze, rechteckig um rechteckige Buttons. Jedes Element lässt sich bis an jeden
Bildschirmrand schieben, auch nach `SMALL` / `LARGE`.

Der Knopf eines Sticks läuft mit seiner Mitte auf dem Ring; am Ring ist die volle Auslenkung
erreicht.

Die Leiste besitzt oberhalb der Werkzeuge einen mit `↕ DRAG` beschrifteten Griff. Diesen Griff
nach oben oder unten ziehen, wenn die Leiste ein Touch-Element verdeckt. `SAVE` speichert Position,
Größe und Alpha des Settings-Buttons sowie die vertikale Leistenposition getrennt für jedes
Gameplay- oder Navigationslayout. `RESET` setzt auch diese Editor-Elemente auf ihre Vorgaben
zurück. Bereits vorhandene Layouts bleiben kompatibel und erhalten automatisch die bisherigen
Standardpositionen, bis sie erneut gespeichert werden.

Reicht das Spielfenster über eine Kameraaussparung (Notch oder Kameraloch), hält
`setSafeInsets(links, oben, rechts, unten)` (Pixel, 1.0.0-beta.11) die Editor-Leiste, ihre
`↕ DRAG`-Zeile und die Standardposition des Settings-Buttons innerhalb der Ansicht abzüglich dieser
Ränder. Buttons, Sticks und gespeicherte Positionen nutzen weiter die ganze Fläche. Bei jeder
Änderung erneut aufrufen, zum Beispiel nach einer Drehung:

```java
// Editor-Leiste von der Kameraaussparung fernhalten (ab Android 9 / API 28).
if (Build.VERSION.SDK_INT >= 28) {
    retroTouch.setOnApplyWindowInsetsListener(new View.OnApplyWindowInsetsListener() {
        @Override public WindowInsets onApplyWindowInsets(View view, WindowInsets insets) {
            DisplayCutout cutout = insets.getDisplayCutout();
            if (cutout == null) retroTouch.setSafeInsets(0, 0, 0, 0);
            else retroTouch.setSafeInsets(cutout.getSafeInsetLeft(), cutout.getSafeInsetTop(),
                    cutout.getSafeInsetRight(), cutout.getSafeInsetBottom());
            return insets;
        }
    });
}
```

Ohne Aufruf sind alle Ränder 0 und der Editor sieht aus wie bisher. Ein gespeicherter oder
verschobener Settings-Button behält seinen Platz; `RESET` setzt ihn auf die Standardposition
innerhalb der Ränder zurück.

Bevor `RESET` etwas zurücksetzt, fragt RetroTouch „Reset this layout to the game's default?“ mit
`OK` und `CANCEL` (1.0.0-beta.14). Nur `OK` setzt zurück; solange die Frage sichtbar ist, nimmt sie
jede Berührung an. Das Spiel kann die Texte übersetzen oder die Rückfrage abschalten;
`resetToDefault()` aus dem Spiel fragt nie:

```java
retroTouch.setResetConfirmationTexts("Layout auf Standard zurücksetzen?", "OK", "ABBRECHEN"); // optional, übersetzt
retroTouch.setResetConfirmation(false); // nur, wenn das Spiel keine Rückfrage möchte
```

Die große Look-Fläche ist nur im Editiermodus sichtbar. Die Layouts liegen in den privaten
App-Einstellungen und bleiben nach einem Neustart erhalten.

## 15. Activity-Lebenszyklus

Empfohlenes Verhalten des Spiels:

- beim Pausieren alle spielseitigen Touch-Zustände lösen;
- beim Verlassen eines Levels den passenden Modus setzen und bei Bedarf Toggle-Zustände löschen;
- die RetroTouch-View nicht in jedem Renderframe neu erzeugen;
- Moduswechsel und RetroTouch-API-Aufrufe im UI-Thread ausführen;
- nach einer Aktion, die das Spiel beenden kann, die spielseitige Quit-Anforderung sofort
  auswerten. Breathless wartete ursprünglich auf eine weitere Eingabe, weil sein natives Quit-Flag
  nach einem RetroTouch-Callback nicht direkt abgeholt wurde.

Wann immer die Engine intern ihre Tasten- oder Achsenzustände zurücksetzt, muss RetroTouch direkt
danach ebenfalls zurückgesetzt werden:

```java
engineResetInput();
retroTouch.resetInputState();
```

Typische Aufrufstellen sind Respawn/Checkpoint-Neustart, Levelwechsel, Laden eines Spielstands,
Fokusverlust und `onPause()` der Activity. Die Methode löst gehaltene Buttons und D-Pad-Richtungen,
sendet `onMove(0, 0)`, verwirft Bewegungs- und Look-Pointer und entfernt die sichtbaren
RetroTouch-Latches. Aktueller Overlay-Modus, Layouts und Editor-Konfiguration bleiben unverändert.
Besitzt die Spiel-Bridge einen eigenen Toggle wie Breathless-Immer-laufen, muss sie diese Variable
am selben Punkt ebenfalls löschen.

`releaseAllInputs()` ist ein gleichwertiger, sprechender Alias.

## 16. RetroTouch aktualisieren

Bei API-kompatiblen Updates:

1. `app/libs/retrotouch.aar` ersetzen;
2. spielspezifische Bridge und Layouts unverändert lassen;
3. Gradle synchronisieren, Projekt bereinigen und APK/AAB neu bauen;
4. die folgende Testliste abarbeiten.

Die AAR wird in APK/AAB einkompiliert und kann nicht in einer bereits installierten App separat
ausgetauscht werden. Quellcode-Anpassungen im Spiel sind nur nötig, wenn das Changelog ausdrücklich
eine inkompatible API-Änderung ankündigt.

## 17. Testliste

Auf einem echten Touchgerät prüfen:

1. Gameplay ohne Controller starten; RetroTouch erscheint sofort.
2. Mit drei Fingern gleichzeitig laufen, drehen und FIRE halten.
3. Den gehaltenen FIRE-Finger in der Look-Fläche ziehen; Drehen und FIRE bleiben aktiv.
4. FIRE loslassen; Schießen stoppt sofort, normales Drehen funktioniert weiter.
5. Am sichtbaren Rand des Sticks wird die maximale Bewegung erreicht.
6. RUN halten und, falls im Spiel umgesetzt, RUN doppeltippen.
7. Beide Layouts bearbeiten, speichern und nach Neustart wieder laden.
8. Im Modus `OFF` funktionieren die ursprünglichen Touch-Menüs.
9. Falls verwendet, D-Pad, OK und Zurück in allen Menüs testen.
10. Eingebaute, USB- und Bluetooth-Controller während des Spiels verbinden und trennen.
11. Pause/Fortsetzen, unterstützte Drehung, Levelwechsel und Quit ohne hängende Eingaben prüfen.
12. Mindestens eine 4:3-, eine 16:9- und eine breite/Automotive-Auflösung testen.
13. Respawn oder Engine-Input-Reset bei gehaltenen Bedienelementen auslösen; der nächste Touch muss
    als vollständig neue, kontinuierliche Eingabe beginnen und keine Aktion darf hängen bleiben.
14. Falls Farben verwendet werden: Sie erscheinen auch mit einem bereits gespeicherten Layout,
    gedrückte Buttons wechseln zur Farbe beim Drücken und `ALPHA` ändert weiterhin nur die Deckkraft.
15. Falls ein zweiter Stick verwendet wird: Bewegungsstick und zweiten Stick gleichzeitig bedienen;
    beide melden getrennt, und beim Loslassen kommt `0, 0`.

## 18. Fehlerdiagnose

- **Overlay nicht sichtbar:** Modus, Controller-Erkennung, `setOverlayEnabled`, Reihenfolge im
  `FrameLayout` und registriertes Gameplay-Layout prüfen.
- **Originalmenü erhält keine Tipps:** `RetroTouchMode.OFF` verwenden; ein transparentes
  Gameplay-Layout reicht nicht.
- **Steuerung erscheint verzögert:** Bei Controller-Verfügbarkeitserkennung nicht zusätzlich
  `notifyControllerInput()` für Menüeingaben aufrufen.
- **Button sichtbar, aber ohne Wirkung:** Action-ID registrieren und exakt dieselbe ID im Callback
  behandeln.
- **FIRE endet beim Drehen:** `setLookWhileHoldingAction("fire", true)` aktivieren und den
  Buttonmittelpunkt innerhalb der Look-Fläche platzieren.
- **QUIT benötigt eine weitere Eingabe:** Die Quit-Anforderung des Spiels direkt nach dem
  RetroTouch-Action-Callback verarbeiten.
- **Eingaben hängen nach Pause:** Spielseitige Zustände bei Pause/Abbruch löschen und nicht nur auf
  ein späteres Finger-Up vertrauen.
- **Farbe erscheint nicht:** Rangfolge prüfen (Bedienelement → Aktion → Grundfarbe). Eine Farbe am
  Bedienelement gilt nur für dessen Control-ID im Standardlayout; mit `ADD` angelegte Buttons
  erhalten die Farbe ihrer Aktion oder die Grundfarbe.
- **Altes Benutzerlayout verdeckt neue Standardbuttons:** Während der Entwicklung eine neue
  Layout-Spiel-ID verwenden oder im Editor `RESET` wählen.

## 19. Empfohlener erster Unreal-/UT99-Einbau

Mit der kleinsten sinnvollen Integration beginnen:

1. vorhandene UT99-Touchmenüs beibehalten und außerhalb des Gameplays `OFF` setzen;
2. eine Java-Bridge oberhalb der Render-View anlegen;
3. Aktionen in den bestehenden Unreal-Eingabepfad einspeisen statt Spielfunktionen direkt
   aufzurufen;
4. Bewegungsstick auf Vorwärts/Seitwärts und relatives LOOK auf Yaw/Pitch abbilden;
5. FIRE-and-LOOK nur für Primary Fire aktivieren;
6. RetroTouch bei jedem vorhandenen Hardware-Controller unterdrücken;
7. vor der Feineinstellung der Empfindlichkeit Frame-Pacing und Pointer-Verhalten auf ChromeOS
   prüfen.

Damit bleiben mögliche Engine-Probleme sauber vom Overlay getrennt und spätere Updates können
weiterhin ausschließlich durch Austausch der AAR erfolgen.
