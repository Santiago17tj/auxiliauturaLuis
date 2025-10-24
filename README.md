# Automatización UIS con Selenium

Sistema de automatización para el portal UIS (Universidad Industrial de Santander) utilizando Selenium WebDriver.

## 📁 Estructura del Proyecto

```
Auxiliatura/
├── src/                          # Código fuente principal
│   ├── core/                     # Clases base
│   │   └── automatizador_base.py # Clase AutomatizadorUIS
│   ├── helpers/                  # Funciones auxiliares
│   │   └── state_manager.py     # Gestión de estado de descargas
│   └── utils/                    # Utilidades generales
├── scripts/                      # Scripts de automatización
│   ├── selenium_chrome_existing.py
│   ├── ciarp/                    # Scripts CIARP
│   │   └── automatizacion_uis_CIARP.py
│   └── dief/                     # Scripts DIEF
│       ├── automatizacion_uis_DIEF.py
│       ├── automatizacion_uis_DIEF_II.py
│       ├── automatizacion_uis_DIEF_III.py
│       ├── automatizacion_uis_DIEF_IV.py
│       └── automatizacion_uis_DIEF_III_IV.py
├── data/                         # Datos y archivos generados
│   ├── estados/                  # Estados de ejecución
│   ├── solicitudes/              # Información extraída (JSON/TXT)
│   └── referencias/              # Documentación de elementos DOM
├── docs/                         # Documentación
│   ├── INSTRUCCIONES.md
│   └── README.md
└── config/                       # Configuración
    └── requirements.txt
```

## 🚀 Instalación

1. **Instalar dependencias:**
```bash
pip install -r config/requirements.txt
```

2. **Configurar Chrome en modo debug:**
   - Ver instrucciones detalladas en `docs/INSTRUCCIONES.md`

## 📖 Uso

### Scripts Disponibles

#### 1. Conexión Básica
```bash
cd scripts
python selenium_chrome_existing.py
```

#### 2. Navegación CIARP
```bash
cd scripts/ciarp
python automatizacion_uis_CIARP.py
```

#### 3. Navegación DIEF
```bash
cd scripts/dief
python automatizacion_uis_DIEF.py
```

#### 4. Extracción de Información (DIEF-IV)
```bash
cd scripts/dief
python automatizacion_uis_DIEF_IV.py
```

#### 5. Proceso Completo (DIEF-III-IV)
```bash
cd scripts/dief
python automatizacion_uis_DIEF_III_IV.py
```

## 📝 Características

- ✅ Conexión a Chrome existente (sin abrir nuevas ventanas)
- ✅ Navegación automatizada por CIARP y DIEF
- ✅ Extracción dinámica de información
- ✅ Descarga automatizada de documentos
- ✅ Gestión de estado (evita reprocesar documentos)
- ✅ Exportación a JSON estructurado

## 🔧 Configuración

El sistema utiliza Chrome en modo debug. Asegúrate de iniciarlo con:

```bash
chrome.exe --remote-debugging-port=9222 --user-data-dir=C:\selenium\ChromeProfile
```

## 📊 Datos Generados

- **Estados**: `data/estados/estado_descargas_dief.json`
- **Solicitudes**: `data/solicitudes/informacion_solicitud_*.json`

## 📚 Documentación Completa

Ver `docs/INSTRUCCIONES.md` para instrucciones detalladas de uso.

## ⚙️ Requisitos

- Python 3.7+
- Google Chrome
- Selenium WebDriver
- ChromeDriver

## 📄 Licencia

Proyecto interno - UIS
