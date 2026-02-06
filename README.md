# 🎓 YACHAY PRO — Versión Django

## Sistema Integral de Gestión Educativa
### I.E.P. Alternativo Yachay — Chinchero, Cusco

---

## 📋 GUÍA PASO A PASO PARA SUBIR A RAILWAY

### PASO 1: Crear cuenta en Railway (5 minutos)

1. Ve a **https://railway.app**
2. Clic en **"Login"** → **"Login with GitHub"**
3. Usa tu cuenta de GitHub: `alexanderulices-cmd`
4. Te dará $5 de crédito gratis (suficiente para 1 mes)

---

### PASO 2: Crear nuevo repositorio en GitHub (3 minutos)

1. Ve a **https://github.com/new**
2. Nombre del repositorio: `yachay-django`
3. Elige **Public**
4. Clic en **"Create repository"**
5. **Sube TODOS los archivos** de la carpeta `yachay_django/` a este nuevo repo
   - Puedes hacerlo arrastrando los archivos a GitHub
   - O usando `git push` desde tu computadora

**Archivos que DEBEN estar en el repo:**
```
yachay-django/
├── manage.py
├── requirements.txt
├── Procfile
├── nixpacks.toml
├── .gitignore
├── yachay/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── core/
│   ├── __init__.py
│   ├── models.py
│   ├── views.py
│   ├── urls.py
│   ├── forms.py
│   ├── admin.py
│   ├── decorators.py
│   ├── context_processors.py
│   ├── management/
│   │   └── commands/
│   │       └── setup_yachay.py
│   ├── templatetags/
│   │   └── __init__.py
│   └── templates/
│       └── core/
│           ├── base.html
│           ├── login.html
│           ├── dashboard.html
│           └── (... otros templates)
└── static/
    └── css/
        └── style.css
```

---

### PASO 3: Crear proyecto en Railway (5 minutos)

1. En Railway, clic en **"New Project"**
2. Selecciona **"Deploy from GitHub Repo"**
3. Busca y selecciona `yachay-django`
4. Railway detectará automáticamente que es Python/Django

---

### PASO 4: Agregar base de datos PostgreSQL (2 minutos)

1. En tu proyecto Railway, clic en **"+ New"** → **"Database"** → **"PostgreSQL"**
2. Railway creará la base de datos automáticamente
3. La variable `DATABASE_URL` se configurará sola

---

### PASO 5: Configurar variables de entorno (3 minutos)

1. Clic en tu servicio web (no la base de datos)
2. Ve a la pestaña **"Variables"**
3. Agrega estas variables:

```
SECRET_KEY = yachay-pro-secreto-2026-cambiar-en-produccion
DEBUG = False
ALLOWED_HOSTS = .railway.app,.up.railway.app
CSRF_TRUSTED_ORIGINS = https://*.railway.app,https://*.up.railway.app
```

4. La variable `DATABASE_URL` ya debería estar (Railway la conecta automáticamente)

---

### PASO 6: Deploy (automático)

1. Railway hará el deploy automáticamente
2. Espera 2-3 minutos
3. Verás un enlace como: `https://yachay-django-production.up.railway.app`
4. ¡Tu sistema está en línea! 🎉

---

### PASO 7: Crear usuario administrador (1 vez)

1. En Railway, ve a tu servicio
2. Pestaña **"Settings"** → busca **"Custom Start Command"**
3. Temporalmente cambia el comando a:
```
python manage.py migrate && python manage.py setup_yachay && gunicorn yachay.wsgi --bind 0.0.0.0:$PORT
```
4. Espera a que se reinicie
5. Luego vuelve a poner el comando original del Procfile:
```
python manage.py migrate --no-input && python manage.py collectstatic --no-input && gunicorn yachay.wsgi --bind 0.0.0.0:$PORT
```

**Usuarios creados:**
| Usuario | Contraseña | Rol |
|---------|-----------|-----|
| administrador | 306020 | Admin |
| directora | yachay2026 | Directivo |
| auxiliar | yachay2026 | Auxiliar |

---

## 🔒 VENTAJAS VS STREAMLIT

| Streamlit (actual) | Django (nuevo) |
|---|---|
| ❌ Datos se borran al reiniciar | ✅ PostgreSQL permanente |
| ❌ URL genérica streamlit.app | ✅ URL propia o personalizable |
| ❌ Lento con muchos usuarios | ✅ Rápido y escalable |
| ❌ Sin sistema de roles real | ✅ Roles con permisos Django |
| ❌ Interfaz limitada | ✅ HTML/CSS profesional |

---

## 💰 COSTO

- **Railway:** $5/mes (incluye PostgreSQL)
- **Primer mes:** GRATIS ($5 de crédito al registrarse)
- **Alternativa:** Render.com tiene plan gratuito (pero más lento)

---

## 📞 SOPORTE

Si tienes problemas:
1. Revisa los **logs** en Railway (pestaña "Deployments" → Ver logs)
2. Los errores más comunes son variables de entorno faltantes
3. Si la base de datos no conecta, verifica que `DATABASE_URL` esté en las variables
