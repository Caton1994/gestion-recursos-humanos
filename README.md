# Sistema de Gestión de Recursos Humanos

Proyecto académico desarrollado en C#. El sistema permite gestionar empleados, calcular salarios, registrar vacaciones e incapacidades, siguiendo las normativas laborales costarricenses.

# Integrantes del equipo

- José Uriel Alemán Catón  


# Tecnologías utilizadas

- C# (.NET Framework)
- Visual Studio
- Entity Framework
- SQL Server
- Arquitectura MVC
- CSS personalizado

# 📦 Estructura del sistema

# 1. Módulo de Empleados
- CRUD completo: crear, leer, actualizar y eliminar empleados.
- Campos: nombre, cédula, fecha de nacimiento, fecha de ingreso, género, teléfono, residencia, puesto, escolaridad y departamento.

# 2. Módulo de Salarios
- Cálculo automático del salario bruto y neto según escolaridad, departamento y años de servicio.
- Aplicación de deducciones legales: CCSS, IVM, Banco Popular, Fondo de Mortalidad e impuesto sobre la renta.

# 3. Módulo de Vacaciones
- Registro de vacaciones por empleado.
- Cálculo de días disponibles según antigüedad.

### 4. Módulo de Incapacidades
- Registro de incapacidades por tipo (INS, CCSS, Médico Privado).
- Control de fechas y duración.

## 📐 Arquitectura

El proyecto sigue el patrón **Modelo-Vista-Controlador (MVC)**, con separación clara entre lógica de negocio, servicios, controladores y vistas.

## 📊 Cálculos destacados

- Salario bruto: basado en salario base, anualidades y complementos.
- Salario neto: deducciones aplicadas según porcentajes oficiales.
- Vacaciones: días hábiles según años de servicio.



## 📄 Manual de Usuario

Incluido en formato PDF dentro del repositorio. Contiene instrucciones detalladas, ilustraciones y guía de uso para cada módulo.




   
 
