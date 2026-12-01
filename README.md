# AutoFix App

Aplicación móvil para gestionar solicitudes de un taller mecánico.
Permitir registrarse, iniciar sesión y enviar solicitudes de
servicio para un vehículo.

## Tecnologías

- React Native con Expo
- TypeScript

## Instalación y ejecución

1. Instalar las dependencias:

```bash
npm install
```

2. Iniciar la app:

```bash
npx expo start
```

3. Abrir la app en el celular con la aplicación Expo Go, escaneando el código QR que aparece en el terminal.

## Estructura del proyecto

El código está organizado bajo el principio de separación de responsabilidades:

```
autofix-app/
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   │   ├── login.tsx            # Inicio de sesión
│   │   │   ├── register.tsx         # Registro de usuario
│   │   │   └── _layout.tsx
│   │   ├── (tabs)/
│   │   │   ├── index.tsx            # Pantalla principal
│   │   │   ├── solicitudes.tsx      # Lista de solicitudes
│   │   │   ├── clima.tsx            # Clima
│   │   │   └── _layout.tsx
│   │   ├── solicitud/
│   │   │   ├── form.tsx             # Formulario de solicitud
│   │   │   └── [id].tsx             # Detalle de una solicitud
│   │   └── _layout.tsx              # Navegación principal
│   ├── domain/
│   │   ├── Clima.ts                 # Datos del clima
│   │   └── Solicitud.ts             # Datos de la solicitud automotriz
│   ├── infraestructura/
│   │   └── context/
│   │       ├── AuthContext.tsx          # Manejo de la sesión del usuario
│   │       ├── SolicitudesContext.tsx   # Manejo de las solicitudes
│   │       ├── database/
│   │       │   ├── database.ts              # Configuración de la base de datos
│   │       │   └── solicitudRepository.ts   # Acceso a datos de solicitudes
│   │       └── services/
│   │           ├── climaService.ts          # Servicio del clima
│   │           └── firebaseConfig.ts        # Configuración de Firebase
│   ├── presentacion/
│   │   ├── componentes/             # Componentes reutilizables
│   │   │   ├── CustomButton.tsx
│   │   │   ├── CustomInput.tsx
│   │   │   └── SolicitudCard.tsx
│   │   └── vistas/                  # Pantallas de la aplicación
│   │       ├── LoginScreen.tsx
│   │       ├── RegisterUserScreen.tsx
│   │       ├── HomeScreen.tsx
│   │       ├── ClimaScreen.tsx
│   │       ├── SolicitudesListScreen.tsx
│   │       ├── SolicitudDetailScreen.tsx
│   │       ├── SolicitudFormScreen.tsx
│   │       └── RegisterScreen.tsx
│   ├── public/
│   │   └── logo.webp                # Logo de la app
│   ├── shared/
│   │   └── theme.ts                 # Estilos y tema compartidos
│   └── global.css
└── README.md                        # Documentación
```

## Equipo

- Saavedra Quispe, Alexander
- Acosta Palacios, Adrian
- Vasquez Aquino, Jeiser
- Palacios Quinde, Karin

## Institución

IDAT - Desarrollo de Sistemas Front-End y Back-End
