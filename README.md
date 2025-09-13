# 🌸 El Jardín de la Memoria

Un juego web para ejercitar la **memoria de trabajo** en adultos
mayores.\
Se juega desde cualquier navegador, con imágenes y sonidos relajantes.

## 🚀 Características

-   3 rondas de dificultad creciente:
    1.  **Regar las flores** → recordar la secuencia de flores.
    2.  **Cosechar frutas** → recordar la secuencia de frutas.
    3.  **Juntar la cosecha** → recordar combinaciones de frutas y
        verduras.
-   🎵 Música de fondo relajante.
-   ✨ Feedback positivo y amigable.
-   🎨 Gráficos simples y coloridos.

------------------------------------------------------------------------

## 📂 Estructura del proyecto

    jardin-memoria/
     ├─ public/
     │   ├─ img/       # imágenes (flores, frutas, verduras)
     │   └─ sounds/    # sonidos relajantes y efectos
     ├─ src/
     │   ├─ App.jsx
     │   ├─ jardin_memoria.jsx
     │   ├─ index.css
     │   └─ main.jsx
     ├─ index.html
     ├─ package.json
     └─ vite.config.js

------------------------------------------------------------------------

## 🖼️ Recursos (CC0 / dominio público)

### Imágenes

-   Flores:
    -   🌸 [Flor roja](https://freesvg.org/img/Flower-Red.png)\
    -   🌼 [Flor amarilla](https://freesvg.org/img/Flower-Yellow.png)\
    -   💠 [Flor azul](https://freesvg.org/img/Flower-Blue.png)
-   Frutas:
    -   🍎 [Manzana](https://freesvg.org/img/Apple-Public-Domain.png)\
    -   🍐 [Pera](https://freesvg.org/img/Pear-Public-Domain.png)\
    -   🍌 [Plátano](https://freesvg.org/img/Banana-Public-Domain.png)
-   Verduras:
    -   🥕
        [Zanahoria](https://freesvg.org/img/Carrot-Public-Domain.png)\
    -   🍇 [Uvas](https://freesvg.org/img/Grapes-Public-Domain.png)

### Sonidos

-   🎶 [Música relajante
    (arpa)](https://freesound.org/people/Setuniman/sounds/140867/) →
    `relax.mp3`\
-   🔔 [Campanita /
    Ding](https://freesound.org/people/cfork/sounds/8000/) → `ding.mp3`\
-   ✨ [Correcto](https://freesound.org/people/Mativve/sounds/391539/) →
    `correct.mp3`\
-   ❌ [Error
    suave](https://freesound.org/people/InspectorJ/sounds/416179/) →
    `error.mp3`

*(Todos con licencia CC0, libres de uso.)*

------------------------------------------------------------------------

## ⚙️ Instalación

1.  Clonar este repositorio o copiar los archivos.\

2.  Instalar dependencias:

    ``` bash
    npm install
    ```

3.  Ejecutar en modo desarrollo:

    ``` bash
    npm run dev
    ```

    El juego se abrirá en `http://localhost:5173`.

4.  Crear versión para publicar:

    ``` bash
    npm run build
    ```

    Los archivos estarán en la carpeta `dist/`.

------------------------------------------------------------------------

## 🌐 Publicar online

Puedes subir la carpeta `dist/` a: - [Netlify](https://www.netlify.com/)
(gratis)\
- [Vercel](https://vercel.com/) (gratis)\
- GitHub Pages

Así cualquier persona podrá jugar con solo abrir un link.

------------------------------------------------------------------------

## 📜 Licencia

Todo el código es de uso libre (MIT).\
Imágenes y sonidos son **CC0 / dominio público**, no requieren
atribución.
