# 📊 Análisis de Datos de Ventas E-commerce

Un análisis completo de datos de ventas e-commerce con visualizaciones interactivas y estadísticas detalladas.

## 📋 Descripción

Este proyecto realiza un análisis exhaustivo de un dataset de transacciones de e-commerce, identificando:

- **Top 10 Países**: Los mercados más importantes por volumen de ventas
- **Top 10 Productos**: Los productos más populares por cantidad vendida
- **Evolución Mensual**: Tendencias de ventas a lo largo del año

## 🎯 Características principales

✨ **Visualizaciones profesionales** con valores y porcentajes mostrados directamente en los gráficos

📈 **Análisis detallado** con comentarios explicativos en cada paso del código

🧹 **Data Wrangling completo**: Limpieza de datos, manejo de valores nulos y validaciones

🔧 **Feature Engineering**: Creación de nuevas variables como TotalPrice, Month y Hour

## 📁 Estructura del proyecto

```
data-analytics/
├── data_analytics.ipynb    # Notebook principal con todo el análisis
├── data.csv                # Dataset utilizado
└── README.md               # Este archivo
```

## 🚀 Cómo usar

### Requisitos
```bash
pip install pandas matplotlib seaborn jupyter
```

### Ejecutar el análisis

1. Abre el notebook:
```bash
jupyter notebook data_analytics.ipynb
```

2. Ejecuta las celdas en orden secuencial

3. Los gráficos se generarán automáticamente con valores y porcentajes

## 📊 Resultados esperados

### Gráfico 1: Top 10 Países
- Gráfico de barras vertical
- Muestra valor en dólares y porcentaje del total
- Colores distinguidos para fácil lectura

### Gráfico 2: Top 10 Productos
- Gráfico de barras horizontal
- Ideal para nombres de productos largos
- Cantidad vendida y porcentaje del total

### Gráfico 3: Evolución Mensual
- Gráfico de líneas con puntos de datos
- Visualiza tendencias a lo largo del año
- Valores y porcentajes en cada punto

## 📝 Explicación técnica del código

### Paso 1: Carga y Exploración
Cargamos el dataset y exploramos su estructura, tipos de datos y valores nulos.

### Paso 2: Limpieza de Datos
- Eliminamos registros sin CustomerID
- Convertimos fechas al formato datetime
- Filtramos registros con Quantity y UnitPrice mayores a 0

### Paso 3: Ingeniería de Características
- Creamos `TotalPrice` = Quantity × UnitPrice
- Extraemos `Month` de la fecha para análisis temporal
- Extraemos `Hour` para posibles análisis de horarios

### Paso 4: Análisis y Visualización
Ejecutamos tres análisis independientes con visualizaciones profesionales.

## 🎨 Personalización

Puedes modificar los colores editando los parámetros `color=`:
- `'steelblue'` - Azul acero
- `'coral'` - Coral
- `'darkblue'` - Azul oscuro
- [Más colores disponibles](https://matplotlib.org/stable/gallery/color/named_colors.html)

## 💡 Posibles mejoras futuras

- Análisis de clientes recurrentes
- Segmentación por país y producto
- Predicción de tendencias
- Dashboard interactivo con Plotly
- Análisis de patrones de compra por hora

## 👨‍💻 Autor

Análisis realizado por Fabian

## 📜 Licencia

Este proyecto está disponible bajo la licencia MIT.

---

**¿Te gustaría ampliar este análisis?** Contacta o crea un issue en el repositorio 😊
