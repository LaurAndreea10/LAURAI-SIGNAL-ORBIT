# Accessibility — LaurAi Signal Orbit

Versiunea curentă urmărește o experiență utilizabilă cu tastatura, screen readere, zoom, contrast ridicat și mișcare redusă.

## Implementat

### Navigare
- skip link către conținutul principal;
- skip link către editor;
- landmarks semantice (`header`, `nav`, `main`, `section`, `aside`);
- taburi cu `role="tablist"`, `role="tab"` și `role="tabpanel"`;
- `aria-controls` și `aria-selected`;
- schimbarea taburilor cu tastele `ArrowLeft` și `ArrowRight`;
- toate acțiunile principale sunt elemente `<button>` native.

### Focus și tastatură
- indicator de focus de 3 px, cu contrast ridicat;
- controale suficient de mari pentru interacțiune tactilă și utilizatori cu mobilitate redusă;
- exportul poate primi focus;
- shortcut `Ctrl/Cmd + E` pentru Export.

### Vizual
- temă dark/light;
- mod High Contrast;
- text secundar cu contrast crescut;
- responsive până la 320 px;
- informația de status nu se bazează exclusiv pe culoare.

### Mișcare
- mod Reduce Motion controlabil din interfață;
- suport pentru `prefers-reduced-motion: reduce`;
- eliminarea animațiilor și tranzițiilor când reducerea mișcării este activă.

### Screen readers
- labels asociate explicit câmpurilor;
- elementele decorative folosesc `aria-hidden="true"`;
- feedback-ul pentru copy/export folosește `role="status"` și `aria-live="polite"`;
- secțiunile de preview și audit au nume accesibile.

### Semnătura exportată
- tabelele decorative folosesc `role="presentation"`;
- linkurile sunt reale (`mailto:`, website, LinkedIn, GitHub, CodePen);
- statusul include text explicit;
- semnătura nu necesită JavaScript;
- nu există fonturi externe obligatorii.

## Recomandări de testare

Testare manuală recomandată cu:

1. tastatura fără mouse;
2. zoom browser la 200%;
3. Windows High Contrast / Forced Colors;
4. `prefers-reduced-motion` activ;
5. NVDA + Chrome/Firefox pe Windows;
6. VoiceOver + Safari pe macOS/iOS;
7. TalkBack + Chrome pe Android.

## Țintă

Obiectivul proiectului este alinierea progresivă la **WCAG 2.2 Level AA**, în limitele unui demo front-end și ale constrângerilor specifice HTML-ului pentru semnături email.

## Probleme / contribuții

Dacă găsești o problemă de accesibilitate, deschide un issue în repository și menționează:

- tehnologia asistivă;
- browserul;
- sistemul de operare;
- pașii de reproducere;
- comportamentul așteptat.