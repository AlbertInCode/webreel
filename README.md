# Pràctica Transversal: **WebReel — El teu vídeo al web**

> **Cicle:** CFGS Desenvolupament d'Aplicacions Web (DAW) **Mòduls implicats:** 0485 Programació · 0612 DWEC · 0615 Disseny d'interfícies web · 0489 Programació multimèdia i dispositius mòbils.

---

## 1. Descripció general

Heu de crear un **vídeo promocional o tutorial** (entre 2 i 5 minuts) sobre un tema tècnic relacionat amb el DAW, i **integrar-lo en un lloc web complet i funcional** que heu de desenvolupar vosaltres mateixos des de zero.

El vídeo és el **nucli del projecte**: tot el web gira al voltant de presentar-lo, contextualitzar-lo i enriquir-lo. El lloc web ha de ser tècnicament sòlid, accessible, usable i visualment coherent.

---

## 2. Temàtiques possibles per al vídeo

Trieu **una** de les següents temàtiques (o proposeu-ne una de pròpia amb aprovació del docent):

- Tutorial d'una tecnologia web (HTML/CSS/JS, framework, API pública…)
- Explicació d'un concepte de programació orientada a objectes
- Presentació d'un projecte personal o d'aula
- Demostració d'una app mòbil o joc 2D desenvolupat durant el curs

---

## 3. Lliurables

### 3.1. El vídeo (`/video/`)

- Gravat i editat per l'alumne/a (es permet narració en off o càmera).
- Format exportat: MP4 (H.264) + versió comprimida per web (WebM opcional per puntuació extra).
- Llicència explícita declarada per tots els recursos (música, imatges, fonts).

### 3.2. El lloc web (`/web/`)

Estructura mínima del projecte:

```
/
├── index.html          ← pàgina principal amb el vídeo integrat
├── css/
│   └── styles.css      ← full d'estils propi (no copiat)
├── js/
│   ├── main.js         ← lògica principal (OOP, events, DOM)
│   ├── api.js          ← crides asíncrones a una API externa
│   └── storage.js      ← gestió localStorage/sessionStorage
├── assets/
│   ├── video/          ← arxiu de vídeo i subtítols
│   └── img/
├── about.html          ← pàgina "Sobre el projecte"
└── README.md
```

**Funcionalitats obligatòries del web:**

