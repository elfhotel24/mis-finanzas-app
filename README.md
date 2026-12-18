# mis-finanzas-app

Aplicación móvil de gestión de finanzas personales desarrollada con **React Native**, que permite administrar múltiples cuentas, registrar ingresos y gastos, y guardar los datos localmente en el dispositivo.

## ✨ Funcionalidades

- 💰 **Balance total:** cálculo automático del saldo sumando todas las cuentas.
- 🏦 **Gestión de cuentas:** creación de cuentas personalizadas con nombre, moneda (ej. USD, DOP) y saldo independiente.
- ➕ **Transacciones:** registro de **Gastos** e **Ingresos** con monto, concepto, cuenta asociada y fecha.
- 📋 **Historial:** visualización de las cuentas y los últimos movimientos.
- ⚙️ **Ajustes y respaldo:**
  - Exportar copia de seguridad en formato JSON mediante el menú nativo de compartir (`Share`).
  - Borrar todos los datos almacenados.
- 💾 **Persistencia local:** los datos se guardan automáticamente en el dispositivo con `AsyncStorage`.
- 📱 **Interfaz móvil:** navegación inferior personalizada (Inicio, Agregar, Ajustes) con estilo iOS.

## 🛠️ Tecnologías utilizadas

- **React Native**
- **JavaScript / TypeScript**
- **AsyncStorage** (`@react-native-async-storage/async-storage`)
- **Expo / React Native CLI** (según configuración del proyecto)

## 📁 Estructura del proyecto

```text
mis-finanzas/
├── app/
│   ├── assets/images/
│   ├── components/
│   ├── constants/
│   ├── hooks/
│   └── scripts/
├── app.json
├── package.json
├── tsconfig.json
├── eslint.config.js
└── README.md
🚀 Instalación y ejecución
Clona el repositorio:

bash
git clone https://github.com/elfhotel24/mis-finanzas-app.git
Entra a la carpeta e instala las dependencias:

bash
cd mis-finanzas-app
npm install
Instala la librería de almacenamiento si no está incluida:

bash
npx expo install @react-native-async-storage/async-storage
Inicia la aplicación:

bash
npx expo start
o si usas React Native CLI:

bash
npx react-native run-android
# o en iOS:
npx react-native run-ios
💾 Almacenamiento
Los datos se guardan bajo la clave @finanzas_data en AsyncStorage con la estructura:

json
{
  "accounts": [
    { "id": 1, "name": "Efectivo", "currency": "USD", "balance": 0 }
  ],
  "transactions": [
    {
      "id": 123456,
      "accountId": 1,
      "type": "expense",
      "amount": 25.5,
      "desc": "Comida",
      "date": "1/1/2025"
    }
  ]
}
👤 Autor
GitHub: @elfhotel24
