# Peliculas APP (Proyecto de Curso Ionic)

[cite_start]Aplicación móvil híbrida de exploración cinematográfica[cite: 2], desarrollada como parte del curso "Legacy - Ionic 6: Crear aplicaciones iOS, Android con Angular".

## 📖 Descripción General

Este proyecto es una aplicación versátil (móvil y web) que permite a los usuarios:
* Explorar las carteleras de películas populares y mejor valoradas.
* Buscar películas específicas consumiendo una API externa.
* [cite_start]Gestionar una lista de películas "favoritas" que persiste de forma offline[cite: 4].

[cite_start]El principal desafío técnico fue implementar una **persistencia de datos confiable** [cite: 21] [cite_start]que funcionara tanto en dispositivos móviles (usando almacenamiento nativo) como en la web, solucionando el problema del borrado de datos por parte del sistema operativo[cite: 22].

---

## 🛠️ Stack Tecnológico y Dependencias

[cite_start]La arquitectura de la aplicación se basa en el siguiente stack[cite: 5]:

* [cite_start]**Framework Principal:** Angular 20 [cite: 6]
* [cite_start]**UI/Core:** Ionic 7 [cite: 6]
* [cite_start]**Runtime Nativo:** Capacitor 7 [cite: 7]
* [cite_start]**Gestor de Almacenamiento:** `@ionic/storage-angular` [cite: 13]
* [cite_start]**Almacenamiento (Móvil):** SQLite (vía `cordova-sqlite-storage`) [cite: 8, 13]
* [cite_start]**Almacenamiento (Web):** IndexedDB (como fallback automático) [cite: 8]
* [cite_start]**Componentes UI (Carruseles):** Swiper [cite: 17]

---

## 🚀 Instalación y Ejecución Local

Sigue estos pasos para levantar el proyecto en tu entorno local.

**Requisitos previos:**
* [Node.js](https://nodejs.org/) (v18 o superior)
* [Angular CLI](https://angular.io/cli)
* [Ionic CLI](https://ionicframework.com/docs/cli)

**1. Clonar el Repositorio**
```bash
# Reemplaza [URL_DE_TU_REPOSITORIO] con la URL de tu repo
git clone [URL_DE_TU_REPOSITORIO]
cd nombre-de-la-carpeta-del-proyecto


2. Instalar Dependencias

Bash


npm install


3. Configurar Variables de Entorno (Importante)
Este proyecto requiere una API Key para conectarse al servicio de películas (ej. The Movie Database - TMDB).
Crea tu propia API Key en [Sitio web de la API, ej: https://www.themoviedb.org/]
Ve al archivo src/environments/environment.ts.
Añade tu API Key y la URL base:

TypeScript


export const environment = {
  production: false,
  apiKey: 'AQUÍ_VA_TU_API_KEY_PERSONAL',
  baseUrl: '[https://api.themoviedb.org/3](https://api.themoviedb.org/3)'
};


(Repite el paso para environment.prod.ts si es necesario)
4. Ejecutar en el Navegador (Web)

Bash


ionic serve


5. Ejecutar en Emulador Móvil (Android/iOS)

Bash


# 1. Añadir la plataforma deseada
ionic capacitor add android
# o
ionic capacitor add ios

# 2. Sincronizar los cambios web con el proyecto nativo
ionic capacitor sync

# 3. Abrir el IDE nativo para ejecutar en el emulador
# (Android Studio o Xcode)
ionic capacitor open android
# o
ionic capacitor open ios


🧑‍💻 Créditos

Desarrollador: Luis Aziz Reyes Jimenez
Curso: Legacy - Ionic 6: Crear aplicaciones iOS, Android con Angular.
API:The Movie Database (TMDB)]


