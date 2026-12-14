# Product Backlog — Plataforma Bancaria

## Reglas Globales de Negocio
* **Portafolio de Cuentas:** Máximo **3 cuentas activas** por cliente. Combinaciones válidas: hasta **3 Cuentas de Ahorros**, o máximo **2 Cuentas de Ahorros + 1 Cuenta Corriente**.
* **Bono de Apertura:** Se otorga un único abono de **$100.000 COP** bajo el concepto *"Bono de Apertura de Cuenta - Nuevo Cliente"* exclusivamente en la primera cuenta que abra el usuario.
* **Portafolio de Tarjetas:** Máximo **5 tarjetas activas** por cliente en total, con un tope de hasta **2 Tarjetas Débito** y **1 Tarjeta de Crédito** asociadas por producto.

---

## Épica 1: Acceso y Seguridad

### US-01 | Registro de Usuario
**Como** usuario no registrado,  
**quiero** crear una nueva cuenta con mis datos básicos y credenciales,  
**para** poder ingresar al portal bancario.

**Criterios de Aceptación:**
- [ ] El sistema verifica que el correo electrónico y documento de identidad no existan previamente antes de crear el registro.
- [ ] El usuario recibe una notificación clara confirmando el éxito del registro o informando si los datos ya existen en el sistema.
- [ ] Todos los campos obligatorios deben validarse con el formato adecuado (estructura de correo, longitud mínima de contraseña, documento numérico).
- [ ] *Nota / Fase 2:* Envío de constancia de creación de usuario al correo electrónico registrado.

---

### US-02 | Inicio de Sesión
**Como** usuario registrado,  
**quiero** ingresar mis credenciales de acceso,  
**para** autenticarme y visualizar mis productos financieros existentes.

**Criterios de Aceptación:**
- [ ] El sistema autentica las credenciales válidas y redirige al usuario a su resumen de productos.
- [ ] Ante credenciales incorrectas, el sistema bloquea el acceso y muestra un mensaje de error genérico por seguridad.
- [ ] El sistema ofrece un flujo básico para la recuperación de contraseña.
- [ ] *Nota / Fase 2:* Implementación de verificación en dos pasos (2FA) y acceso biométrico.

---

### US-03 | Cierre de Sesión Seguro
**Como** usuario autenticado,  
**quiero** cerrar mi sesión manualmente o por inactividad,  
**para** mantener protegida mi información financiera.

**Criterios de Aceptación:**
- [ ] Al cerrar sesión, el sistema invalida el token/sesión activa en el backend y exige credenciales nuevamente para volver a ingresar.
- [ ] Toda sesión activa expira automáticamente tras superar los **5 minutos de inactividad**.

---

## Épica 2: Gestión de Productos Asociados al Usuario

### US-04 | Apertura de Cuentas de Ahorro y Corriente
**Como** cliente autenticado,  
**quiero** abrir cuentas de ahorro o corriente respetando los límites permitidos,  
**para** administrar mi dinero y asociar medios de pago.

**Criterios de Aceptación:**
- [ ] El sistema asigna un número de cuenta único a cada producto creado.
- [ ] Si es la primera cuenta del cliente en la plataforma, recibe por única vez un saldo inicial de **$100.000 COP** registrado bajo el concepto *"Bono de Apertura de Cuenta - Nuevo Cliente"*.
- [ ] Se permite abrir hasta **3 Cuentas de Ahorros** (0 corrientes) o hasta **2 Cuentas de Ahorros + 1 Cuenta Corriente**.
- [ ] Si el cliente intenta abrir una segunda Cuenta Corriente o una cuarta cuenta en total, el sistema bloquea la operación y muestra un mensaje de restricción.
- [ ] *Nota UX:* Si el cliente aún no tiene productos activos, el sistema le muestra un aviso invitándolo a crear su primera cuenta.

---

### US-05 | Adquisición de Tarjetas (Débito y Crédito)
**Como** cliente con al menos una cuenta activa,  
**quiero** adquirir tarjetas de débito o crédito asociadas a mis productos,  
**para** realizar compras y pagos fácilmente.

**Criterios de Aceptación:**
- [ ] El sistema permite asociar hasta **2 Tarjetas Débito** y **1 Tarjeta de Crédito** por producto, sin superar un máximo global de **5 tarjetas activas** por cliente.
- [ ] Los números de tarjeta generados siguen estándares de formato de franquicias (Visa / Mastercard) y se almacenan con datos sensibles enmascarados.
- [ ] Cada Tarjeta de Crédito se emite con un cupo predefinido según el perfil del cliente.
- [ ] El usuario puede configurar topes transaccionales y diferir compras a un número de cuotas en su Tarjeta de Crédito.

---

### US-06 | Resumen de Productos (Dashboard)
**Como** cliente autenticado,  
**quiero** ver listados todos mis productos con sus saldos y cupos actuales al entrar a la aplicación,  
**para** tener un panorama general de mis finanzas.

**Criterios de Aceptación:**
- [ ] El sistema agrupa de forma legible las cuentas activas del usuario mostrando su número enmascarado y saldo disponible.
- [ ] Cada cuenta muestra visualmente las tarjetas (débito y/o crédito) que tiene asociadas.
- [ ] Si el usuario no cuenta con productos asociados aún, se muestra un estado vacío con un acceso directo para crear su primera cuenta.

---

## Épica 3: Consultas, Extractos y Transacciones

### US-07 | Detalle de Producto e Historial de Movimientos
**Como** cliente,  
**quiero** visualizar el detalle y el historial de transacciones, compras y deducciones de cada producto,  
**para** llevar control exacto de mis movimientos.

**Criterios de Aceptación:**
- [ ] El sistema permite consultar los movimientos de hasta los últimos **180 días** por producto.
- [ ] Cada movimiento muestra fecha, hora, concepto, tipo (ingreso/egreso) y monto exacto.
- [ ] El listado se ordena cronológicamente del movimiento más reciente al más antiguo.

---

### US-08 | Simulación de Transferencias y Compras
**Como** cliente,  
**quiero** realizar compras con mis tarjetas o transferencias seleccionando cuenta de origen y destino,  
**para** mover mi saldo y generar historial transaccional.

**Criterios de Aceptación:**
- [ ] Antes de ejecutar la operación, el sistema valida el saldo disponible de la cuenta origen (o de la cuenta vinculada a la tarjeta débito) o el cupo disponible de la tarjeta de crédito.
- [ ] Si el monto supera el saldo o cupo disponible, la transacción se rechaza con un mensaje de error claro sin alterar los saldos.
- [ ] Toda operación financiera garantiza propiedades **ACID** (atomicidad, consistencia, aislamiento y durabilidad) para evitar descuadres entre saldos y movimientos.

---

### US-09 | Generación y Descarga de Extractos por Cuenta
**Como** cliente,  
**quiero** generar y descargar el extracto bancario mensual de cada producto asociado,  
**para** contar con un soporte formal de mis movimientos.

**Criterios de Aceptación:**
- [ ] El sistema permite seleccionar el producto y el mes específico del cual se desea generar el extracto.
- [ ] Si el mes seleccionado no registra actividad, el documento se genera igualmente reflejando saldo sin variaciones y cero movimientos en el periodo.
- [ ] El archivo PDF generado se descarga encriptado con contraseña, requiriendo el **número de cédula (CC)** del cliente para poder abrirse.
- [ ] *Nota / Fase 2:* Envío automático mensual de extractos al correo electrónico del titular.