
# Unidad 2: Componentes y Librerías en Python 

> Apuntes y ejemplos de código correspondientes a la Unidad 2. Los ejemplos fueron desarrollados usando **Python** y el framework **Flet** para interfaces gráficas.

---

## Índice

- [2.1 Definición conceptual de componentes, paquetes y librerías](#21-definición-conceptual-de-componentes-paquetes-y-librerías)
- [2.2 Uso de librerías proporcionadas por el lenguaje](#22-uso-de-librerías-proporcionadas-por-el-lenguaje)
- [2.3 Creación de componentes visuales y no visuales definidos por el usuario](#23-creación-de-componentes-visuales-y-no-visuales-definidos-por-el-usuario)
- [2.4 Creación y uso de paquetes/librerías definidas por el usuario](#24-creación-y-uso-de-paqueteslibrerías-definidas-por-el-usuario)
- [Bibliografía](#bibliografía)

---

## 2.1 Definición conceptual de componentes, paquetes y librerías

### Conceptos clave

- **Componente**: Unidad de software independiente y reutilizable que encapsula funcionalidad específica. Puede ser una función, clase o módulo diseñado para ser usado en distintos contextos.
- **Paquete (package)**: Conjunto de módulos organizados dentro de una carpeta que contiene un archivo `__init__.py`. Permite agrupar código relacionado de forma jerárquica y estructurada.
- **Librería (library)**: Colección de paquetes y módulos listos para usar, diseñada para resolver problemas comunes sin necesidad de escribir el código desde cero. Se instalan mediante gestores como `pip`.

### Diferencia entre módulo, paquete y librería

| Concepto   | Descripción                                   | Ejemplo en Python      |
|------------|-----------------------------------------------|------------------------|
| Módulo     | Un solo archivo `.py`                         | `math`, `random`       |
| Paquete    | Carpeta con múltiples módulos + `__init__.py` | `os.path`, `email`     |
| Librería   | Colección de paquetes instalable vía `pip`    | `flet`, `matplotlib`   |

### Ejemplo de código

```python
# Importar un módulo de la librería estándar
import math

resultado = math.sqrt(25)
print(f"Raíz cuadrada de 25: {resultado}")  # 5.0

# Importar elementos específicos de un módulo
from math import pi, factorial

print(f"Valor de Pi: {pi}")
print(f"Factorial de 5: {factorial(5)}")  # 120
```

---

## 2.2 Uso de librerías proporcionadas por el lenguaje

Python incluye una extensa **biblioteca estándar** (Standard Library) disponible sin instalación adicional, además de un ecosistema de librerías de terceros accesibles mediante `pip`.

### Librerías estándar usadas en el proyecto

| Librería      | Uso principal                                        |
|---------------|------------------------------------------------------|
| `math`        | Operaciones matemáticas avanzadas                    |
| `io`          | Flujos de entrada/salida en memoria (BytesIO)        |
| `base64`      | Codificación de imágenes para embeber en Flet        |
| `dataclasses` | Clases de datos con menos código repetitivo          |

### Librerías de terceros usadas en el proyecto

| Librería      | Instalación                  | Uso en el proyecto                        |
|---------------|------------------------------|-------------------------------------------|
| `flet`        | `pip install flet`           | Framework para UI de escritorio/web       |
| `flet_charts` | `pip install flet-charts`    | Gráficas interactivas dentro de Flet      |
| `matplotlib`  | `pip install matplotlib`     | Generación de gráficas como imagen PNG    |

### Ejemplo: combinar `io`, `base64` y `matplotlib`

En el proyecto de las 4 gráficas se usaron librerías estándar y de terceros juntas para convertir una figura en imagen renderizable dentro de Flet:

```python
import matplotlib
matplotlib.use("Agg")   # Motor sin ventana gráfica (necesario para embeber)
import matplotlib.pyplot as plt
import io
import base64

def generar_imagen(fig):
    buf = io.BytesIO()                          # Buffer en memoria, sin crear archivo
    fig.savefig(buf, format="png", bbox_inches="tight")
    buf.seek(0)
    # Devuelve string base64 que ft.Image() acepta directamente
    return "data:image/png;base64," + base64.b64encode(buf.read()).decode("utf-8")

fig1, ax1 = plt.subplots()
ax1.bar(["Ene","Feb","Mar","Abr","May"], [40, 65, 50, 80, 55],
        color=["blue","green","red","orange","purple"])
ax1.set_title("Ventas por Mes")

src = generar_imagen(fig1)  # Listo para usar en ft.Image(src=src)
```

---

## 2.3 Creación de componentes visuales y no visuales definidos por el usuario

Python permite crear componentes propios mediante **clases** y **funciones**. En Flet, los componentes visuales se crean heredando de clases como `ft.Container`, mientras que los no visuales encapsulan datos usando `@dataclass`.

### Componente no visual: `@dataclass`

Las `dataclass` de Python permiten definir estructuras de datos con menos código repetitivo. Python genera automáticamente `__init__`, `__repr__` y `__eq__`.

```python
from dataclasses import dataclass
import flet as ft

@dataclass
class Usuario:
    nombre: str
    rol: str
    color_borde: str = ft.Colors.BLUE  # Valor por defecto
```

### Componente visual con `dataclass`: `TarjetaPerfil`

```python
import flet as ft
from dataclasses import dataclass

@dataclass
class Usuario:
    nombre: str
    rol: str
    color_borde: str = ft.Colors.BLUE

class TarjetaPerfil(ft.Container):
    def __init__(self, data: Usuario):
        super().__init__()
        self.data = data

        self.padding = 10
        self.border_radius = 10
        self.border = ft.Border.all(2, self.data.color_borde)
        self.width = 250

        self.content = ft.Column(
            controls=[
                ft.Text(self.data.nombre, weight=ft.FontWeight.BOLD, size=20),
                ft.Text(self.data.rol, italic=True),
                ft.Button("Ver Perfil", on_click=self.saludar)
            ],
            tight=True,
            horizontal_alignment=ft.CrossAxisAlignment.START
        )

    def saludar(self, e):
        print(f"Interactuando con: {self.data.nombre}")

def main(page: ft.Page):
    page.title = "Unidad 2: Data Class"
    page.horizontal_alignment = ft.CrossAxisAlignment.CENTER
    page.vertical_alignment = ft.MainAxisAlignment.CENTER

    u1 = Usuario("Ana García", "Desarrolladora Senior", ft.Colors.GREEN)
    u2 = Usuario("Carlos Ruiz", "Arquitecto de Software", ft.Colors.BLUE)

    page.add(
        ft.Text("Lista de Usuarios (Data Class)", size=30, weight="bold"),
        ft.Row(
            [TarjetaPerfil(u1), TarjetaPerfil(u2)],
            alignment=ft.MainAxisAlignment.CENTER,
            spacing=20
        )
    )

if __name__ == "__main__":
    try:
        ft.run(main)
    except AttributeError:
        ft.app(main)
```

### Vista de la aplicación


<img width="690" height="301" alt="tarjeta1" src="https://github.com/user-attachments/assets/0cbf2503-19e8-460e-a512-79ff24b93b8e" />


<img width="650" height="283" alt="tarjeta2" src="https://github.com/user-attachments/assets/1855fe68-9487-4b52-bfeb-d231b69bf774" />

### Versión simplificada: parámetros directos sin `dataclass`

```python
import flet as ft

class TarjetaPerfil(ft.Container):
    def __init__(self, nombre, rol, color_borde=ft.Colors.BLUE):
        super().__init__()
        self.border = ft.Border.all(2, color_borde)
        self.padding = 10
        self.border_radius = 10
        self.width = 250

        self.content = ft.Column(
            controls=[
                ft.Text(nombre, weight=ft.FontWeight.BOLD, size=20),
                ft.Text(rol, italic=True),
                ft.Button("Ver Perfil", on_click=lambda e: print(f"Perfil de {nombre}"))
            ],
            tight=True,
            horizontal_alignment=ft.CrossAxisAlignment.START
        )

def main(page: ft.Page):
    page.title = "Unidad 2: Componentes Definidos por el Usuario"
    page.horizontal_alignment = ft.CrossAxisAlignment.CENTER
    page.vertical_alignment = ft.MainAxisAlignment.CENTER

    usuario1 = TarjetaPerfil("Ana García", "Desarrolladora Senior", ft.Colors.GREEN)
    usuario2 = TarjetaPerfil("Carlos Ruiz", "Arquitecto de Software")

    page.add(
        ft.Text("Lista de Usuarios", size=30, weight="bold"),
        ft.Row(
            [usuario1, usuario2],
            alignment=ft.MainAxisAlignment.CENTER,
            spacing=20
        )
    )

if __name__ == "__main__":
    try:
        ft.run(main)
    except AttributeError:
        ft.app(target=main)
```

### Aplicación: 4 Gráficas con `matplotlib` y `flet_charts`

Ejemplo de componentes visuales usando dos enfoques distintos: imagen estática (`matplotlib`) y gráfica nativa interactiva (`flet_charts`):

```python
import flet as ft
import flet_charts as fch
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
import io, base64

def generar_imagen(fig):
    buf = io.BytesIO()
    fig.savefig(buf, format="png", bbox_inches="tight")
    buf.seek(0)
    return "data:image/png;base64," + base64.b64encode(buf.read()).decode("utf-8")

def main(page: ft.Page):
    page.title = "4 Gráficas"
    page.scroll = ft.ScrollMode.AUTO
    page.padding = 20

    # 1. Barras con matplotlib (imagen base64)
    fig1, ax1 = plt.subplots()
    ax1.bar(["Ene","Feb","Mar","Abr","May"], [40, 65, 50, 80, 55],
            color=["blue","green","red","orange","purple"])
    ax1.set_title("Ventas por Mes")

    # 2. Pastel con flet_charts (interactiva)
    pastel = fch.PieChart(
        sections=[
            fch.PieChartSection(value=30, title="A", color=ft.Colors.BLUE),
            fch.PieChartSection(value=25, title="B", color=ft.Colors.GREEN),
            fch.PieChartSection(value=20, title="C", color=ft.Colors.RED),
            fch.PieChartSection(value=15, title="D", color=ft.Colors.ORANGE),
            fch.PieChartSection(value=10, title="E", color=ft.Colors.PURPLE),
        ],
        height=250, expand=True,
    )

    # 3. Líneas con flet_charts
    lineas = fch.LineChart(
        data_series=[
            fch.LineChartData(
                color=ft.Colors.BLUE, stroke_width=3,
                points=[
                    fch.LineChartDataPoint(0, 10),
                    fch.LineChartDataPoint(1, 35),
                    fch.LineChartDataPoint(2, 20),
                    fch.LineChartDataPoint(3, 60),
                    fch.LineChartDataPoint(4, 45),
                ],
            )
        ],
        height=250, expand=True,
    )

    # 4. Barras con flet_charts
    barras = fch.BarChart(
        groups=[
            fch.BarChartGroup(x=0, rods=[fch.BarChartRod(from_y=0, to_y=40, width=30, color=ft.Colors.BLUE)]),
            fch.BarChartGroup(x=1, rods=[fch.BarChartRod(from_y=0, to_y=65, width=30, color=ft.Colors.GREEN)]),
            fch.BarChartGroup(x=2, rods=[fch.BarChartRod(from_y=0, to_y=50, width=30, color=ft.Colors.RED)]),
            fch.BarChartGroup(x=3, rods=[fch.BarChartRod(from_y=0, to_y=80, width=30, color=ft.Colors.ORANGE)]),
        ],
        max_y=100, height=250, expand=True,
    )

    page.add(
        ft.Text("📊 4 Gráficas en Flet", size=28, weight=ft.FontWeight.BOLD),
        ft.Divider(),
        ft.Text("1. Barras (matplotlib)", size=18, weight=ft.FontWeight.BOLD),
        ft.Image(src=generar_imagen(fig1), width=500),
        ft.Divider(),
        ft.Text("2. Pastel (flet_charts)", size=18, weight=ft.FontWeight.BOLD),
        pastel,
        ft.Divider(),
        ft.Text("3. Líneas (flet_charts)", size=18, weight=ft.FontWeight.BOLD),
        lineas,
        ft.Divider(),
        ft.Text("4. Barras (flet_charts)", size=18, weight=ft.FontWeight.BOLD),
        barras,
    )

try:
    ft.run(main)
except AttributeError:
    ft.app(target=main)
```

### Vista 

<img width="1323" height="552" alt="grafica1" src="https://github.com/user-attachments/assets/9352d0b8-42ba-43d7-b178-0d3b67450ad9" />

<img width="1354" height="658" alt="gracica2" src="https://github.com/user-attachments/assets/72c3fbed-9d13-4b01-8030-29c3b949ebfc" />

<img width="1347" height="314" alt="grafica3" src="https://github.com/user-attachments/assets/df7ae0e9-5d4a-4d29-b2cc-57307218925a" />


---

## 2.4 Creación y uso de paquetes/librerías definidas por el usuario

Un **módulo definido por el usuario** es un archivo `.py` propio que se importa en otros archivos del proyecto, igual que una librería. Si el proyecto crece, los módulos se organizan en carpetas con `__init__.py` para formar paquetes completos.

### Estructura del proyecto PixelShop

```
PixelShop/
│
├── main.py            # Punto de entrada: lógica de la página
├── product_card.py    # Módulo del usuario: componente reutilizable
└── assets/            # Recursos gráficos
    ├── laptop.png
    ├── mouse.png
    ├── teclado.png
    ├── audifonos.png
    ├── monitor.png
    └── silla.png
```

> `product_card.py` funciona como un **módulo del usuario**: define `ProductCard` que `main.py` importa con `from product_card import ProductCard`, igual que se importaría cualquier librería.

### `product_card.py` — Módulo reutilizable definido por el usuario

```python
import flet as ft

class ProductCard(ft.Container):
    def __init__(self, nombre, descripcion, precio, imagen,
                 on_agregar=None, on_favorito=None):
        super().__init__()

        self.nombre_producto = nombre
        self._on_agregar     = on_agregar
        self._on_favorito    = on_favorito
        self._es_favorito    = False

        self.width         = 260
        self.padding       = 15
        self.border_radius = 16
        self.bgcolor       = "white"
        self.border        = ft.border.all(1, "#E8ECF0")
        self.shadow        = ft.BoxShadow(
            blur_radius=14, color="#1A000000", offset=ft.Offset(2, 4)
        )
        self.on_hover = self._hover

        self._fav_text = ft.Text("🤍", size=20)
        self._fav_btn  = ft.Container(
            content=self._fav_text,
            on_click=self._favorito,
            padding=ft.padding.all(6),
            border_radius=8,
            bgcolor="#FFF0F3"
        )
        self._add_btn = ft.Container(
            content=ft.Row([
                ft.Text("🛒", size=14),
                ft.Text("Agregar", color="white", size=12, weight="bold")
            ], spacing=5, tight=True),
            bgcolor="#3742FA",
            padding=ft.padding.symmetric(horizontal=12, vertical=8),
            border_radius=8,
            on_click=self._agregar
        )

        self.content = ft.Column(
            spacing=10,
            horizontal_alignment="center",
            controls=[
                ft.Image(src=imagen, width=230, height=150, fit="cover", border_radius=10),
                ft.Text(nombre, size=17, weight="bold", color="#2F3542",
                        text_align="center", max_lines=2, overflow="ellipsis"),
                ft.Text(descripcion, size=12, color="#747D8C",
                        text_align="center", max_lines=2, overflow="ellipsis"),
                ft.Text(f"${precio:,.2f}", size=18, weight="bold",
                        color="#2ED573", text_align="center"),
                ft.Container(
                    content=ft.Row(
                        alignment="spaceBetween",
                        vertical_alignment="center",
                        controls=[self._fav_btn, self._add_btn]
                    ),
                    width=230, padding=ft.padding.only(top=4)
                )
            ]
        )

    def _hover(self, e):
        self.bgcolor = "#F0F3FF" if e.data == "true" else "white"
        self.update()

    def _favorito(self, e):
        self._es_favorito = not self._es_favorito
        self._fav_text.value  = "❤️" if self._es_favorito else "🤍"
        self._fav_btn.bgcolor = "#FFD6DD" if self._es_favorito else "#FFF0F3"
        self._fav_text.update()
        self._fav_btn.update()
        if self._on_favorito:
            self._on_favorito(self.nombre_producto, self._es_favorito)

    def _agregar(self, e):
        if self._on_agregar:
            self._on_agregar(self.nombre_producto, 0)
```

### `main.py` — Importa y usa el módulo propio

```python
import flet as ft
from product_card import ProductCard   # Importación del módulo del usuario

productos = [
    {"id": 1, "nombre": "Laptop Gamer",     "descripcion": "Ryzen 7, 16GB RAM, RTX 3060",     "precio": 25000, "ruta_imagen": "laptop.png"},
    {"id": 2, "nombre": "Mouse Gamer",      "descripcion": "Mouse inalámbrico RGB 16000 DPI",  "precio": 350,   "ruta_imagen": "mouse.png"},
    {"id": 3, "nombre": "Teclado Mecánico", "descripcion": "Switch blue, retroiluminado RGB",  "precio": 1200,  "ruta_imagen": "teclado.png"},
    {"id": 4, "nombre": "Audifonos Gamer",  "descripcion": "Sonido envolvente 7.1, microfono", "precio": 900,   "ruta_imagen": "audifonos.png"},
    {"id": 5, "nombre": "Monitor 24",       "descripcion": "Full HD 144Hz, 1ms, IPS",          "precio": 4200,  "ruta_imagen": "monitor.png"},
    {"id": 6, "nombre": "Silla Gamer",      "descripcion": "Reclinable 180, soporte lumbar",   "precio": 3800,  "ruta_imagen": "silla.png"},
]

def main(page: ft.Page):
    page.title      = "PixelShop"
    page.scroll     = "auto"
    page.bgcolor    = "#F0F2F8"
    page.padding    = 0
    page.assets_dir = "assets"

    carrito   = []
    favoritos = []

    carrito_count   = ft.Text("🛒 0", size=14, weight="bold", color="#3742FA")
    favoritos_count = ft.Text("❤️ 0", size=14, weight="bold", color="#FF4757")

    def mostrar_mensaje(msg, color="#3742FA"):
        page.snack_bar = ft.SnackBar(
            content=ft.Text(msg, color="white", size=14), bgcolor=color
        )
        page.snack_bar.open = True
        page.update()

    def on_agregar(nombre, precio):
        carrito.append(nombre)
        carrito_count.value = f"🛒 {len(carrito)}"
        carrito_count.update()
        mostrar_mensaje(f"✅ {nombre} agregado al carrito")

    def on_favorito(nombre, es_fav):
        if es_fav:
            favoritos.append(nombre)
            mostrar_mensaje(f"❤️ {nombre} en favoritos", "#FF4757")
        else:
            if nombre in favoritos:
                favoritos.remove(nombre)
            mostrar_mensaje(f"🤍 {nombre} quitado de favoritos", "#747D8C")
        favoritos_count.value = f"❤️ {len(favoritos)}"
        favoritos_count.update()

    # List comprehension: crea una tarjeta por cada producto usando el módulo importado
    tarjetas = [
        ProductCard(
            nombre      = p["nombre"],
            descripcion = p["descripcion"],
            precio      = p["precio"],
            imagen      = p["ruta_imagen"],
            on_agregar  = on_agregar,
            on_favorito = on_favorito
        )
        for p in productos
    ]

    page.add(
        ft.Container(
            content=ft.Row(
                alignment="spaceBetween", vertical_alignment="center",
                controls=[
                    ft.Column(spacing=2, controls=[
                        ft.Text("💻 PixelShop", size=30, weight="bold", color="#2F3542"),
                        ft.Text("Catalogo de productos tecnologicos", size=13, color="#747D8C")
                    ]),
                    ft.Row(spacing=12, controls=[
                        ft.Container(content=favoritos_count, padding=10, border_radius=10,
                                     bgcolor="white", border=ft.border.all(1, "#FFD6DD")),
                        ft.Container(content=carrito_count, padding=10, border_radius=10,
                                     bgcolor="white", border=ft.border.all(1, "#C8CCFF")),
                    ])
                ]
            ),
            padding=20, bgcolor="white",
            shadow=ft.BoxShadow(blur_radius=12, color="#12000000", offset=ft.Offset(0, 3))
        ),
        ft.Container(
            content=ft.Column([
                ft.Text("Nuestros Productos", size=22, weight="bold", color="#2F3542"),
                ft.Text(f"{len(productos)} productos disponibles", size=13, color="#747D8C")
            ], spacing=2),
            padding=ft.padding.only(left=30, top=28, bottom=10)
        ),
        ft.Container(
            content=ft.Row(controls=tarjetas, wrap=True, spacing=22, run_spacing=22, alignment="start"),
            padding=30
        ),
        ft.Container(
            content=ft.Text("© 2026 PixelShop · Proyecto Integrador Unidad 2",
                            size=12, color="#A4A8B0", text_align="center"),
            padding=20
        )
    )

if __name__ == "__main__":
    ft.app(target=main, assets_dir="assets")
```

### Vista de la aplicación

<img width="1365" height="640" alt="Pixel" src="https://github.com/user-attachments/assets/da091b9b-5dff-4b04-9839-15a9a9b2df93" />


### Cómo funciona la importación del módulo propio

```python
from product_card import ProductCard
#    ↑               ↑
#    Nombre del archivo .py   Clase definida dentro del archivo
```

Python busca `product_card.py` en el mismo directorio que `main.py`. Para proyectos más grandes, se organizan los módulos en carpetas con `__init__.py`:

```
components/
├── __init__.py        # Convierte la carpeta en paquete
├── product_card.py
└── tarjeta_perfil.py
```

```python
# Importación desde un paquete del usuario
from components.product_card import ProductCard
from components.tarjeta_perfil import TarjetaPerfil
```

---

## Bibliografía

Python Software Foundation. (2024). *The Python Standard Library*. Python Documentation. https://docs.python.org/3/library/

Python Software Foundation. (2024). *dataclasses — Data Classes*. Python Documentation. https://docs.python.org/3/library/dataclasses.html

Python Software Foundation. (2024). *The import system*. Python Documentation. https://docs.python.org/3/reference/import.html

Flet Contributors. (2024). *Flet documentation: Controls reference*. Flet. https://flet.dev/docs/

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

Lutz, M. (2013). *Learning Python* (5th ed.). O'Reilly Media.
