# 🎁 Aplicación Amigo Secreto

Una aplicación web interactiva para organizar sorteos de amigo secreto de manera divertida y fácil. Perfecta para celebraciones navideñas, intercambios de regalos o cualquier evento donde necesites hacer un sorteo aleatorio entre amigos.

![Amigo Secreto Demo](https://img.shields.io/badge/Status-Completo-brightgreen) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## 📋 Tabla de Contenidos

- [Características](#-características)
- [Demo](#-demo)
- [Instalación](#-instalación)
- [Uso](#-uso)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Funcionalidades](#-funcionalidades)
- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Capturas de Pantalla](#-capturas-de-pantalla)
- [Contribución](#-contribución)
- [Licencia](#-licencia)

## ✨ Características

- **Interfaz Intuitiva**: Diseño moderno y fácil de usar
- **Responsive**: Se adapta perfectamente a dispositivos móviles y desktop
- **Validaciones Inteligentes**: Previene errores comunes como nombres vacíos o duplicados
- **Animaciones Atractivas**: Efectos visuales que mejoran la experiencia del usuario
- **Sorteo Aleatorio**: Algoritmo que garantiza selección completamente aleatoria
- **Gestión de Lista**: Posibilidad de agregar y eliminar amigos dinámicamente
- **Efectos Especiales**: Confeti animado al revelar el ganador

## 🚀 Demo

Puedes ver la aplicación en funcionamiento abriendo el archivo `index.html` en tu navegador web favorito.

## 📦 Instalación

1. **Clona el repositorio:**
```bash
git clone https://github.com/tu-usuario/amigo-secreto.git
```

2. **Navega al directorio:**
```bash
cd amigo-secreto
```

3. **Abre el archivo en tu navegador:**
```bash
open index.html
```
O simplemente haz doble clic en el archivo `index.html`

## 📱 Uso

### Agregar Amigos
1. Escribe el nombre de un amigo en el campo de texto
2. Haz clic en el botón **"Adicionar"** o presiona **Enter**
3. El nombre se agregará automáticamente a la lista
4. Repite el proceso para agregar más amigos

### Realizar el Sorteo
1. Asegúrate de tener al menos **2 amigos** en la lista
2. Haz clic en el botón **"🎲 Sortear Amigo"**
3. ¡Disfruta del efecto confeti y descubre quién es el amigo secreto elegido!

### Gestionar la Lista
- **Eliminar amigos**: Haz clic en el botón "✖" junto al nombre
- **Lista vacía**: La aplicación te indicará cuando no hay amigos agregados

## 📁 Estructura del Proyecto

```
amigo-secreto/
│
├── index.html          # Archivo principal HTML
├── README.md           # Documentación del proyecto
└── assets/             # (Opcional) Carpeta para recursos adicionales
    ├── images/         # Imágenes del proyecto
    └── screenshots/    # Capturas de pantalla
```

## ⚙️ Funcionalidades

### Funcionalidades Principales
- ✅ **Agregar nombres** a la lista de participantes
- ✅ **Validación de entrada** (nombres vacíos y duplicados)
- ✅ **Visualización dinámica** de la lista de amigos
- ✅ **Sorteo aleatorio** del amigo secreto
- ✅ **Eliminación de participantes** de la lista

### Funcionalidades Adicionales
- 🎨 **Diseño responsive** para móviles y desktop
- ✨ **Animaciones CSS** suaves y atractivas
- 🎊 **Efecto confeti** al revelar el ganador
- ⌨️ **Soporte para tecla Enter** al agregar nombres
- 🔒 **Botón de sorteo inteligente** (se activa con mínimo 2 amigos)

## 🛠️ Tecnologías Utilizadas

- **HTML5**: Estructura semántica y accesible
- **CSS3**: Estilos modernos con Flexbox y animaciones
- **JavaScript ES6**: Lógica de la aplicación y manipulación del DOM

### Características Técnicas
- Sin dependencias externas
- Código vanilla JavaScript
- Compatible con todos los navegadores modernos
- Almacenamiento en memoria (sin localStorage)

## 🎯 Algoritmos Implementados

### Sorteo Aleatorio
```javascript
const indiceAleatorio = Math.floor(Math.random() * amigos.length);
const amigoElegido = amigos[indiceAleatorio];
```

### Validación de Nombres
- Verificación de campos vacíos
- Prevención de nombres duplicados
- Normalización de espacios en blanco

## 📸 Capturas de Pantalla

### Pantalla Principal
La interfaz principal con el campo de entrada y la lista de amigos.

### Resultado del Sorteo
Vista del ganador con efectos visuales de celebración.

### Vista Móvil
Diseño adaptativo para dispositivos móviles.

## 🤝 Contribución

¡Las contribuciones son bienvenidas! Si quieres mejorar este proyecto:

1. **Fork** el repositorio
2. Crea una **rama** para tu característica (`git checkout -b feature/AmazingFeature`)
3. **Commit** tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. **Push** a la rama (`git push origin feature/AmazingFeature`)
5. Abre un **Pull Request**

### Ideas para Contribuir
- 🎨 Nuevos temas visuales
- 🌍 Soporte multiidioma
- 💾 Persistencia de datos
- 📊 Historial de sorteos
- 🔊 Efectos de sonido

## 🐛 Reportar Bugs

Si encuentras algún problema:

1. Revisa los [issues existentes](https://github.com/tu-usuario/amigo-secreto/issues)
2. Si no existe, crea un [nuevo issue](https://github.com/tu-usuario/amigo-secreto/issues/new)
3. Incluye detalles sobre el problema y pasos para reproducirlo

## 📋 Requisitos del Sistema

- **Navegador web moderno** (Chrome, Firefox, Safari, Edge)
- **JavaScript habilitado**
- **No requiere conexión a internet**

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.

## 👨‍💻 Autor

**Tu Nombre**
- GitHub: JuanFelipeFranco
- Email: juanfelipefrancorosas@gmail.com

## 🙏 Agradecimientos

- Inspirado en el desafío de programación de Alura
- Íconos y emojis utilizados en la interfaz
- Comunidad de desarrolladores por el feedback

## 📈 Versiones

### v1.0.0 (Actual)
- ✅ Funcionalidades básicas implementadas
- ✅ Diseño responsive
- ✅ Validaciones de entrada
- ✅ Efectos visuales

### Próximas Versiones (Roadmap)
- 🔄 v1.1.0: Persistencia de datos
- 🌍 v1.2.0: Soporte multiidioma
- 📊 v1.3.0: Historial de sorteos

---

⭐ **¡Si te gustó este proyecto, no olvides darle una estrella!** ⭐
