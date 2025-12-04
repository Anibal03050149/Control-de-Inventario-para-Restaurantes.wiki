# ARQUITECTURA DEL SISTEMA

   ┌────────────────────────┐
   │       Front-End        │
   │ HTML / CSS / JS        │
   └───────────┬────────────┘
               │
   ┌───────────▼────────────┐
   │    Back-End Java        │
   │   Spring Boot API REST  │
   └───────────┬────────────┘
               │
   ┌───────────▼────────────┐
   │    Base de Datos        │
   │  MySQL / PostgreSQL     │
   └───────────┬────────────┘
               │
   ┌───────────▼────────────┐
   │ Integración Continua    │
   │    Travis / Drone       │
   └───────────┬────────────┘
               │
   ┌───────────▼────────────┐
   │ Despliegue (Heroku)     │
   └─────────────────────────┘
