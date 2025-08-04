# TelegramRRelojBot

Un bot de Telegram desarrollado en .NET 8.0 que proporciona funcionalidades de reloj y temporizador.

## 🐳 Dockerización

Este proyecto está completamente dockerizado para facilitar su despliegue y ejecución.

### Requisitos Previos

- Docker Desktop instalado en tu sistema
- Docker Compose (incluido con Docker Desktop)

### Configuración Rápida

1. **Clona el repositorio:**
   ```bash
   git clone <tu-repositorio>
   cd TelegramRRelojBot
   ```

2. **Configura las variables de entorno:**
   ```bash
   # Copia el archivo de ejemplo
   cp env.example .env
   
   # Edita el archivo .env con tus configuraciones
   nano .env
   ```

3. **Configura tu token de Telegram:**
   - Obtén tu token de bot desde [@BotFather](https://t.me/botfather)
   - Reemplaza `your_bot_token_here` en el archivo `.env` con tu token real

4. **Ejecuta el bot con Docker Compose:**
   ```bash
   docker-compose up -d
   ```

### Comandos Útiles

**Ver logs del bot:**
```bash
docker-compose logs -f telegram-bot
```

**Detener el bot:**
```bash
docker-compose down
```

**Reconstruir y ejecutar:**
```bash
docker-compose up --build -d
```

**Ejecutar solo con Docker (sin Docker Compose):**
```bash
# Construir la imagen
docker build -t telegram-reloj-bot .

# Ejecutar el contenedor
docker run -d \
  --name telegram-reloj-bot \
  --restart unless-stopped \
  -e TELEGRAM_BOT_TOKEN=tu_token_aqui \
  telegram-reloj-bot
```

### Variables de Entorno

| Variable | Descripción | Requerido | Por Defecto |
|----------|-------------|-----------|-------------|
| `TELEGRAM_BOT_TOKEN` | Token de tu bot de Telegram | Sí | - |
| `PROXY_ADDRESS` | Dirección del proxy (opcional) | No | - |
| `PROXY_USERNAME` | Usuario del proxy (opcional) | No | - |
| `PROXY_PASSWORD` | Contraseña del proxy (opcional) | No | - |

### Estructura del Proyecto

```
TelegramRRelojBot/
├── Program.cs                 # Código principal del bot
├── TelegramRRelojBot.csproj   # Archivo de proyecto .NET
├── Dockerfile                 # Configuración de Docker
├── docker-compose.yml         # Configuración de Docker Compose
├── .dockerignore             # Archivos ignorados por Docker
├── env.example               # Ejemplo de variables de entorno
└── README.md                 # Este archivo
```

### Desarrollo Local

Si prefieres ejecutar el bot sin Docker:

1. **Instala .NET 8.0 SDK**
2. **Restaura las dependencias:**
   ```bash
   dotnet restore
   ```
3. **Ejecuta el bot:**
   ```bash
   dotnet run
   ```

### Solución de Problemas

**El bot no responde:**
- Verifica que el token de Telegram sea correcto
- Revisa los logs: `docker-compose logs telegram-bot`

**Problemas de proxy:**
- Asegúrate de que las credenciales del proxy sean correctas
- Verifica que el proxy esté accesible desde el contenedor

**Problemas de red:**
- Verifica que el contenedor tenga acceso a internet
- Revisa la configuración de firewall

### Contribuir

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles. 
