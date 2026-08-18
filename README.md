# LaurAi · Signal Orbit

**Email Signature Studio** — un studio interactiv pentru creare, testare, personalizare și export de semnături email, construit în jurul identității profesionale LaurAi.

## Live

GitHub Pages: `https://laurandreea10.github.io/LAURAI-SIGNAL-ORBIT/`

> Dacă pagina nu este încă activă, în repository mergi la **Settings → Pages** și setează **Source: Deploy from a branch**, **Branch: main**, **Folder: / (root)**, apoi Save.

## Concept

Signal Orbit combină un limbaj vizual inspirat de sisteme de alertă și interfețe cosmice cu cerințele practice ale unei semnături email: HTML pe tabele, stiluri inline, linkuri directe și export fără JavaScript.

Presetul implicit folosește identitatea LaurAi:

- Laura Andreea
- Front-end CRM & Dashboard Developer
- CRM · Marketing · Front-end
- Iași · România · EEST
- Portofoliu, LinkedIn, GitHub și CodePen

## Funcționalități

- editor live pentru identitate, contacte și status;
- template-uri LaurAi, Signal Orbit, Email Alerts, Corporate și Minimal;
- preview Gmail, Outlook și Apple Mail;
- preview desktop, 375 px și 320 px;
- simulare email dark mode;
- audit live pentru accesibilitate și compatibilitate;
- HTML email-safe;
- plain-text fallback;
- export JSON și vCard;
- copiere în clipboard;
- download local;
- persistență în `localStorage`;
- RO / EN;
- dark / light UI;
- high-contrast mode;
- reduced-motion mode.

## Accesibilitate

Proiectul include măsuri explicite pentru utilizatorii cu dizabilități:

- două **skip links** pentru acces rapid la conținut și editor;
- landmarks semantice (`header`, `main`, `nav`, `section`, `aside`);
- tablist cu `role="tab"`, `aria-controls` și `aria-selected`;
- navigare între taburi cu săgețile stânga/dreapta;
- focus vizibil cu contrast ridicat;
- controale de minimum ~40 px pentru interacțiune mai ușoară;
- toate câmpurile au `label` asociat;
- mod **High Contrast**;
- mod **Reduce Motion** plus suport `prefers-reduced-motion`;
- statusurile sunt comunicate prin text și culoare, nu doar prin culoare;
- feedback de copiere prin `role="status"` și `aria-live="polite"`;
- elementele decorative sunt ascunse de screen reader cu `aria-hidden`;
- output-ul exportat este accesibil din tastatură;
- layout responsive până la 320 px.

Vezi și [`ACCESSIBILITY.md`](ACCESSIBILITY.md).

## Compatibilitate email

Semnătura exportată folosește:

- `<table role="presentation">`;
- stiluri inline;
- fonturi system-safe (`Arial`, `Helvetica`, sans-serif);
- fără JavaScript în semnătura exportată;
- fără fonturi externe;
- fără imagini obligatorii.

Interfața de studio folosește JavaScript, dar codul copiat/exportat pentru semnătură nu depinde de JavaScript.

## Structură

```text
LAURAI-SIGNAL-ORBIT/
├── index.html
├── README.md
├── CHANGELOG.md
├── ACCESSIBILITY.md
└── .nojekyll
```

## Comenzi rapide

- `Ctrl/Cmd + E` — deschide secțiunea Export;
- `← / →` — schimbă taburile când focusul se află pe navigarea principală;
- `Tab / Shift+Tab` — navigare completă prin controale.

## Istoric versiuni

Istoricul detaliat este în [`CHANGELOG.md`](CHANGELOG.md).

Versiunea curentă: **v4.2 — Accessibility First**.

## Tehnologii

- HTML5
- CSS3
- Vanilla JavaScript
- localStorage
- GitHub Pages

## Autor

**Laura Andreea · LaurAi**  
Front-end CRM & Dashboard Developer

- Portfolio: `https://laurandreea10.github.io/codepen-portfolio/`
- GitHub: `https://github.com/LaurAndreea10`
- CodePen: `https://codepen.io/Laura-Andreea-the-typescripter`

## License

Personal portfolio / CodePen challenge project. Reuse is permitted with attribution unless otherwise specified.