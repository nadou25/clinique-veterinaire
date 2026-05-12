# Patte & Plume — Clinique Vétérinaire

Site vitrine one-page premium pour une clinique vétérinaire moderne à Paris.
Design clean, professionnel et chaleureux — palette teal + cream, multilingue FR/EN/ES.

🔗 **Démo live** : <https://nadnad250.github.io/clinique-veterinaire/>

## ✨ Caractéristiques

- **Multilingue FR / EN / ES** avec switcher dropdown élégant (drapeaux + noms complets), persistence localStorage
- **Design premium** : mesh gradient animé, Bricolage Grotesque, Instrument Serif italic, paw prints flottants, marquee, ken-burns
- **Mobile-first** : touch targets ≥ 44 px, fluid typography (clamp), safe-area iPhone, no iOS zoom au focus
- **WCAG AA** : contraste validé sur tous les combos, focus-visible, aria-labels, `prefers-reduced-motion` complet
- **Performance** : preload du LCP, fetchpriority, AOS désactivé sur mobile, scroll-driven CSS animations
- **Pet picker visuel** : 4 radio cards avec photos animées (Chien/Chat/NAC/Autre) au lieu d'un select
- **Témoignages auto-rotation** : 5.5s, pause au hover, dots de pagination, active state
- **Carte Urgences** : palette corail (rouge adouci) avec téléphone cliquable
- **CTA mobile sticky** : apparaît après le hero, se cache sur la section Contact

## 🗂️ Structure

```
clinique-veterinaire/
├── index.html                  # Single-file autonome (118 Ko)
├── img/                        # 6 photos haute résolution (ChatGPT generated)
│   ├── beagle-portrait.png
│   ├── vet-cat-persian.png
│   ├── vet-tablet.png
│   ├── team-duo.png
│   ├── clinic-facade.png
│   └── reception-golden.png
├── .nojekyll                   # GitHub Pages : sert les fichiers _* tel quel
└── README.md
```

## 🚀 Lancement local

```bash
cd clinique-veterinaire
python -m http.server 8000
```

Puis ouvrir <http://localhost:8000>.

## 🎨 Stack

- **HTML5 sémantique** (single-file autonome, zéro build)
- **Tailwind CSS via CDN** (avec config étendue inline : palette `brand` teal, `alert` coral, `cream`, `ink`, `ash`)
- **Vanilla JS** (i18n, lang dropdown, magnetic buttons rAF-throttled, testimonials carousel, pet picker)
- **AOS** (animations on scroll, désactivé < 640 px)
- **Lucide icons**
- Google Fonts : Bricolage Grotesque, Instrument Serif, Plus Jakarta Sans

## 📦 Sections (one-page)

1. **Header sticky** — Logo + nav + lang switcher dropdown + CTA "Prendre RDV"
2. **Hero split** — Titre + photo beagle + carte flottante prochain créneau + 4,9/5 Google Maps
3. **Marquee** — Compassion · Expertise · Bienveillance · Urgences 7j/7
4. **Services** — Carte teal "Programme" avec ECG line + 4 mini-cartes (Consultation/Vaccination/Chirurgie/Urgences corail)
5. **À propos** — Photo team duo + sticker "15 ans" + 3 stats animés + checklist
6. **Équipe** — 4 vétérinaires (Dr. Roux · Lambert · Bardet · Hadi)
7. **Témoignages** — 4 avis auto-rotation avec dots
8. **CTA finale** — Bandeau teal + photo golden
9. **Contact** — Infos + formulaire (autocomplete + pet picker visuel + datetime-local)
10. **Footer** — 4 colonnes + newsletter

## 📄 Licence

Code privé — usage commercial réservé.
