# Conversor de Monedas

Una aplicación simple de consola para convertir dinero entre diferentes monedas usando tasas de cambio actualizadas en tiempo real.

## Características

- ✅ Conversión rápida entre monedas populares
- ✅ Conversiones personalizadas entre cualquier par de divisas
- ✅ Historial de conversiones con fecha y hora
- ✅ Interfaz interactiva en la consola

## Requisitos

- Java 11 o superior
- Biblioteca Gson (incluida en la carpeta `lib/`)
- Clave API gratuita de https://www.exchangerate-api.com/

## Instalación y Uso

1. **Clonar o descargar** este repositorio
2. **Configurar API**: 
   - Ve a `src/ConsultaConversion.java`
   - Reemplaza `d2a301695f94397fe68935f9` con tu propia clave API
3. **Compilar**:
   ```bash
   cd src
   javac -encoding UTF-8 -cp "lib/gson-2.10.1.jar" *.java
   ```
4. **Ejecutar**:
   ```bash
   java -cp ".;lib/gson-2.10.1.jar" Principal
   ```

## Cómo Funciona

El programa te muestra un menú con opciones de conversión. Elige una opción, ingresa la cantidad y obtienes el resultado al instante. Todas las conversiones se guardan automáticamente en un historial.

## Estructura del Proyecto

- `Principal.java` - Menú principal e interacción con el usuario
- `ConsultaConversion.java` - Realiza peticiones a la API
- `Calculos.java` - Maneja los cálculos y conversiones
- `GeneradorDeArchivos.java` - Guarda el historial

¡Disfruta convirtiendo monedas! 💵

## ¿Cómo funciona? 🎥
Aquí puedes ver una demostración visual de cómo funciona el proyecto:

[Demostración del proyecto](https://youtu.be/a42KEl1l0kY)
