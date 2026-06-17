# Fotbollsträning – din egen träningsapp

En träningsapp i Apple Fitness-stil med era två träningsscheman (PP1 och PP2) inlagda
som två separata, växlingsbara program. Fungerar på dator och mobil (iOS/Android) —
ingen App Store, ingen installation av mjukvara krävs.

## Snabbstart (öppna direkt)

Dubbelklicka på `index.html`, eller öppna filen i valfri webbläsare (Chrome, Safari, Edge).
Det fungerar direkt utan internetuppkoppling — allt (kod och scheman) ligger i den ena
filen `index.html`, så det finns inget annat som behöver följa med för att appen ska
fungera.

### Specifikt för iPhone

Om du fått zip-filen via t.ex. AirDrop, Mail eller Meddelanden:

1. Packa upp zip-filen (tryck på den i Filer-appen — iOS packar upp den automatiskt
   till en mapp)
2. Öppna mappen, hitta `index.html`
3. Tryck och håll på `index.html` → välj **"Dela"** → välj **Safari** i listan
   (eller: tryck först en gång på filen så öppnas en förhandsgranskning, tryck sedan
   på dela-ikonen längst ner och välj "Öppna i Safari")

Om filen bara öppnas i iOS:s inbyggda snabbtittare (Quick Look) och inte i Safari
kommer appen att se trasig/blank ut — det är därför steget "Öppna i Safari" är viktigt.

## Lägg till på hemskärmen (rekommenderas på mobil)

För att appen ska kännas och bete sig som en riktig app (helskärm, egen ikon, snabb åtkomst):

**iPhone (Safari):**
1. Öppna `index.html` i Safari
2. Tryck på Dela-ikonen (rutan med pilen upp)
3. Välj "Lägg till på hemskärmen"

**Android (Chrome):**
1. Öppna `index.html` i Chrome
2. Tryck på de tre punkterna uppe till höger
3. Välj "Lägg till på startskärmen" / "Installera app"

**Dator (Windows/Mac):**
Öppna filen i Chrome/Edge — en installationsikon dyker upp i adressfältet om du vill
ha den som ett eget fönster, annars funkar det lika bra direkt i webbläsarfliken.

## För att lägga appen på en webbserver (delbar länk)

Om du vill kunna öppna appen via en webblänk istället för en lokal fil (t.ex. för att
dela med lagkompisar), ladda upp hela mappens innehåll (alla filer) till valfri enkel
webbhotell-tjänst som stödjer statiska filer (t.ex. Netlify, Vercel, GitHub Pages).
Inga serverinställningar eller databaser behövs — det är bara HTML/CSS/JS.

## Hur appen funkar

- **Idag** – visar dagens pass för valt program, med tre "ringar" (à la Apple Fitness)
  som fylls i baserat på hur många pass av varje typ (Styrka/Snabbhet/Återhämtning)
  du har klarat denna vecka.
- **Schema** – hela veckans pass, dag för dag.
- **Historik** – din vecko-för-vecka-historik med streak-räknare.
- **Byt** (uppe till höger) – växla mellan de två programmen (PP1: "Elite Matchvecka"
  i röd/svart stil, PP2: "Fotbollsutveckling" i grön/sandfärgad stil). Avklarade pass
  sparas separat för varje program.

Tryck på "Markera dagens pass som klart" för att checka av dagens träning — det fylls
i som en ring och sparas i historiken.

## Viktigt om sparning

All data (avklarade pass, historik) sparas **lokalt i webbläsaren** på den enhet du
använder. Det betyder att mobilen och datorn har sin egen separata historik – om du
checkar av ett pass på mobilen syns det inte automatiskt på datorn. Rensar du
webbläsarens data/cache försvinner historiken.

## Filstruktur

```
index.html       – hela appen (HTML, CSS och JS i en fil, fungerar helt fristående)
manifest.json     – gör att appen kan installeras som PWA på hemskärmen
icon-192.png / icon-512.png – appikoner (används av manifest.json)
```

`index.html` är medvetet en enda fil utan separata script-filer. Det gör att den
alltid går att öppna direkt från filsystemet (även via `file://`, t.ex. när du öppnar
den från Filer-appen på iPhone) utan att webbläsaren blockerar något.

### Vill du redigera träningsschemat?

Öppna `index.html` i en textredigerare och sök efter `const PROGRAMS = {` nära toppen
av `<script>`-taggen. Där ligger alla dagar, övningar och set/reps som vanlig text —
ändra, spara och ladda om sidan, ingen ombyggnad krävs.

