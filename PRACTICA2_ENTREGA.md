# Práctica 2 HTTPS - Abdullah

---

## 1. Identificación y Solución del Fallo

### ¿Cuál es el fallo?

**Archivo:** `frontend/nginx.conf` - **Línea 30**

```nginx
location /api/ {
  proxy_pass http://backend:5000/;  # ❌ FALLO: Barra final
```

### Explicación

La **barra final** en `proxy_pass http://backend:5000/` hace que Nginx **elimine** el prefijo `/api/` al reenviar la petición:

- Cliente pide: `https://localhost/api/saludo`
- Nginx elimina `/api/` y envía: `http://backend:5000/saludo` ❌
- Backend espera: `http://backend:5000/api/saludo`
- **Resultado: Error 404**

### Solución

Eliminar la barra final:

```nginx
location /api/ {
  proxy_pass http://backend:5000;  # ✅ CORRECTO: Sin barra
```

Ahora Nginx envía el path completo: `http://backend:5000/api/saludo` ✅

---

## 2. ¿Por qué instalamos dotenv?

**Fuente:** https://www.npmjs.com/package/dotenv

**dotenv** es un módulo que carga variables de entorno desde un archivo `.env` al objeto `process.env` de Node.js.

### Razones principales:

#### 1. **Separación de configuración y código**
Siguiendo [The Twelve-Factor App](https://12factor.net/config), la configuración debe estar fuera del código.

```javascript
// ❌ Sin dotenv: credenciales en el código
const dbPassword = 'password123';
const apiKey = 'sk-12345';

// ✅ Con dotenv: credenciales en .env
require('dotenv').config();
const dbPassword = process.env.DB_PASSWORD;
const apiKey = process.env.API_KEY;
```

#### 2. **Seguridad**
- Las credenciales NO se hardcodean en el código
- El archivo `.env` se añade a `.gitignore`
- No se suben secretos a GitHub
- Cada entorno tiene sus propias credenciales

#### 3. **Flexibilidad entre entornos**

**.env.development:**
```env
PORT=5000
DB_HOST=localhost
CORS_ORIGIN=https://localhost
```

**.env.production:**
```env
PORT=5000
DB_HOST=192.168.1.100
CORS_ORIGIN=https://miapp.com
```

Mismo código, diferente configuración según el entorno.

#### 4. **Cómo funciona**

```javascript
// 1. Cargar dotenv al inicio
require('dotenv').config();

// 2. Usar variables
const port = process.env.PORT || 5000;
const corsOrigin = process.env.CORS_ORIGIN;

app.use(cors({ origin: corsOrigin }));
```

### Resumen

| Sin dotenv | Con dotenv |
|------------|------------|
| ❌ Credenciales en código | ✅ Credenciales en .env |
| ❌ Mismo código = misma config | ✅ Mismo código, diferente .env |
| ❌ Riesgo en Git | ✅ .env en .gitignore |
| ❌ Difícil cambiar config | ✅ Solo editar .env |

---

## 3. Uso Básico de CORS en Express

### ¿Qué es CORS?

**CORS** (Cross-Origin Resource Sharing) es un mecanismo de seguridad del navegador que **bloquea peticiones HTTP entre diferentes orígenes**.

**Mismo origen =** Mismo protocolo + mismo dominio + mismo puerto

| Origen A | Origen B | ¿Mismo? | Razón |
|----------|----------|---------|-------|
| `https://localhost:443` | `https://localhost:443/api` | ✅ SÍ | Todo igual |
| `https://localhost` | `http://localhost:5000` | ❌ NO | Protocolo y puerto diferentes |

### El problema en nuestro proyecto

- **Frontend:** `https://localhost` (puerto 443)
- **Backend:** `http://backend:5000` (dentro de Docker)
- **Navegador detecta:** ¡ORÍGENES DIFERENTES! 🚫
- **Sin CORS:** Petición bloqueada

### La solución

```javascript
const express = require('express');
const cors = require('cors');

app.use(cors({
  origin: 'https://localhost'  // Solo permite este origen
}));
```

### Cómo funciona

1. **Navegador envía:** `Origin: https://localhost`
2. **Backend responde:** `Access-Control-Allow-Origin: https://localhost`
3. **Navegador compara:** ¿Coinciden? → ✅ Permite la petición

### Configuraciones

```javascript
// ❌ Desarrollo solamente - permite TODO
app.use(cors());

// ✅ Producción - solo frontend específico
app.use(cors({
  origin: 'https://localhost',
  methods: ['GET', 'POST'],
  credentials: true
}));
```

### En nuestro proyecto

```javascript
// backend/index.js
app.use(cors({
  origin: 'https://localhost'  // Solo nuestro frontend
}));
```

---

## 4. API /api/servidor

**Código añadido en `backend/index.js`:**

```javascript
app.get('/api/servidor', (req, res) => {
  res.json({ mensaje: 'servidor inverso' });
});
```

**Respuesta:**
```json
{"mensaje": "servidor inverso"}
```

---

## 5. Tercer Botón en Frontend

**Código añadido en `frontend/main.jsx`:**

```javascript
// Nueva función
const obtenerServidor = async () => {
  try {
    const res = await fetch('/api/servidor');
    const data = await res.json();
    setMensaje(data.mensaje);
  } catch (err) {
    setMensaje('Error: ' + err);
  }
};

// Nuevo botón
<button onClick={obtenerServidor} style={{ marginLeft: '10px' }}>
  Pedir servidor
</button>
```

---

## 6. Pantallazos

### 1. Frontend - https://localhost

![Frontend Homepage](screenshots/localhost_homepage_1768384547166.png)

---

### 2. API Saludo (HTTPS) - https://localhost/api/saludo

![API Saludo HTTPS](screenshots/api_saludo_https_1768384579437.png)

**Respuesta:** `{"mensaje":"¡Hola desde el backend!"}`

---

### 3. API Despedida (HTTPS) - https://localhost/api/despedida

![API Despedida HTTPS](screenshots/api_despedida_https_1768384637900.png)

**Respuesta:** `{"mensaje":"¡Adiós desde el backend!"}`

---

### 4. API Servidor (HTTPS) - https://localhost/api/servidor

![API Servidor HTTPS](screenshots/api_servidor_https_1768384649792.png)

**Respuesta:** `{"mensaje":"servidor inverso"}`

---

### 5. API Saludo (Directo) - http://localhost:5000/api/saludo

![API Saludo Direct](screenshots/api_saludo_direct_1768384690423.png)

**Respuesta:** `{"mensaje":"¡Hola desde el backend!"}`

---

### 6. API Despedida (Directo) - http://localhost:5000/api/despedida

![API Despedida Direct](screenshots/api_despedida_direct_1768384700253.png)

**Respuesta:** `{"mensaje":"¡Adiós desde el backend!"}`

---

## 7. Repositorio GitHub

### Pasos para subir:

```powershell
cd c:\Users\abdul22\OneDrive\Escritorio\https2

# Inicializar Git
git init

# Crear .gitignore
echo "node_modules/
.env
.env.local
*.log
dist/" > .gitignore

# Commit inicial
git add .
git commit -m "Práctica 2 HTTPS completa"

# Conectar con GitHub (crear repo primero en github.com/new)
git remote add origin https://github.com/YOUR_USERNAME/practica-https-docker.git
git branch -M main
git push -u origin main
```

### URL del repositorio:
```
https://github.com/YOUR_USERNAME/practica-https-docker
```

---

## Resumen de Cambios

| Archivo | Cambio |
|---------|--------|
| `frontend/nginx.conf` | Eliminada barra final en línea 30 |
| `backend/index.js` | Añadido endpoint `/api/servidor` |
| `frontend/main.jsx` | Añadida función `obtenerServidor()` y botón |

**✅ Todos los servicios funcionando correctamente**
