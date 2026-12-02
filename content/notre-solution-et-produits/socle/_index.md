---
isPage: true
draft: false
title: Socle
description: Fondation CSS open source, indépendante du framework, pour des interfaces cohérentes, accessibles et légères.
image:
  src: https://res.cloudinary.com/uncinq/image/upload/v1758116481/150.Cubes_llpfto.svg
hero:
  surtitle: Nos solutions
  title: Socle
  text: Fondation CSS open source, indépendante du framework, pour des interfaces cohérentes, accessibles et légères.
  ctas:
    - text: Découvrir
      url: "#main"
    - text: Documentation
      url: https://socle.uncinq.dev/docs/
      blank: true
      hreflang: en
  image:
    src: https://res.cloudinary.com/uncinq/image/upload/v1758116481/150.Cubes_llpfto.svg
    class: filter
blocks:
  - type: informations
    background: true
    column: 3
    heading:
      surtitle: Socle
      title: La fondation sur laquelle construire un design system.
      text: Quatre packages open source couvrent les design tokens, la remise à zéro des styles, les mises en page et les composants. Socle n’impose ni framework, ni préprocesseur, ni JavaScript.
    items:
      - title: Indépendant
        text: Le même code fonctionne avec Hugo, Shopify, Symfony ou tout autre environnement capable de charger du CSS.
        icon: puzzle
      - title: Personnalisable
        text: Modifier quelques tokens suffit pour adapter l’interface à votre identité, sans toucher au code des composants.
        icon: sliders-horizontal
      - title: Accessible à tous
        text: Les choix d’accessibilité, comme les contrastes entre texte et fond, sont inscrits dans les tokens.
        icon: circle-person-arms-spread
      - title: Léger
        text: Du CSS natif, sans runtime, importé composant par composant.
        icon: gauge
      - title: Standard
        text: Des tokens au format DTCG, défini par le Design Tokens Community Group du W3C.
        icon: badge-check
      - title: Open source
        text: Publié sur npm et GitHub sous licence MIT.
        icon: brand:github

  - type: datas
    column: 3
    heading:
      title: Trois niveaux de tokens, aucun effet de bord.
      text: Primitif, sémantique, composant. Chaque niveau a un rôle précis, ce qui permet de changer la couleur de marque, ou le style d’un seul composant, sans rien casser ailleurs.
    items:
      - title: Packages
        text: design-tokens, component-tokens, css-base, css-components
        value: 4
      - title: Composants
        text: Boutons, cartes, navigation, modales…
        value: 25
        prefix: +
      - title: Tokens de composants
        text: Un espace de noms par composant, des boutons aux modales.
        value: 400
        prefix: +

  - type: informations
    background: true
    column: 4
    heading:
      surtitle: compatibilité
      title: Fonctionne partout où le CSS fonctionne.
      text: Une seule feuille de style d’entrée, quel que soit l’environnement.
    items:
      - title: Hugo
        text: Sites statiques, avec Hugo mais aussi Astro, Eleventy ou Jekyll.
        image:
          src: https://res.cloudinary.com/uncinq/image/upload/v1759139728/logo-hugo_mpfc7g.svg
          isLogo: true
      - title: Shopify
        text: Thèmes e-commerce, personnalisés sans réécrire les gabarits.
        image:
          src: https://res.cloudinary.com/uncinq/image/upload/v1759139798/logo-shopify_f8iihq.svg
          isLogo: true
      - title: Symfony
        text: Sites dynamiques, avec Symfony mais aussi Laravel, Django ou Rails.
        image:
          src: https://res.cloudinary.com/uncinq/image/upload/v1759139799/logo-symfony_p1kkrp.svg
          isLogo: true
      - title: WordPress
        text: Thèmes sur mesure, avec les mêmes tokens que vos autres sites.
        image:
          src: https://res.cloudinary.com/uncinq/image/upload/v1759139800/logo-wordpress_ysry5z.svg
          isLogo: true

  - type: editorial
    direction: rtl
    title: Au cœur de nos projets
    text: Socle sert de base au thème design system de Hugolify et à notre thème de départ Shopify. Vos sites partagent ainsi le même langage visuel, quelle que soit la plateforme.
    image:
      class: filter
      src: https://res.cloudinary.com/uncinq/image/upload/v1768396980/597.Collaborative-Work_hdy5p5.svg
    cta:
      text: Découvrir Hugolify
      url: /notre-solution-et-produits/hugolify/

  - type: editorial
    background: true
    title: Une documentation complète
    text: Chaque package est documenté, élément par élément et composant par composant, avec la référence de tous ses tokens.
    image:
      class: filter
      src: https://res.cloudinary.com/uncinq/image/upload/v1758117379/542.Reading-Expert_brqgji.svg
    cta:
      text: Voir la documentation de Socle
      url: https://socle.uncinq.dev/docs/
      blank: true
      hreflang: en

  - type: cta
    background: true
    heading:
      surtitle: Socle
      title: Vous souhaitez plus d’informations ?
      text: Besoin de plus d’informations au sujet de Socle ou de votre design system.
    ctas:
      - text: Nous contacter
        url: /contact/
---
