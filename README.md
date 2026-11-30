# 🧾 ComandaCasera

App para llevar el **stock de las cosas de tu casa** desde el celular.
Cargás lo que comprás, registrás lo que consumís y la app te avisa cuando queda poco.

- Funciona **sin internet** y se instala como una app más (PWA).
- Los datos quedan **sólo en tu celular** (no hay cuentas ni servidores).
- Hecha con HTML, CSS y JavaScript puro: no hay que instalar ni compilar nada.

---

## 📱 Cómo instalarla en el celu

Primero necesitás el link **https** de la app (ver "Publicarla gratis" más abajo).

### iPhone (Safari)
1. Abrí el link en **Safari** (tiene que ser Safari, no Chrome).
2. Tocá el botón **Compartir** (el cuadradito con la flecha para arriba).
3. Bajá y tocá **"Agregar a pantalla de inicio"**.
4. Tocá **Agregar**. Listo: aparece el ícono de ComandaCasera.

### Android (Chrome)
1. Abrí el link en **Chrome**.
2. Tocá los **tres puntitos** ⋮ arriba a la derecha.
3. Tocá **"Instalar app"** (o "Agregar a pantalla principal").
4. Confirmá. Listo.

> Siempre abrila desde el ícono: así funciona a pantalla completa y sin internet.

### Notificaciones
Andá a **Ajustes → Activar notificaciones** y aceptá el permiso.
- En **iPhone** sólo funcionan si la app está instalada en la pantalla de inicio (iOS 16.4 o más nuevo).
- Te avisa **una sola vez por producto** cuando llega al mínimo, hasta que lo repongas.

---

## 🧭 Cómo se usa

| Pantalla | Para qué sirve |
|---|---|
| **Consumo** (inicio) | Lo primero que ves, estilo comanda: arriba los lugares como categorías y abajo tus productos en tarjetas. **Tocá una tarjeta cada vez que usás algo** y descuenta. ✏️ para editar. Abajo: **Deshacer**, **Compra** y **＋ Producto**. |
| **Lugares** | Tus "mesas": Heladera, Freezer, Alacena, etc. Tocá una para ver sus productos. |
| **Dentro de un lugar** | Tocá **−** cada vez que usás algo y **+** para corregir. ✏️ para editar. Abajo: **Agregar** producto, cargar **Compra** o **Volver**. |
| **Por acabar** | Lo que se terminó y lo que queda poco. |
| **Compras** | Lista automática con lo que hay que comprar, cantidad sugerida y costo estimado. Tildá mientras comprás y tocá **Registrar tildados**, o usá el botón **$** para poner el precio real. |
| **Gastos** | Cuánto gastaste por mes, comparación con el mes anterior y gasto por lugar. |
| **Ajustes** | Lugares, nombre de la casa, notificaciones y respaldos. |

**Campos de un producto**
- **Avisar cuando quede**: el mínimo. Si llegás a esa cantidad, te avisa.
- **Cantidad ideal**: lo que te gusta tener. La lista de compras sugiere comprar la diferencia.
- **Cada consumo descuenta**: cuánto se resta cada vez que tocás el producto. Ej: granola en g, 35 g por porción.
- **Emoji**: se elige solo según el nombre (Leche → 🥛). Lo podés cambiar.
- **Precio por unidad** o **Precio total** (opcionales): poné uno y el otro se calcula solo. Se actualiza cada vez que cargás una compra.

> 💾 **Importante:** como los datos viven sólo en el celular, de vez en cuando hacé
> **Ajustes → Descargar respaldo**. Si cambiás de celu o borrás los datos de Safari/Chrome,
> lo recuperás con **Restaurar respaldo**.

---

## 🌐 Publicarla gratis (GitHub Pages)

1. Entrá a tu repositorio en GitHub → **Settings** (Configuración).
2. En el menú de la izquierda, tocá **Pages**.
3. En **Source** elegí **Deploy from a branch**.
4. En **Branch** elegí **main** y carpeta **/ (root)**. Tocá **Save**.
5. Esperá 1 o 2 minutos y recargá la página: arriba aparece el link, algo así como
   `https://TU-USUARIO.github.io/ComandaCasera/`.

Ese es el link para abrir en el celu e instalarla.

---

## 🗂 Archivos

```
index.html             La app completa (diseño + lógica)
manifest.webmanifest   Nombre, colores e íconos para instalarla
sw.js                  Service worker: guarda todo para usarla sin internet
icons/                 Íconos (192, 512, 180 para iPhone y el SVG original)
```

**¿Hiciste cambios y no se ven en el celu?** Cerrá la app del todo y abrila de nuevo
(con internet). Si cambiás `sw.js`, subí el número de `CACHE` (por ej. `comandacasera-v2`).
