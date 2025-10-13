# ASR’s – Requerimientos Significativos de Arquitectura

- **Escalabilidad:** el sistema debe poder crecer fácilmente y permitir la incorporación de nuevos módulos.  
- **Disponibilidad:** debe funcionar incluso sin conexión constante a internet, usando bases de datos locales.  
- **Mantenibilidad:** el código y la arquitectura deben ser claros y separados por capas, facilitando modificaciones.  
- **Seguridad:** el acceso a la información debe estar protegido mediante autenticación y roles de usuario.  
- **Integridad de datos:** los procesos de venta, inventario y facturación deben estar sincronizados y libres de inconsistencias.  
- **Usabilidad:** la interfaz debe ser simple y accesible, enfocada en la experiencia del usuario final.  

---

# Escenarios de Calidad
---

### **Escalabilidad**
- **Escenario:** Si el negocio crece y se requiere incorporar nuevos módulos (por ejemplo, gestión de proveedores o control de devoluciones), el sistema debe integrarlos sin afectar las funcionalidades existentes.  
- **Respuesta esperada:** Los nuevos módulos deben poder añadirse modificando solo componentes independientes, manteniendo el núcleo estable.

---

### **Disponibilidad**
- **Escenario:** Si el sistema se utiliza en un entorno sin conexión a internet, debe permitir registrar ventas, actualizar inventario y consultar información localmente.  
- **Respuesta esperada:** El sistema sigue operativo de manera local y sincroniza los datos cuando la conexión se restablezca.

---

### **Mantenibilidad**
- **Escenario:** Si se detecta un error en la gestión de facturas, el desarrollador debe poder corregirlo sin afectar otros módulos del sistema.  
- **Respuesta esperada:** La arquitectura modular y el código documentado permiten identificar, modificar y probar el componente afectado de forma independiente.

---

### **Seguridad**
- **Escenario:** Cuando un usuario intenta acceder a funciones restringidas sin los permisos adecuados, el sistema debe denegar el acceso y registrar el intento.  
- **Respuesta esperada:** El sistema bloquea el acceso, muestra un mensaje de error y registra el evento en el historial de seguridad.

---

### **Integridad de datos**
- **Escenario:** Si se realiza una venta que reduce el inventario, el sistema debe actualizar automáticamente las existencias y reflejar los cambios en el módulo de facturación.  
- **Respuesta esperada:** Los datos permanecen consistentes en todos los módulos (ventas, inventario y facturación).

---

### **Usabilidad**
- **Escenario:** Cuando un vendedor sin experiencia técnica utiliza el sistema, debe poder registrar una venta y generar una factura sin requerir ayuda externa.  
- **Respuesta esperada:** La interfaz guía al usuario con mensajes claros, botones visibles y flujos simples de navegación.

---

# Árbol de Priorización de Atributos de Calidad

**Nivel 1: Calidad del Sistema**  
├── **Integridad y Seguridad de Datos** *(Alta prioridad)*  
│   ├── Seguridad  
│   └── Integridad de datos  
├── **Escalabilidad y Mantenibilidad** *(Prioridad media)*  
│   ├── Escalabilidad  
│   └── Mantenibilidad  
└── **Usabilidad y Disponibilidad** *(Prioridad media-baja)*  
    ├── Usabilidad  
    └── Disponibilidad



