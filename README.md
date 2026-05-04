# EA-SEMINARIO-FLUTTER

Aplicación móvil desarrollada en Flutter para la asignatura de EA. Permite la gestión de organizaciones y tareas mediante un sistema de estados visual (Tablero Kanban).

## Funcionalidades Principales

- **Tablero Kanban**: Organización visual de tareas en columnas ("To do", "In progress", "Done").
- **Creación de Tareas**: Asignación de estado inicial, fechas, título y usuarios responsables.
- **Autenticación**: Registro e inicio de sesión integrados con el servidor.
- **Conexión API REST**: Comunicación con backend en Node.js (Express + Mongoose).

## Uso de Inteligencia Artificial

Se ha utilizado un asistente de IA exclusivamente como apoyo para agilizar el desarrollo de la Interfaz de Usuario (UI). Las áreas donde ha intervenido la IA son:

- **Maquetación visual**: Estructuración del tablero Kanban y distribución de elementos en columnas horizontales.
- **Diseño de componentes**: Estilización de las tarjetas de tareas, botones y formularios (sombras, bordes redondeados y tipografía).
- **Esquema de colores**: Selección de paleta semántica para los estados (gris, azul y verde).

## Video Explicativo

Puedes ver la explicación detallada del ejercicio y el funcionamiento de la aplicación en el siguiente vídeo:

👉 [Ver Vídeo en YouTube](https://youtu.be/2Pp8tNTJ0_w)


## Ejecución

Para iniciar el entorno web local de la aplicación:

```bash
flutter run -d web-server --web-port 8080
```
