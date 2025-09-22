# 📌 Práctica de Github Classroom

## 👤 Student Info

¡Modifica el README con tus datos!

- Nombre:
- Matrícula:
- Fecha:

## 📝 Description

En esta actividad debes crear un programa en Java que simule un cajero automático con las siguientes clases:

- Clase Account
  - accountNo: número de cuenta
  - ownerName: nombre del dueño
  - amount: saldo disponible
  - accountType: tipo de cuenta ("ahorro" o "transacción")
  - Métodos:
    - deposit(double value) → Aumenta el saldo de la cuenta.
    - withdraw(double value) → Disminuye el saldo de la cuenta.

- Clase ATM:
  - Métodos:
    - withdraw(Account cuenta) → Retirar dinero.
    - deposit(Account cuenta) → Ingresar dinero.
    - transfer(Account origen, Account destino) → Transferir dinero entre cuentas.
    - verCantidad(Account cuenta) → Consultar saldo e información de la cuenta.

> Los métodos deben cumplir la lógica esperada: validar saldo antes de retirar o transferir, actualizar correctamente el saldo y mostrar la información correcta en verCantidad.

## 🎯 Objectives

- Practicar la implementación de clases en java.
- Manejar operaciones básicas de un cajero automático (depositar, retirar, transferir, consultar saldo).
- Validar las operaciones con condiciones lógicas.

## 🛠️ Instructions

- Clonar el repositorio.
- Implementar la clase Account con los atributos y métodos descritos.
- Implementar la clase ATM con los métodos withdraw, deposit, transfer y verCantidad.
- No modificar los tests unitarios incluidos en el proyecto.
- Ejecutar los tests para verificar que tu implementación es correcta.

## 🧪 Testing Instructions

Para correr las pruebas automáticas incluidas en el proyecto:

```cmd
./gradlew test
```

## Ejecutar el programa con Gradle

```cmd
./gradlew run

```

Esto ejecutará el método main de la clase App y permitirá interactuar con el usuario por consola.

## ¡Recuerda

```cmd
git add -A
git commit -m "<descripcion-del-commit>"
git push -u origin <rama>
```

## ✅ Resultado

(Añadir captura de pantalla del resultado de la ejecución)
