# Photo Gallery — Ionic + Angular

> Galería de fotos móvil construida con Ionic 4 y Angular.

## Descripción

Aplicación móvil de **galería de fotos** siguiendo el tutorial oficial de Ionic. Usa Ionic Native para acceder a funcionalidades del dispositivo (cámara, splash screen y status bar).

## Stack

- Ionic 4
- Angular 8
- TypeScript
- Ionic Native (Camera, Splash Screen, Status Bar)
- SCSS

## Requisitos

- Node.js
- Ionic CLI (`npm install -g @ionic/cli`)

## Instalación y uso

```bash
npm install
ionic serve          # vista previa en el navegador
ionic build

# Dispositivo / emulador
ionic capacitor run android
```

## Estructura del proyecto

```
e2e/
    src/
    protractor.conf.js
    tsconfig.json
src/
    app/
    assets/
    environments/
    theme/
    global.scss
    index.html
    main.ts
    polyfills.ts
    ...
.gitignore
angular.json
browserslist
ionic.config.json
karma.conf.js
package-lock.json
package.json
tsconfig.app.json
tsconfig.json
tsconfig.spec.json
tslint.json
```

## Notas

- Proyecto de la etapa de formación; las versiones de Ionic y Angular están desactualizadas.