1. **Reproductor de vídeo natiu** (`<video>`) amb controls personalitzats via JS (play/pause, barra de progrés, volum, pantalla completa).
2. **Galeria o timeline** d'almenys 4 seccions o capítols del vídeo, amb marca de temps clicable que fa saltar el reproductor.
3. **Formulari de comentaris** amb validació en temps real (regex, events) que desi els comentaris a `localStorage` i els mostri sense recarregar la pàgina.
4. **Crides a una API externa** (p. ex. YouTube Data API, PokéAPI, OpenWeatherMap…) que enriqueixi el contingut de la pàgina (mínim: una crida amb `fetch`/`async-await`, tractament d'errors, estat de càrrega).
5. **Disseny responsive** que funcioni correctament a mòbil, tauleta i escriptori.
6. **Accessibilitat AA**: ús correcte de `alt`, `aria-label`, focus visible, contrast adequat.
7. **Animació CSS** o **Canvas 2D** com a element decoratiu o de portada (mínim: una animació significativa).
8. **Persistència**: l'estat del reproductor (posició, volum) es guarda a `sessionStorage` i es restaura en tornar a la pàgina.

**Funcionalitats opcionals (+puntuació extra):**

- Integració amb una API de traducció automàtica dels subtítols.
- Mini-joc o interacció gamificada relacionada amb el contingut del vídeo (Phaser.js o Canvas pur).
- Mode fosc/clar amb persistència a `localStorage`.

---

## 4. Programació i criteris d'avaluació per mòdul

La pràctica avalua **tots** els resultats d'aprenentatge dels quatre mòduls. La taula de rúbrica detallada es troba a la **Secció 5**.

|Mòdul|Pes sobre la nota del mòdul|Activitats principals avaluades|
|---|---|---|
|0485 Programació|20% nota mòdul|Classes JS/TS, OOP, estructures dades, fitxers, gestió errors|
|0612 DWEC|30% nota mòdul|DOM, events, async/fetch, localStorage, frameworks|
|0615 Disseny interfícies|25% nota mòdul|Multimèdia, CSS, responsive, accessibilitat, usabilitat|
|0489 Multimèdia i mòbils|25% nota mòdul|Vídeo, àudio, animació, Canvas/motors de joc|

---

## 5. Rúbrica detallada per mòdul i resultat d'aprenentatge

> **Escala de qualificació per criteri:**
> 
> - **A — Excel·lent (9–10):** Supera els requisits; implementació robusta, documentada i creativa.
> - **B — Notable (7–8):** Compleix els requisits; implementació correcta amb petits aspectes millorables.
> - **C — Suficient (5–6):** Compleix mínimament; hi ha errors o mancances rellevants però la funcionalitat bàsica funciona.
> - **D — Insuficient (0–4):** No compleix; absent o amb errors greus que impedeixen el funcionament.

---

### MÒDUL 0485 — Programació

#### RA 1: Reconeix l'estructura d'un programa informàtic

|Codi|Criteri d'avaluació|Com s'avalua en el projecte|A|B|C|D|
|---|---|---|---|---|---|---|
|1.2|Crea projectes de desenvolupament d'aplicacions|Estructura de carpetes, `package.json` o equivalent, README amb instruccions d'arrencada|Estructura professional, scripts automatitzats, README detallat|Estructura clara, README present|Estructura mínima funcional|Sense estructura o no arrenca|
|1.3|Utilitza entorns integrats de desenvolupament|Evidència d'ús d'IDE (config VSCode, `.editorconfig`, extensió Prettier/ESLint)|Config completa, linting actiu, sense warnings|Config present, pocs warnings|Config parcial|Sense evidència d'IDE|
|1.4–1.6|Tipus de variables, constants i literals|Ús correcte de `const`/`let`, literals de plantilla, constants nomenades|Ús consistent i semàntic arreu|Ús majoritàriament correcte|Barreja `var`/`let`/`const` sense criteri|Ús indiscriminat de `var` o globals|
|1.7|Operadors del llenguatge|Ús d'operadors lògics, de comparació estricta (`===`), operador ternari, nullish coalescing|Tots els operadors usats adequadament|Ús correcte dels bàsics|Alguns errors d'operadors|Errors greus d'operadors|
|1.9|Introdueix comentaris al codi|Comentaris JSDoc a funcions i classes, comentaris de bloc on calgui|JSDoc complet, comentaris útils|JSDoc parcial o comentaris descriptius|Alguns comentaris|Sense comentaris|

**Nota RA 1 (0485):** _______ / 10

---

#### RA 2: Escriu i prova programes aplicant OOP

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|2.1–2.2|Fonaments OOP i programes simples|Codi JS organitzat en funcions i/o classes, sense procedural pur|Arquitectura clara OOP amb mòduls|Classes principals ben definides|Alguns usos de funcions|Tot procedural sense estructurar|
|2.3–2.4|Instanciació i ús de mètodes/propietats|Classes com `VideoPlayer`, `Comment`, `APIClient` instanciades i usades|Classes instanciades correctament amb mètodes|Classes presents, ús majoritari correcte|Instanciació bàsica|Sense instanciació de classes pròpies|
|2.6|Paràmetres a la crida de mètodes|Mètodes amb paràmetres ben definits (default params, destructuring)|Default params, destructuring, validació|Paràmetres correctes|Paràmetres bàsics|Sense paràmetres o incorrectes|
|2.7|Incorpora i utilitza llibreries d'objectes|Ús de llibreries externes (p. ex. Day.js, DOMPurify, Lodash) via import|Múltiples llibreries, imports correctes|Una llibreria ben integrada|Llibreria present però mal usada|Sense ús de llibreries|
|2.9|Entorn de dev per compilació/prova|Evidència de proves (DevTools, console.assert, o test unitari mínim)|Tests unitaris escrits|Proves manuals documentades|Algunes proves manuals|Sense evidència de proves|

**Nota RA 2 (0485):** _______ / 10

---

#### RA 3: Estructures de control i depuració

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|3.1–3.2|Selecció i repetició|Ús de `if/else`, `switch`, `for`, `forEach`, `map`, `filter` al codi|Ús variat i semàntic de totes les estructures|Ús correcte de les principals|Ús bàsic|Estructures absents o errònies|
|3.4|Control d'excepcions|`try/catch/finally` a les crides API i operacions localStorage|`try/catch` amb missatges d'error útils a l'UI|`try/catch` present|`try/catch` parcial|Sense gestió d'errors|
|3.5–3.6|Programes executables i depuració|El codi s'executa sense errors de consola; evidència de depuració|Zero errors consola, breakpoints documentats|Errors menors no bloquejants|Alguns errors no crítics|Errors que impedeixen funcionar|
|3.7|Comenta i documenta el codi|Comentaris expliquen el "per què", no el "què"|Comentaris de disseny i decisions|Comentaris descriptius útils|Comentaris mínims|Sense comentaris|
|3.8–3.9|Excepcions pròpies i assercions|Classe d'error custom (p. ex. `APIError`) i/o `console.assert` a punts clau|Classe d'error custom ben integrada|Gestió d'errors amb missatges clars|Error genèric capturat|Sense cap gestió|

**Nota RA 3 (0485):** _______ / 10

---

#### RA 4: OOP avançada — Classes i herència

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|4.1–4.3|Sintaxi de classe, propietats i mètodes|Almenys 2 classes amb propietats privades (`#`) i mètodes públics|Classes ben estructurades, privacitat correcta|Classes amb propietats i mètodes|Classes mínimes|Sense classes pròpies|
|4.4|Constructors|Constructors que inicialitzen l'estat de l'objecte correctament|Constructors amb validació i valors per defecte|Constructors correctes|Constructor mínim|Sense constructors|
|4.6|Visibilitat de classes i membres|Ús de `#` per propietats privades, mètodes públics ben segregats|Encapsulació completa i consistent|Privacitat en les propietats principals|Alguna propietat privada|Tot públic|
|4.7|Classes heretades|Herència entre classes del projecte (p. ex. `MediaElement` → `VideoElement`)|Herència ben justificada i implementada|Herència present i funcional|Intent d'herència|Sense herència|
|4.9|Conjunts i llibreries de classes|Mòduls JS separats per responsabilitat (`api.js`, `storage.js`, `player.js`…)|Arquitectura modular clara, imports/exports correctes|Separació en fitxers per responsabilitat|Alguns mòduls separats|Tot en un fitxer|

**Nota RA 4 (0485):** _______ / 10

---

#### RA 5: Entrada/sortida i interfície

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|5.2|Formats de visualització|Formatació de dades (dates, durades de vídeo en `mm:ss`, nombres)|Formatació consistent i localitzada|Formatació correcta|Formatació bàsica|Sense formatació|
|5.4–5.5|Fitxers per emmagatzemar informació|Lectura de fitxer JSON/VTT local (p. ex. capítols del vídeo en JSON)|Lectura i escriptura de fitxers locals gestionada|Lectura de fitxer JSON funcional|Intent de lectura de fitxer|Sense gestió de fitxers|
|5.7|Controladors d'esdeveniments|Listeners per a tots els controls del reproductor i formulari|Listeners ben organitzats, sense memory leaks|Listeners principals presents|Alguns listeners|Sense listeners o mal implementats|
|5.8|Interfícies gràfiques per a E/S|Formulari de comentaris, controls del reproductor, feedback visual|UI completa, feedback d'estat clar|UI funcional|UI mínima|UI absent o trencada|

**Nota RA 5 (0485):** _______ / 10

---

#### RA 6: Tipus avançats de dades

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|6.1|Arrays|Ús d'arrays per gestionar capítols, comentaris, resultats API|Arrays amb mètodes funcionals (`map`, `filter`, `reduce`)|Arrays usats correctament|Arrays bàsics|Sense arrays o mal usats|
|6.3–6.5|Llistes, iteradors, col·leccions|`Map`, `Set` o estructures avançades on escaigui|`Map`/`Set` usats justificadament|Ús de col·leccions simples|Arrays per a tot|Sense col·leccions|
|6.7|Expressions regulars|Regex a la validació del formulari (email, URL, camp buit)|Regex robustes amb tests|Regex funcionals|Regex bàsica|Sense regex|
|6.8–6.9|JSON i XML|Parsing de respostes JSON de l'API, gestió d'errors de parsing|Parsing robust amb validació d'esquema|Parsing JSON correcte|Parsing bàsic|Sense parsing o errors|
|6.10|Operacions agregades en col·leccions|`reduce`, `flatMap`, encadenament de mètodes en el tractament de dades|Encadenament funcional elegant|Operacions agregades presents|Alguna operació agregada|Bucles `for` per a tot|

**Nota RA 6 (0485):** _______ / 10

---

#### RA 7: OOP avançada — Herència i patrons

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|7.1–7.2|Herència i modificadors|Jerarquia de classes amb `extends`, ús de `super()`|Jerarquia ben dissenyada, `super()` correcte|Herència funcional|Intent d'herència|Sense herència|
|7.4|Sobreescriptura de mètodes|`override` de mètodes en subclasses|Sobreescriptura consistent i documentada|Sobreescriptura present|Sobreescriptura parcial|Sense sobreescriptura|
|7.7|Programes que implementen jerarquies|El projecte té ≥2 nivells de jerarquia usables|Jerarquia ben integrada al flux|Jerarquia present|Jerarquia mínima|Sense jerarquia|
|7.9–7.10|Interfícies i composició|Ús de composició (objectes dins d'objectes) o simulació d'interfícies|Composició ben justificada i documentada|Composició present|Composició mínima|Sense composició|

**Nota RA 7 (0485):** _______ / 10

---

#### RA 8 i RA 9: Bases de dades _(aplicació contextualitzada)_

> Aquests RA s'avaluen si l'alumne/a opta per persistir comentaris o dades en una **API REST pròpia** (backend) en lloc de `localStorage`. Si no, s'avaluen amb el treball de `localStorage`/`IndexedDB` com a equivalent funcional.

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|8.5–8.6 / 9.2–9.3|Emmagatzematge persistent|Comentaris i dades de l'usuari persistits (localStorage, IndexedDB o API REST)|IndexedDB o API REST amb CRUD complet|localStorage estructurat i robust|localStorage bàsic funcional|Sense persistència|
|9.4–9.6|Recuperació i visualització de dades|Comentaris recuperats i mostrats en carregar la pàgina|Paginació o filtre de comentaris|Recuperació i visualització correcta|Recuperació bàsica|Sense recuperació|
|9.7|Gestió CRUD|Create + Read com a mínim; Update i Delete opcionals (extra)|CRUD complet amb confirmació|Create + Read funcionals|Create funcional|Sense CRUD|

**Nota RA 8–9 (0485):** _______ / 10

---

### MÒDUL 0612 — Desenvolupament Web en Entorn Client (DWEC)

#### RA 1: Arquitectures i tecnologies client web

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|1.1–1.2|Models d'execució client vs servidor|`README` explica decisions client-side; JS s'executa al navegador correctament|Documentació tècnica clara de l'arquitectura|Decisions documentades breument|Menció superficial|Sense documentació|
|1.3–1.4|Llenguatges clients web|Ús de JS modern (ES2020+), opcionalitat de TypeScript|JS modern amb features avançades|JS modern correcte|JS bàsic|JS obsolet o errors sintàctics|
|1.6|Integració HTML + JS|JS extern ben vinculat, `defer`/`type="module"` correctes|`type="module"` amb imports/exports|`defer` i JS extern|JS inline mínim|JS inline massiu o sense `defer`|
|1.7|Eines de programació i prova|DevTools, Lighthouse, validators HTML/CSS usats|Informe Lighthouse present, 0 errors validator|Alguna eina de validació usada|Menció d'eines|Sense eines de validació|

**Nota RA 1 (0612):** _______ / 10

---

#### RA 2: Sentències simples i sintaxi

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|2.2–2.3|Variables i àmbit|`const`/`let` en àmbit correcte, sense globals innecessàries|Tot en mòduls, zero globals, closures correctes|Àmbit correcte, molt poques globals|Alguna global|Globals massives o `var` generalitzat|
|2.4|Conversions de tipus|Type coercion gestionat (ús de `Number()`, `String()`, `Boolean()` explícit)|Conversions explícites arreu|Conversions majoritàriament explícites|Alguna conversió explícita|Coercion implícita i errònia|
|2.5–2.6|Decisió i bucles|`if/else`, `switch`, `for/of`, `while` ben usats|Tots els tipus, ben triats per context|Principals correctament|Bàsics|Errors greus o absència|
|2.8|Eines per a documentació|JSDoc, `README`, comentaris inline|JSDoc complet + README|JSDoc parcial|Comentaris mínims|Sense documentació|

**Nota RA 2 (0612):** _______ / 10

---

#### RA 3: Objectes predefinits del llenguatge

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|3.2–3.3|Objectes de finestra i document|Ús de `window`, `document`, `history`, `location`|Ús avançat i justificat|Ús correcte dels principals|Ús bàsic|Ús incorrecte o absent|
|3.4|Generació de text/etiquetes dinàmiques|`innerHTML`, `textContent`, `createElement` per mostrar comentaris i dades API|`createElement` + `textContent` (segur)|`innerHTML` amb sanitització|`innerHTML` directe|Sense generació dinàmica|
|3.5|Interacció amb l'usuari|`prompt`/`confirm` evitats; notificacions UI pròpies|Notificacions UI personalitzades|Alertes UI simples|`alert` puntual|Sense feedback a l'usuari|
|3.7|Emmagatzematge al navegador|`localStorage` i `sessionStorage` usats correctament|Ús de tots dos amb clau consistent|`localStorage` ben usat|`localStorage` funcional|Sense ús o amb errors|
|3.8|Depuració i documentació|Codi net, sense `console.log` residuals en producció|Codi net, `console.error` útils, depurar documentat|Poc codi de depuració residual|Alguns `console.log` residuals|Molts `console.log` residuals|

**Nota RA 3 (0612):** _______ / 10

---

#### RA 4: Estructures definides per l'usuari

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|4.1–4.2|Funcions predefinides i pròpies|Separació en funcions amb responsabilitat única (SRP)|Funcions pures, SRP estricte|Funcions ben separades|Funcions presents però grans|Tot en un bloc|
|4.3–4.5|Arrays i operacions agregades|Ús de `map`, `filter`, `reduce`, `find` per als comentaris i dades|Encadenament elegant i eficient|Mètodes funcionals presents|Alguns mètodes|Bucles `for` per a tot|
|4.6–4.9|OOP al client|Classe `VideoPlayer`, `CommentManager`, `APIService` ben definides|Patró de disseny aplicat (p. ex. Observer, Module)|Classes ben estructurades|Classes mínimes|Sense classes|
|4.10|Patrons de disseny|Module pattern, Observer, o Singleton aplicat conscientemente|Patró documentat i justificat|Patró present|Intent de patró|Sense patrons|
|4.11|Depurar i documentar|Codi revisat, JSDoc, sense dead code|JSDoc complet, zero dead code|JSDoc parcial|Algun comentari|Sense documentació|

**Nota RA 4 (0612):** _______ / 10

---

#### RA 5: Esdeveniments

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|5.1–5.3|Captura i tipus d'esdeveniments|`click`, `input`, `change`, `keydown`, `timeupdate` (vídeo), `loadedmetadata`|Tots els events pertinents capturats|Principals events capturats|Events bàsics|Sense events o inline HTML|
|5.4|Codi que captura i usa events|`addEventListener` per a tots els controls; delegació d'events|Delegació d'events, zero `onclick` inline|`addEventListener` consistent|Barreja inline i listener|Tot inline `onclick`|
|5.5–5.6|Formularis i validació|Formulari de comentaris validat (camp buit, longitud, format)|Validació completa amb feedback visual|Validació funcional|Validació bàsica|Sense validació|
|5.7|Expressions regulars|Regex per validar email, URL o format de text al formulari|Regex robustes i testades|Regex funcionals|Regex bàsica|Sense regex|
|5.8|Prova i documentació|Proves manuals documentades als comentaris o README|Tests documentats i resultats|Proves mencionades|Proves superficials|Sense proves|

**Nota RA 5 (0612):** _______ / 10

---

#### RA 6: Model d'objectes del document (DOM)

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|6.1–6.2|Model DOM|Comprensió demostrada: travessa el DOM correctament|Ús de `querySelector`, `closest`, `querySelectorAll` eficient|`getElementById`/`querySelector` correctes|Selectors bàsics|Selectors incorrectes|
|6.3–6.4|Accés i modificació de l'estructura|Crea elements per als comentaris, afegeix/elimina capítols dinàmicament|`createElement` + `append`, fragments de document|Creació i inserció correcta|Creació bàsica|`innerHTML` massiu insegur|
|6.5|Accions als events del model|Event delegation, `stopPropagation` on calgui|Delegation + bubbling gestionat|Listeners ben assignats|Listeners bàsics|Listeners incorrectes|
|6.7–6.8|Compatibilitat i separació de capes|HTML (estructura), CSS (presentació), JS (comportament) separats|Separació estricta de les tres capes|Bona separació, petits escapes|Separació parcial|Tot barrejat|

**Nota RA 6 (0612):** _______ / 10

---

#### RA 7: Comunicació asíncrona (AJAX/Fetch)

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|7.1–7.2|Avantatges i mecanismes async|Ús justificat de `fetch` amb `async/await`|`async/await` + gestió de concurrència (`Promise.all`)|`async/await` correcte|`fetch` bàsic|`.then()` imbricat sense gestió errors|
|7.3–7.5|Ús i actualització dinàmica|La resposta de l'API s'injecta al DOM sense recarregar|Injecció eficient, estat de càrrega visual|Injecció correcta|Injecció bàsica|Sense actualització dinàmica|
|7.6|Formats d'enviament/recepció|JSON parsejat i validat correctament; headers correctes|Validació d'esquema, headers ben posats|JSON parsejat correctament|JSON parsejat bàsic|Errors de parsing sense gestionar|
|7.8–7.9|Frameworks i llibreries|Ús d'Axios, o API nativa `fetch` ben encapsulada|Client API reutilitzable i ben abstret|Servei API separat|`fetch` funcional|`fetch` sense abstracció|

**Nota RA 7 (0612):** _______ / 10

---

### MÒDUL 0615 — Disseny d'Interfícies Web

#### RA 1: Planificació de la interfície

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|1.1–1.2|Comunicació visual, colors i tipografia|Paleta de colors coherent, tipografia llegible, contrast WCAG AA|Guia d'estil documentada, tots els contrastos superats|Paleta coherent, contrast suficient|Algun problema de contrast|Colors aleatoris, contrast insuficient|
|1.3|Alternatives per a la presentació|Decisió justificada sobre layout (grid/flex, seccions, tabs…)|Maquetació multiformat justificada en documentació|Layout consistent i clar|Layout funcional|Layout confús|
|1.4|Guia d'estil|Variables CSS (`--color-primary`, `--font-body`…) definides i usades|Guia CSS completa, totes les variables|Variables CSS presents|Alguna variable CSS|Valors hardcoded arreu|
|1.5–1.6|Tecnologies de disseny i plantilles|Ús de CSS modern (grid, flex, custom properties, cascade layers)|Grid + Flex + Custom Properties + Layers|Grid o Flex + Custom Properties|Grid o Flex|CSS bàsic sense grid ni flex|

**Nota RA 1 (0615):** _______ / 10

---

#### RA 2: Interfícies homogènies amb estils

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|2.1–2.3|Modificació HTML, estils directes i externs|CSS en fitxer extern, cap estil inline llevat d'excepcions justificades|CSS modular per components, zero inline|CSS extern, molt poc inline|CSS extern bàsic|CSS inline massiu|
|2.5–2.7|Redefinició i classes d'estil|Classes semàntiques BEM o similar; redefinició d'estils base|BEM consistent arreu|Classes semàntiques|Classes descriptives|Classes genèriques (`div1`, `box`)|
|2.8|Validació de fulls d'estils|CSS validat amb W3C CSS Validator o equivalent|0 errors, 0 warnings al validator|0 errors, alguns warnings|Pocs errors|Molts errors|
|2.9|Responsive design|Media queries o CSS Container Queries; layout funcional a mòbil/tauleta/PC|Container Queries + fluid typography|Media queries ben triades|Media queries bàsiques|Sense responsive|
|2.10|Preprocessadors|Ús de SCSS/Sass, o CSS modern equivalent (nesting natiu)|SCSS modular amb parcials i mixins|SCSS funcional|CSS nesting natiu|CSS pur sense preprocessador|

**Nota RA 2 (0615):** _______ / 10

---

#### RA 3: Preparació d'arxius multimèdia per al web

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|3.1|Llicències i drets d'autor|Tots els recursos (música, imatges, fonts) amb llicència declarada al README|Llicències detallades per a cada recurs|Llicències mencionades globalment|Menció general de llicències|Sense menció de llicències|
|3.2|Formats adequats|Vídeo: MP4+WebM; imatges: WebP o SVG; àudio: MP3/OGG|Tots els formats optimitzats per web|Formats principals correctes|MP4 i JPG/PNG|Formats pesants sense optimitzar|
|3.3–3.5|Eines de tractament multimèdia|Evidència d'edició (DaVinci Resolve, Kdenlive, Audacity, GIMP/Figma…)|Edició professional, narració clara, subtítols|Edició correcta, so net|Edició bàsica|Vídeo sense editar|
|3.6|Animacions a partir d'imatges|Títols animats, transicions o outro al vídeo; o animació CSS en el web|Animació als dos: vídeo i web|Animació en un dels dos|Intent d'animació|Sense animació|
|3.7|Importació/exportació en múltiples formats|MP4 exportat + WebM + thumbnail PNG|Tres formats exportats|Dos formats|MP4|Un sol format sense optimitzar|
|3.8|Guia d'estil aplicada|El vídeo segueix els mateixos colors/tipografia que el web|Coherència total vídeo-web|Coherència parcial|Poc coherent|Cap coherència|

**Nota RA 3 (0615):** _______ / 10

---

#### RA 4: Integració de contingut multimèdia en documents web

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|4.1–4.2|Tecnologies multimèdia i configuració de navegadors|Ús de l'element `<video>` natiu + atributs `preload`, `poster`, `crossorigin`|Tots els atributs ben configurats, fallback present|Atributs principals presents|`<video>` bàsic|`<iframe>` de YouTube sense implementació pròpia|
|4.4|Codi generat per eines|Si s'usa un editor extern, el codi resultant és comprès i ajustat|Codi net i ajustat a mà|Codi majoritàriament net|Codi lleugerament modificat|Codi generat sense modificar|
|4.5|Afegeix elements multimèdia|Vídeo, imatges optimitzades i (opcional) àudio integrats correctament|Tots els elements multimèdia ben integrats|Vídeo i imatges correctes|Vídeo integrat|Vídeo extern incrustrat sense control|
|4.6|Afegeix interactivitat|Controls de vídeo personalitzats, timeline de capítols clicable|Controls + capítols + feedback d'estat|Controls personalitzats funcionals|Controls bàsics|Controls natius del navegador sense personalitzar|
|4.7|Verificació en navegadors i dispositius|Provat en ≥2 navegadors (Chrome + Firefox o Safari) i en mòbil|Provat en 3+ entorns, evidència de captures|Provat en 2 navegadors|Provat en 1 navegador|Sense proves cross-browser|

**Nota RA 4 (0615):** _______ / 10

---

#### RA 5: Accessibilitat

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|5.1–5.2|Necessitat i anàlisi d'accessibilitat|Auditoria d'accessibilitat documentada (Lighthouse, WAVE, axe)|Informe complet d'auditoria amb correccions|Informe present|Menció d'auditoria|Sense auditoria|
|5.3|Principis WCAG|WCAG 2.1 AA: perceptible, operable, comprensible, robust|Les 4 pautes cobertes i documentades|3 pautes cobertes|2 pautes|1 pauta o cap|
|5.4–5.5|Errors i nivell de conformitat|Puntuació Lighthouse Accessibility ≥90|≥95|≥90|≥75|<75|
|5.6–5.7|Verificació externa i cross-browser|WAVE sense errors, navegació per teclat funcional|WAVE 0 errors + navegació teclat completa|WAVE <5 errors|WAVE <10 errors|WAVE errors greus|
|5.8|SEO i visibilitat|`<meta>` description, Open Graph, `<title>` descriptiu, headings jerarquics|OG complet + Schema.org bàsic|Metes + titles correctes|Meta description|Sense metes|

**Nota RA 5 (0615):** _______ / 10

---

#### RA 6: Usabilitat

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|6.1|Anàlisi d'usabilitat|Autoavaluació heurística (Nielsen) documentada al README|Anàlisi de les 10 heurístiques aplicades|5+ heurístiques analitzades|Menció d'usabilitat|Sense anàlisi|
|6.2|Estàndards web|HTML5 semàntic vàlid (W3C Markup Validator: 0 errors)|0 errors + 0 warnings|0 errors|<5 errors|Molts errors|
|6.3|Adequació a objectiu i usuari|La pàgina principal comunica clarament el contingut del vídeo i a qui va dirigit|Proposta de valor clara i consistent|Propòsit clar|Propòsit parcial|Confús|
|6.4|Navegació amb diferents perifèrics|Navegació per teclat completa (Tab, Enter, Space, Esc)|Navegació teclat + lector de pantalla|Navegació teclat|Tab order correcte|Sense suport teclat|
|6.5–6.6|Tècniques de verificació i cross-browser|Test d'usabilitat informal (1 persona externa) documentat + cross-browser|Test documentat + correcció implementada|Test documentat|Test mencionat|Sense test|

**Nota RA 6 (0615):** _______ / 10

---

### MÒDUL 0489 — Programació Multimèdia i Dispositius Mòbils

#### RA 1: Tecnologies per a dispositius mòbils

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|1.1–1.2|Limitacions i tecnologies mòbils|El web funciona correctament en un dispositiu mòbil real o emulat|Provat en dispositiu real + Lighthouse Mobile ≥85|Provat en DevTools mobile + funcional|Adaptat mínimament per mòbil|Trencament en mòbil|
|1.3|Entorns de treball per a mòbil|Ús de DevTools responsive, Lighthouse Mobile, BrowserStack o similar|Provat en ≥2 dispositius/emuladors documentats|DevTools responsive usat|Menció d'emulador|Sense proves mòbil|
|1.6–1.7|Anàlisi i modificació d'aplicacions existents|Revisió i adaptació d'un component existent (p. ex. un plugin de reproductor)|Adaptat, documentat i millorat|Adaptat correctament|Adaptat mínimament|Copiat sense adaptar|
|1.8|Emuladors|Captures de pantalla d'emulador al README|Captures en ≥3 resolucions|Captures en 2 resolucions|1 captura|Sense captures|

**Nota RA 1 (0489):** _______ / 10

---

#### RA 2: Aplicacions per a dispositius mòbils

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|2.1|Estructura de classes|Classes ben estructurades i documentades (ja avaluat a 0485/0612; aquí és aplicació mòbil)|Arquitectura de classes orientada a reutilització|Classes ben definides|Classes presents|Sense classes|
|2.3–2.4|Connectivitat i sensors|Ús de `navigator.mediaDevices` (càmera/micròfon per a gravació) o sensors (`DeviceOrientation`)|Accés a càmera o sensor integrat funcionalment|Intent d'accés a sensor|Permís sol·licitat|Sense accés a APIs de sensor|
|2.5–2.6|HTTP i persistència|`fetch` sobre HTTPS + localStorage/IndexedDB (ja avaluat parcialment a 0612)|HTTPS + IndexedDB per a grans col·leccions|HTTPS + localStorage|HTTP + localStorage|HTTP sense persistència|
|2.8|Empaquetament i desplegament|El web és accessible des d'un dispositiu real (servidor local o hostatjat)|Publicat a GitHub Pages, Netlify o similar|Servit en local accessible des de mòbil|Obert amb `file://`|Sense accés extern|
|2.9–2.10|Documentació i permisos|README documenta permisos necessaris (càmera, notificacions si n'hi ha)|Permisos documentats + UX de sol·licitud|Permisos mencionats|Permís inclòs|Sense documentació de permisos|

**Nota RA 2 (0489):** _______ / 10

---

#### RA 3: Programes amb continguts multimèdia

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|3.1–3.2|Entorns i classes multimèdia|Ús de les APIs natives del navegador: `HTMLVideoElement`, `HTMLAudioElement`, `MediaStream`|APIs natives usades i documentades|APIs natives presents|API de vídeo bàsica|`<video>` sense cap API JS|
|3.3–3.4|Conversió i processament|Canvi de format o resolució via `<canvas>` (captura de frame del vídeo)|Frame capture implementat i exportable|Frame capture present|Intent de captura|Sense processament|
|3.5|Gestió d'esdeveniments multimèdia|Events de vídeo: `play`, `pause`, `ended`, `timeupdate`, `error` gestionats|Tots els events amb feedback UI|4+ events gestionats|2+ events|1 event o cap|
|3.6–3.7|Animació i reproducció|Animació CSS o Canvas + controls de reproducció personalitzats|Animació + controls integrats coherentment|Animació o controls ben fets|Un dels dos bàsic|Sense animació ni controls|
|3.8|Depurar i documentar|Codi multimèdia documentat, errors de media capturats|Documentació + gestió d'errors de xarxa/media|Documentació present|Mínima documentació|Sense documentació|

**Nota RA 3 (0489):** _______ / 10

---

#### RA 4: Motors de jocs _(opcional/extra en el context d'aquest projecte)_

> S'avalua si l'alumne/a integra un mini-joc o component interactiu amb Phaser.js o Canvas pur com a element addicional de la web.

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|4.1–4.2|Arquitectura de joc 2D|Si hi ha joc: loop de joc, escenes, sprites identificables|Arquitectura de joc completa amb escenes|Joc funcional amb loop|Mini-joc bàsic|Absent o no funcional|
|4.3–4.4|Entorns i motors|Phaser.js o Canvas pur, ben integrat al web|Motor integrat sense conflictes amb la resta|Motor integrat|Canvas pur|Absent|
|4.5–4.6|Blocs funcionals i escena gràfica|Escena amb background, personatge i col·lisió mínima|Joc complet amb nivell funcional|Joc parcial|Prototip|Absent|

**Nota RA 4 (0489):** _______ / 10 _(extra si no s'ha marcat com a obligatori)_

---

#### RA 5: Jocs 2D i 3D _(opcional/extra)_

|Codi|Criteri|Com s'avalua|A|B|C|D|
|---|---|---|---|---|---|---|
|5.1–5.3|Lògica, objectes i escenes|Lògica de joc clara, objectes amb propietats, escena jugable|Disseny de joc complet documentat|Lògica i escena presents|Lògica bàsica|Absent|
|5.5–5.6|Físiques i so|Col·lisions, gravetat i efectes de so al joc|Físiques + so integrats|Físiques o so|Un dels dos parcial|Absent|
|5.9–5.10|Proves i documentació|Joc testat, bugs documentats, phases documentades|Document de disseny + test report|Documentació del joc|Menció del joc|Absent|

**Nota RA 5 (0489):** _______ / 10 _(extra si no s'ha marcat com a obligatori)_

---

## 6. Resum de puntuació per mòdul

### Mòdul 0485 — Programació

|Resultat d'Aprenentatge|Nota /10|
|---|---|
|RA 1 — Estructura del programa||
|RA 2 — OOP bàsica||15%|
|RA 3 — Estructures de control||
|RA 4 — OOP avançada (classes)||
|RA 5 — Entrada/sortida||
|RA 6 — Tipus avançats de dades||
|RA 7 — Herència i patrons||
|RA 8–9 — Persistència de dades||

---

### Mòdul 0612 — DWEC

|Resultat d'Aprenentatge|Nota /10|
|---|---|
|RA 1 — Arquitectures i tecnologies||
|RA 2 — Sentències i sintaxi||
|RA 3 — Objectes predefinits||
|RA 4 — Estructures d'usuari||
|RA 5 — Esdeveniments||
|RA 6 — DOM||
|RA 7 — Comunicació asíncrona||

---

### Mòdul 0615 — Disseny d'interfícies web

|Resultat d'Aprenentatge|Nota /10|
|---|---|
|RA 1 — Planificació interfície||
|RA 2 — Estils i homogeneïtat||
|RA 3 — Preparació multimèdia||
|RA 4 — Integració multimèdia||
|RA 5 — Accessibilitat||
|RA 6 — Usabilitat||

---

### Mòdul 0489 — Programació multimèdia i dispositius mòbils

|Resultat d'Aprenentatge|Nota /10|
|---|---|
|RA 1 — Tecnologies mòbils||
|RA 2 — Aplicacions mòbils||
|RA 3 — Continguts multimèdia||
|RA 4 — Motors de jocs (extra)||
|RA 5 — Jocs 2D/3D (extra)||

---

## 7. Penalitzacions

|Situació|Penalització|
|---|---|
|Lliurament fora de termini (cada dia addicional)|–0,5 punts addicionals|
|Codi copiat d'un altre alumne/a (plagi)|0 en tots els mòduls|
|Vídeo íntegrament generat per IA sense edició pròpia|–3 punts a la nota RA 3 (0615)|
|Recursos sense llicència declarada|–1 punt a RA 3 (0615)|
|Errors de consola greus que impedeixen funcionar el web|–2 punts a la nota RA corresponent|

---

## 8. Puntuació extra

|Millora|Mòdul beneficiat|Punts extra (màx.)|
|---|---|---|
|Joc integrat amb Phaser.js|0489 RA4/RA5|+2|
|Mode fosc/clar amb persistència|0612 RA3|+0,5|
|Subtítols `.vtt` carregats dinàmicament|0615 RA4|+0,5|
|Versió WebM del vídeo|0615 RA3|+0,5|
|Test unitari amb Vitest|0485 RA2|+1|
|Publicació a GitHub Pages / Netlify|0489 RA2|+0,5|

---

## 10. Lliurament

- **Format:** Repositori Git (GitHub) amb **historial de commits significatiu**.
- **Contingut mínim del repositori:**
    - Tot el codi font.
    - El vídeo a `assets/video/` (o enllaç a servidor extern si el fitxer és >50 MB).
    - `README.md` amb: descripció, tecnologies, instruccions d'arrencada, llicències, captures de pantalla, informe d'accessibilitat i usabilitat.
- **URL de demostració** (GitHub Pages, Netlify, Vercel…) inclosa al `README.md`.
- El docent avalua el codi i el producte final usant la rúbrica d'aquest document.
