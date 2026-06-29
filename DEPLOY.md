# Sitio del cliente (Firebase) — cómo publicar y usar

Sitio estático (sin build) que replica la pantalla `/cliente/` local, con **login Google**
y **Firestore**. Proyecto Firebase: **video-bablia**.

```
web/
  .firebaserc        proyecto por defecto: video-bablia
  firebase.json      hosting (public/) + firestore rules
  firestore.rules    reglas (cualquiera logueado lee el proyecto; cada uno escribe su selección)
  public/index.html  el sitio (login + selección + posición + slide + micrófono)
```

## Publicar (una vez que hagas el login)
```powershell
cd C:\ruben\hosting\video-bablia-factory\web
firebase login                          # UNA vez (abre el navegador). En el chat: ! firebase login
firebase deploy --only hosting          # publica el sitio  -> https://video-bablia.web.app
firebase deploy --only firestore:rules  # publica las reglas
```
Queda en **https://video-bablia.web.app/?p=<id-del-proyecto>**

## Cómo entran los datos (sin service account todavía)
1. En la app local: abrí `http://localhost:8000/api/studio/projects/<id>/export` y copiá el JSON.
2. Entrá al sitio publicado con tu cuenta (admin), abrí `/?p=<id>`: como el proyecto aún no
   existe en Firestore, te muestra **"Sembrar proyecto"** → pegá el JSON → Sembrar.
3. Listo: cualquier persona que entre con Google a `/?p=<id>` ve las fotos, las selecciona,
   ordena (drag / número con "antes-después") y dicta leyendas; al **Guardar** se escribe su
   selección en `projects/<id>/selections/<uid>`.

## Pendiente (cuando definamos Storage)
- **Imágenes**: hoy los ítems no tienen URL pública (las fotos están en tu PC), así que el
  sitio muestra el **nombre/etiqueta** como placeholder. Para que el cliente vea las fotos
  reales hay que subirlas a **Firebase Storage** (necesita plan Blaze) o **Cloudflare R2/S3**
  y poner cada `item.url`. Eso es el último paso.
- **Service account** (`secrets/firebase-admin.json`): para que la app local **lea de vuelta**
  la selección del cliente y la aplique al montaje automáticamente (en vez de copiar/pegar).

## Datos en Firestore
```
projects/{pid}                      { name, items:[{id,label,kind,caption,url}], createdAt }
projects/{pid}/selections/{uid}     { order:[id...], off:[id...], captions:{id:cap}, name, updatedAt }
```
