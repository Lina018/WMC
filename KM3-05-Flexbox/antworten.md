# KM3-05 – Flexbox
Name: Lina Salih

---

# Beispiel 1 – Der Merch-Stand

## e) Tabelle

| Anforderung | Eigenschaft |
|---|---|
| Kinder bilden eine Leiste | `display: flex` |
| gleiche Abstände, nichts außen | `gap` |
| gleiche Höhe der Karten | `align-items: stretch` |
| Karten wachsen gleichmäßig | `flex: 1 1 14rem` |
| Preis klebt unten in der Karte | `margin-top: auto` |
| Badge steht rechts in der Karte | `justify-content: space-between` |
| Navigation rutscht nach rechts | `margin-left: auto` |
| unter 700 px untereinander | `flex-direction: column` |

---

# Beispiel 2 – Selbsttest im Prüfungsformat

## a) Richtige Aussagen

Richtig sind die Aussagen 1, 2 und 3.

1. `display: flex` gehört an das Elternelement. Nur direkte Kinder werden Flex-Items.
2. `justify-content` verteilt auf der Hauptachse und `align-items` richtet auf der Querachse aus.
3. `flex: 1` bedeutet `flex-grow: 1`, `flex-shrink: 1` und `flex-basis: 0%`.

Aussage 4 ist falsch.

Begründung:

Bei `flex-direction: column` ist die Hauptachse senkrecht. Deshalb bestimmt `flex-basis` die Höhe und nicht die Breite.

## b) Eigenschaften zuordnen

| Ziel | Eigenschaft |
|---|---|
| freier Platz wird zwischen den Items verteilt, außen keiner | `justify-content: space-between` |
| alle Karten sind gleich hoch, ohne height | `align-items: stretch` |
| alle Karten wachsen mit dem gleichen Anteil | `flex: 1` |
| die zweite Karte soll oben kleben, während die anderen mittig stehen | `align-items: center` und `align-self: flex-start` |
| Abstand zwischen den Karten, aber nicht außen | `gap` |
| ein einzelnes Element rutscht an den rechten Rand | `margin-left: auto` |

## c) Fehler erklären und korrigieren

Der Fehler ist, dass `justify-content: center` auf der Hauptachse arbeitet.

Bei `flex-direction: row` ist die Hauptachse waagrecht. Deshalb wird der Text waagrecht und nicht senkrecht zentriert.

Die richtige Lösung ist:

```css
.leiste {
    display: flex;
    align-items: center;
}
```

`align-items: center` zentriert die Elemente auf der Querachse, also senkrecht.

---

# Beispiel 3 – Transfer: Der Streifen, der nicht umbricht

## a) Zwei Ursachen

1. Beim Container `.reisen` fehlt `flex-wrap: wrap`. Deshalb bleiben alle Karten in einer Zeile.
2. Die Bilder haben `width: 100%` und die Karten haben standardmäßig `min-width: auto`. Dadurch können die Karten wegen ihrer Inhalte nicht ausreichend schrumpfen.

## b) CSS korrigieren

```css
.reisen {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    padding: 0 2rem;
}

.reise {
    flex: 1 1 12rem;
    min-width: 0;
    display: flex;
    flex-direction: column;
}

.reise img {
    width: 100%;
    display: block;
}

@media (max-width: 460px) {
    .reise {
        flex-basis: 100%;
    }
}
```

Erklärung:

- `flex-wrap: wrap` erlaubt den Umbruch.
- `gap` bestimmt den Abstand zwischen den Karten.
- `min-width: 0` erlaubt den Karten, unter ihre automatische Mindestbreite zu schrumpfen.
- `width: 100%` sorgt dafür, dass die Bilder die verfügbare Breite nutzen.
- Unter 460 px steht jede Karte in einer eigenen Zeile.

## c) CSS für die Ticket-Leiste

```css
.ticket {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 0.75rem 1rem;
    border-bottom: 1px solid #ddd;
}

.ticket .preis {
    margin-left: auto;
}
```

Erklärung:

`display: flex` ordnet die Elemente nebeneinander an.

`align-items: center` richtet Preis und Button senkrecht mittig aus.

`margin-left: auto` schiebt den Preis und die nachfolgenden Elemente nach rechts.

Wenn nur der Button ganz rechts stehen soll, verwendet man stattdessen:

```css
.ticket .buchen {
    margin-left: auto;
}
```

## d) Reihenfolge mit order

Die bessere Lösung ist, die Reihenfolge direkt im HTML zu ändern.

`order` verändert nur die optische Darstellung und nicht die Reihenfolge im HTML-Dokument.

Das bedeutet, dass die Tastaturbedienung und Screenreader weiterhin die ursprüngliche Reihenfolge verwenden.

Deshalb sollte man die gewünschte Reihenfolge direkt im HTML festlegen.