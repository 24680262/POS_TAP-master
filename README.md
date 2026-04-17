# POS_TAP 🛒

Sistema de Punto de Venta (POS) desarrollado con **Python + Flet** como parte del taller de Tópicos Avanzados.

## 📋 Descripción

Aplicación de escritorio para la gestión de ventas, gastos y cierre de caja diario, con un dashboard analítico e historial de operaciones.

## 🗂️ Estructura del Proyecto

```
POS_TAP/
├── main.py                  # Punto de entrada y navegación principal
└── views/
    ├── ventas_view.py       # Módulo de ventas
    ├── gastos_view.py       # Módulo de gastos
    ├── dashboard_view.py    # Dashboard con métricas
    ├── historial_view.py    # Historial de transacciones
    └── cierre_dia_view.py   # Cierre de día
```

## 🚀 Características

- 🛒 **Ventas** – Gestión de productos y carrito de compras
- 💸 **Gastos** – Registro de gastos del negocio
- 📊 **Dashboard** – Métricas y estadísticas en tiempo real
- 📜 **Historial** – Registro completo de transacciones
- 🌙 **Cierre de día** – Resumen y corte de caja

## ⚙️ Requisitos

- Python 3.10+
- Flet

## 🔧 Instalación

```bash
# Clonar el repositorio
git clone https://github.com/TU_USUARIO/POS_TAP.git
cd POS_TAP

# Instalar dependencias
pip install flet

# Ejecutar la aplicación
python main.py
```

## 🎨 Tecnologías

| Tecnología | Uso |
|---|---|
| Python | Lenguaje principal |
| Flet | Framework de interfaz gráfica |

---

> **Tópicos Avanzados** – Proyecto Educativo 2026

# Descripcion requerida por el Clasroom
Reporte de Bugs – POS_TAP
gastos_view.py — 2 errores
Error 1 — Import incorrecto de iconos

Tipo: Flujo del framework
Qué lo causaba: Se importaba desde y se usaba como , pero en la versión actual de Flet los iconos están disponibles directamente en Iconsflet.controls.material.iconsIcons.SAVEft.Icons
Cómo se solucionó: Se eliminó el import innecesario y se cambió → Icons.SAVEft.Icons.SAVE

Bug 2 — Se pasa el monto como string en lugar de float

Tipo: Lógica / tipo de dato
Qué lo causaba: Aunque se convertía el monto a con , al llamar a se pasaba (el string original) en lugar de la variable ya convertidafloatmonto = float(self.input_monto.value)self.dm.registrar_gasto()self.input_monto.valuemonto
Cómo se solucionó: Se cambió → self.dm.registrar_gasto(self.input_concepto.value, self.input_monto.value)self.dm.registrar_gasto(self.input_concepto.value, monto)


dashboard_view.py — 2 errores
Bug 3 — Ganancia calculada al revés

Tipo: Lógica
Qué lo causaba: La fórmula era , produciendo un valor negativo cuando hay más ventas que gastosdata['gastos_hoy'] - data['ventas_hoy']
Cómo se solucionó: Se invirtió la operación: data['ventas_hoy'] - data['gastos_hoy']

Bug 4 — Ancho de barras sin escalar

Tipo: Lógica / visual
Qué lo causaba: usaba la cantidad directamente como píxeles; con valores pequeños, las barras eran invisibles y con valores grandes se salían de la pantallawidth=cant
Cómo se solucionó: Se aplicó escala proporcional: width=max(4, int((cant / max_cant) * 220))


historial_view.py — 2 errores
Bug 5 — Productos mostrados como diccionario crudo

Tipo: Lógica / visual
Qué lo causaba: convertía el diccionario a texto tal cual, mostrando en pantalla algo como en lugar de un formato legibledetalle = str(productos){'Taco': 2, 'Agua': 1}
Cómo se solucionó: Se formateó correctamente con detalle = ", ".join(f"{c}x {p}" for p, c in productos.items())

Bug 6 — Método usa variable local en lugar de _recargar()self.lista

Tipo: POO / lógica
Qué lo causaba: Dentro de se asignaba, una lista de Python normal, y luego se llamaba sobre ella, lo que tronaba en ejecución. Además, el botón llamaba a en lugar del método correcto_recargar()lista = self.dm.get_historial_hoy().controls.clear()_recargar()
Cómo se solucionó: Se eliminó y el botón se conectó directamente a , que maneja correctamente _recargar()self._cargar_historial()self.lista.controls

# Buggs Adiconales
## Bugs Adicionales encontrados (presentes en los 3 archivos)

Bug extra A - Import incorrecto de iconos

- Archivos: gastos_view.py, dashboard_view.py, historial_view.py

- Tipo: Flujo del framework

- Qué lo causaba: from flet.controls.material.icons import Icons no es válido en la versión actual de Flet

- Cómo se solucionó: Eliminar el import y usar ft.Icons. directamente

Bug extra B-
horizontal_alignment="center" con string

- Archivos: gastos_view.py, dashboard_view.py

- Tipo: Tipo de dato

- Qué lo causaba: Flet espera el enum ft.CrossAxisAlignment.CENTER, no un string

- Cómo se solucionó: horizontal_alignment=ft.CrossAxisAlignm ent.CENTER

Bug extra C-vertical alignment="center" con string

- Archivo: historial_view.py

- Tipo: Tipo de dato

- Qué lo causaba: Igual que el anterior pero en ft.Row

- Cómo se solucionó: vertical_alignment=ft.CrossAxisAlignmen t.CENTER
