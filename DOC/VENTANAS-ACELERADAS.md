# Ventanas aceleradas (`GlueSurfaceWindow`): Vulkan con alfa sobre el escritorio — diseño, sin implementar

Hasta ahora toda ventana de WolfGlue contiene un webview. Esta pieza añade un segundo tipo: una ventana **sin
webview** cuyo contenido lo dibuja la aplicación con una API gráfica (Vulkan primero, OpenGL después), y que puede
ser **transparente sobre el escritorio** (avatar, mascota, widget) con arrastre y clics. Complementa a
[VENTANAS-SIN-MARCO.md](VENTANAS-SIN-MARCO.md), que cubre lo mismo con contenido web.

## Reparto de responsabilidades

- **WolfGlue** solo da la **ventana nativa**: manejador (`HWND`, `NSView`/`CAMetalLayer`, `GtkWidget`/`wl_surface`),
  tamaño, DPI, eventos de entrada, marco, transparencia, siempre encima, atravesado de clics. **No depende de
  Vulkan** ni de ninguna API gráfica.
- **Raw3D** (base común de MWx, ver `MWx/DOC/RAW3D.md`) pone Vulkan: instancia, dispositivo, superficie,
  cadena de intercambio y renderizado fuera de pantalla. Una app como Raven referencia las dos.
- La app une ambas: recibe el manejador, crea su superficie y dibuja.

## API prevista

```csharp
var win = app.CreateSurfaceWindow(new GlueSurfaceOptions
{
    Width = 360, Height = 520,          // unidades lógicas
    Frame = GlueFrame.None,
    Transparent = true,                  // alfa 0 = escritorio
    AlwaysOnTop = true,
    ShowInTaskbar = false,
    DragMode = GlueDragMode.Callback,    // None | Callback (la app decide) | Body (todo arrastra)
});
win.Handle;                              // GlueNativeHandle { Kind, Handle, Display }
win.Resized += (w, h, scale) => ...;     // píxeles físicos + factor DPI
win.Pointer += e => ...;                 // Down/Up/Move/Wheel, botón, posición local, HitTest
win.Key += e => ...;
win.PresentFrame(ReadOnlySpan<byte> bgraPremultiplied, int w, int h);   // solo ventana transparente
win.BeginDrag();                         // la app pide mover la ventana (desde un Down real)
win.SetPosition(x, y); win.Capabilities; // igual que las ventanas web
```

Hilo de UI único, como el resto de WolfGlue; el dibujo puede ir en otro hilo y entregar fotogramas con `PresentFrame`.

## Transparencia en Windows (decisión: ventana en capas con lectura)

Vulkan en Windows no ofrece de forma fiable una cadena de intercambio con alfa sobre el escritorio (el soporte de
`VK_COMPOSITE_ALPHA_PRE_MULTIPLIED_BIT_KHR` en `win32` depende del driver). Camino elegido:

1. La app dibuja en una imagen Vulkan **fuera de pantalla** `B8G8R8A8` con alfa **premultiplicado**.
2. Copia a memoria visible por la CPU (`vkCmdCopyImageToBuffer`, buffer mapeado, 2–3 fotogramas en vuelo con vallas).
3. `PresentFrame` la vuelca con `UpdateLayeredWindow` (`ULW_ALPHA`, `AC_SRC_ALPHA`) sobre un DIB.

Ventajas: funciona en cualquier GPU; **los clics atraviesan solos los píxeles con alfa 0** (comportamiento de las
ventanas en capas), sin sondeo de ratón ni regiones; la ventana tiene el tamaño justo del avatar. Coste: una copia por
fotograma (360×520×4 ≈ 0,75 MB: despreciable a 30–60 fps). Si algún día hace falta más, se cambia el paso 2–3 por
memoria compartida Vulkan→D3D11 y DirectComposition sin tocar la API.

Con ventana **opaca** (modo normal) se usa `vkCreateWin32SurfaceKHR` con el `HWND` y cadena de intercambio normal.

### Otros sistemas

| | Transparencia | Clics a través | Notas |
|---|---|---|---|
| macOS | `NSWindow` no opaca + `CAMetalLayer` (MoltenVK); alfa premultiplicado | `ignoresMouseEvents` alternado según el alfa bajo el cursor | |
| Linux X11 | visual RGBA + compositor; cadena con alfa o lectura + `cairo`/XRender | región de entrada con la forma del alfa | |
| Linux Wayland | superficie con alfa | región de entrada | Sin `AlwaysOnTop` ni posición (excepción aceptada, ver VENTANAS-SIN-MARCO.md) |

## Entrada y arrastre

- Ventana en capas: `WM_NCHITTEST` devuelve `HTCAPTION` si la app marca la zona como «arrastrable» (callback
  `HitTest(x, y)` → `Drag | Client | Transparent`); si no, `HTCLIENT`. Con `Transparent` la app puede comprobar por
  alfa lo que hay bajo el cursor (lee su último fotograma).
- Clic derecho y rueda: eventos normales de `Pointer`. Menú contextual nativo con `app.Native` (ya existe).
- DPI por monitor: `Resized` entrega píxeles físicos y escala; la app recrea su cadena/imagen.

## OpenGL

Mismo contrato: `GlueSurfaceOptions.Api = GlueSurfaceApi.OpenGL` crea el contexto (WGL/GLX/EGL/NSOpenGL) y entrega
`MakeCurrent/SwapBuffers`; la transparencia usa el mismo camino de lectura (`glReadPixels` o PBO). Va después de
Vulkan.

## Fases

1. `GlueSurfaceWindow` opaca en Windows: marco, DPI, entrada, `Handle` (pruebas con un color y con el `HWND` de Raw3D).
2. Transparente + `PresentFrame` + arrastre + siempre encima + sin barra de tareas.
3. macOS y Linux (X11, luego Wayland).
4. OpenGL.
5. Memoria compartida a DirectComposition (opcional).
