---
name: ShardBeats
description: Free offline beatmaking tools and packs, in Spanish and English.
colors:
  studio-amber: "#F5A623"
  amber-bright: "#FFB52E"
  booth-black: "#151617"
  booth-raised: "#1C1D1F"
  card-surface: "#202124"
  fader-gray: "#45474A"
  bone-text: "#E5E5E5"
  muted-text: "#a8adb4"
  on-accent: "#161617"
  landing-purple: "#7c3aed"
typography:
  display:
    fontFamily: 'system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif'
    fontSize: "clamp(36px, 5vw, 48px)"
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: "-0.02em"
  headline:
    fontFamily: 'system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif'
    fontSize: "clamp(26px, 4vw, 40px)"
    fontWeight: 800
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  body:
    fontFamily: 'system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif'
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: 'system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif'
    fontSize: "13px"
    fontWeight: 700
    letterSpacing: "0.14em"
rounded:
  pill: "999px"
  card: "16px"
  card-sm: "12px"
spacing:
  container: "1120px"
  section: "70px"
  grid-gap: "22px"
components:
  button-primary:
    backgroundColor: "{colors.studio-amber}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.pill}"
    padding: "15px 28px"
  button-primary-hover:
    backgroundColor: "{colors.amber-bright}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.pill}"
    padding: "15px 28px"
  button-outline:
    backgroundColor: "{colors.booth-black}"
    textColor: "{colors.bone-text}"
    rounded: "{rounded.pill}"
    padding: "14px 26px"
  card:
    backgroundColor: "{colors.card-surface}"
    textColor: "{colors.bone-text}"
    rounded: "{rounded.card}"
    padding: "24px"
  pill-tag:
    backgroundColor: "{colors.booth-raised}"
    textColor: "{colors.bone-text}"
    rounded: "{rounded.pill}"
    padding: "7px 16px"
---

# Design System: ShardBeats

## Overview

**Creative North Star: "The Night Session"**

El sitio es el estudio a las 2 a.m.: negro de cabina, un solo ámbar cálido encendido y el beat al centro. Nada brilla por decorar; brilla lo accionable. La densidad es de banco de trabajo —herramientas, guías y descargas juntas— pero la lectura respira: héroes asimétricos a la izquierda, prosa contenida y un cierre centrado que convierte.

**Key Characteristics:**
- Un acento, una temperatura: Studio Amber sobre negro.
- Asimetría editorial con regla ámbar lateral; el centrado se reserva al cierre.
- Componentes táctiles y directos: píldoras grandes, hover con lift, sin timidez.
- Bilingüe por construcción, no por parche.

## Colors

Un primario cálido sobre una escala neutra fría; el morado vive solo en la landing.

