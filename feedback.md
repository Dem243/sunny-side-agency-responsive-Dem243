# Feedback Automatisé
## Feedback HTML
❌ Ligne 63 : Tag must be paired, no start tag: [ </h2> ] → Fermer la balise.
❌ Ligne 73 : Tag must be paired, missing: [ </h3> ], start tag match failed [ <h3> ] on line 63. → Fermer la balise.
❌ Ligne 75 : Tag must be paired, no start tag: [ </h2> ] → Fermer la balise.
❌ Ligne 81 : Tag must be paired, missing: [ </h3> ], start tag match failed [ <h3> ] on line 75. → Fermer la balise.
## Feedback CSS enrichi

### Utilisation des unités CSS :
- px : 11
- em : 8
- rem : 30
- % : 0
- vh : 3
- vw : 2

✅ Bon usage des unités relatives pour le responsive.

### Vérification des Media Queries :
❌ Media query pour tablette absente → Ajouter `@media (min-width: 768px) and (max-width: 1024px)`.

✅ @media (screen and (max-width: 425px)) → MOBILE
✅ Le sélecteur `header.bg-banniere` redéfinit : background-image, min-height
✅ Le sélecteur `.list-header` redéfinit : display
✅ Le sélecteur `.menu-icon` redéfinit : display, padding-right
✅ Le sélecteur `input[type="checkbox"]` redéfinit : display
✅ Le sélecteur `input[type="checkbox"]:checked+ul` redéfinit : display, flex-direction, align-items, justify-content, position, top, left, max-height, min-width, background-color, margin, padding-top, padding-bottom, font-size, border-bottom
✅ Le sélecteur `.navbar a.cta-contact` redéfinit : background-color, color, padding, font-weight
✅ Le sélecteur `.title-banniere` redéfinit : font-size
✅ Le sélecteur `.article` redéfinit : flex-direction
✅ Le sélecteur `.article-change` redéfinit : flex-direction
✅ Le sélecteur `.article div` redéfinit : min-width, min-height, text-align, align-items
✅ Le sélecteur `.article div.contenu-article` redéfinit : min-height
✅ Le sélecteur `.transform-img` redéfinit : background-image
✅ Le sélecteur `.stand-img` redéfinit : background-image
✅ Le sélecteur `.graphic-design` redéfinit : background-image, background-size
✅ Le sélecteur `.photograph` redéfinit : background-image, background-size, background-position
✅ Le sélecteur `p` redéfinit : font-size
✅ Le sélecteur `h2` redéfinit : font-size
✅ Le sélecteur `.contain-test` redéfinit : flex-direction, gap
✅ Le sélecteur `.container-img` redéfinit : flex-wrap
✅ Le sélecteur `.container-img div` redéfinit : min-width, height
✅ Le sélecteur `.item-img1` redéfinit : background-image, background-size
✅ Le sélecteur `.item-img2` redéfinit : background-image, background-position
✅ Le sélecteur `.item-img3` redéfinit : background-image
✅ Le sélecteur `.item-img4` redéfinit : background-image
✅ Le sélecteur `footer h4` redéfinit : font-size
✅ Le sélecteur `nav.menu-footer ul` redéfinit : font-size
✅ Le sélecteur `footer .lien-icone` redéfinit : display, gap
✅ Le sélecteur `footer .mentions` redéfinit : font-size
✅ Le sélecteur `.mentions a` redéfinit : text-decoration

### Couverture responsive
✅ Responsive mobile détecté.
⚠️ Responsive tablette absent.


## Évaluation automatique (sur 12 points)

**1. Utilisation des Media Queries** : 3/3
**2. Adaptabilité & Cohérence Responsive** : 3/3
**3. Navigation & Accessibilité Mobile** : 2/3
**4. Validation CSS & Tests** : 3/3

**Note finale** : **11 / 12**