### Primary
- **Studio Amber** (#F5A623): acento único — CTAs, enlaces, eyebrows, foco visible, marca `beats`. Donde hay ámbar, hay acción o identidad.

### Secondary
- **Landing Purple** (#7c3aed): solo landing (gradientes del hero del pack). No sale de ahí.

### Neutral
- **Booth Black** (#151617): fondo base de todo el sitio.
- **Booth Raised** (#1C1D1F): secciones alternas y superficies elevadas.
- **Card Surface** (#202124): cards, detalles FAQ, quotes.
- **Fader Gray** (#45474A): bordes y hairlines; nunca texto sobre negro.
- **Bone Text** (#E5E5E5): texto principal.
- **Muted Text** (#a8adb4): secundaria, leads y metadatos — nunca cuerpo largo crítico.
- **On Accent** (#161617): texto sobre ámbar.

### Named Rules
**The One Lamp Rule.** Solo Studio Amber ilumina la página (≤10% de la superficie). Su rareza es el punto; un segundo acento apaga la lámpara.
**The No Gray Text Rule.** El texto secundario es Muted Text (#a8adb4); Fader Gray es solo para bordes.

## Typography

**Display Font:** system-ui stack (con -apple-system, "Segoe UI", Roboto, Arial). Sin fuentes web: cero FOUT, cero peticiones.
**Body Font:** la misma pila del sistema.
**Label/Mono Font:** sin familia aparte; las etiquetas usan la pila del sistema en mayúsculas con tracking.

**Character:** grotesca de sistema en 800 para titulares — directa, sin serifes ni italics decorativas; el contraste lo da el peso, no la familia.

### Hierarchy
- **Display** (800, clamp(36px, 5vw, 48px), 1.05): un H1 por página, siempre a la izquierda salvo cierres.
- **Headline** (800, clamp(26px, 4vw, 40px), 1.1): H2 de sección con section-head de regla ámbar.
- **Title** (700, 18–19px): H3 de card y pasos de guía.
- **Body** (400, 15–16px, 1.6–1.7): prosa contenida (max ~62ch en leads).
- **Label** (700, 11–13px, tracking .08–.18em, uppercase): eyebrows, tags, kickers. El eyebrow de sección es ámbar.

### Named Rules
**The Weight Not Family Rule.** La jerarquía se construye con peso (800/700/400), nunca con otra familia ni con italics.
**The Left H1 Rule.** El H1 va a la izquierda; el centrado es solo para cierres de conversión, stats y 404.

## Layout

Contenedor de 1120px (1180px en tools) con laterales de 20–24px; secciones de 70px de aire; grid de cards de 3 columnas con gap de 22px que colapsa a 2 y luego 1 (900px / 600px). Ritmo base de 8px. Los héroes son asimétricos (texto primero, 56ch de lead); el subnav de tools y los tags se alinean a la derecha como contrapeso.

## Elevation & Depth

Planos por defecto con capas tonales (Booth Black → Raised → Card Surface). Sin sombras en reposo.

### Shadow Vocabulary
- **Lift on hover** (`box-shadow: 0 16px 40px rgba(0,0,0,.4)` + `translateY(-4px)`): cards al pasar el puntero.
- **Amber glow** (`box-shadow: 0 8px 24px rgba(245,166,35,.25)`): CTAs primarios; sube a `.4` en hover.
- **Hero accent glow** (`text-shadow: 0 0 30px rgba(245,166,35,.4)`): la palabra acentuada del H1.

### Named Rules
**The Flat At Rest Rule.** Las superficies son planas en reposo; la sombra aparece solo como respuesta a estado (hover, foco).

## Shapes

Píldoras (999px) para todo lo accionable o filtra­ble: botones, pills, tags, inputs de consentimiento. Cards en 16px (12px en variantes densas) con borde hairline de 1px en Fader Gray. Sin esquinas recortadas ni clips decorativos; la geometría es rectángulo + píldora.

## Components

### Buttons
Carácter: táctil y directo, mínimo 44–48px de alto.
- **Shape:** píldora (999px).
- **Primary:** fondo Studio Amber, texto On Accent, padding 15px 28px, font-weight 700.
- **Hover / Focus:** fondo Amber Bright (#FFB52E) + lift `translateY(-2px)` + glow; foco con outline ámbar de 2px y offset de 2px.
- **Outline:** fondo transparente, borde Fader Gray, texto Bone; en hover el borde y el texto pasan a ámbar.

### Pills / Tags
- **Style:** borde Fader Gray sobre superficie elevada, texto 13px en 700, padding 7px 16px, mínimo 44px de alto táctil.
- **State:** en hover el borde pasa a ámbar; el tag de versión usa fondo morado tenue solo como dato, nunca como acción.

### Cards / Containers
- **Corner Style:** 16px con borde de 1px en Fader Gray.
- **Background:** Card Surface (#202124).
- **Shadow Strategy:** plano en reposo; lift + sombra negra difusa en hover.
- **Internal Padding:** 24px (18px en variantes densas).

### Navigation
Logo Shardbeats en una palabra (`beats` en ámbar), clicable al inicio; enlaces a 14px con padding vertical de 12px (objetivo táctil), hover en ámbar y sección actual marcada con `aria-current` en ámbar y 700. En móvil colapsa con wrap, sin hamburguesa.

### FAQ / Details
- **Style:** cada item es una card (fondo Card Surface, borde Fader, 12px) con summary en 700 a 15px.
- **State:** `+` ámbar que rota a `−` al abrir; borde del item pasa a ámbar.

### Forms (consentimiento)
Banner fijo abajo con dos acciones: aceptar sólida en ámbar y rechazar fantasma con borde; ambas de 48px de alto. Sin patrones oscuros: rechazar es tan fácil como aceptar.

## Do's and Don'ts

### Do:
- **Do** mantener un H1 por página, a la izquierda, de ≤48px.
- **Do** reservar el centrado para cierres de conversión, stats y 404.
- **Do** marcar la sección activa del nav con `aria-current` en ámbar.
- **Do** usar la regla lateral ámbar (`section-head`, borde de 3px) para abrir cada sección.
- **Do** dar a todo lo táctil ≥44px de alto.

### Don't:
- **Don't** añadir un segundo acento junto a Studio Amber (el morado no sale de la landing).
- **Don't** centrar héroes ni leads de apertura.
- **Don't** poner texto sobre Fader Gray ni cuerpo largo en Muted Text.
- **Don't** usar sombras en reposo ni gradientes fuera de los fondos del hero de landing.
- **Don't** partir `Shardbeats` en dos palabras ni separarlo visualmente (sin gap en el logo).
