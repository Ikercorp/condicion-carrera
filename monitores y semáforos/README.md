# Condición de Carrera y Programación Concurrente
**Asignatura:** Sistemas Operativos / Programación Concurrente  
**Alumno:** Iker Sánchez  
**Fecha:** 30/09/2025  

---

## 1. Descripción del Problema
En sistemas concurrentes, múltiples hilos acceden a recursos compartidos. Si no se controla el acceso, el resultado depende del orden de ejecución: esto se conoce como **condición de carrera**. Por ejemplo, si dos hilos incrementan un contador simultáneamente, una actualización puede perderse. Para evitar inconsistencias, se utilizan **mecanismos de exclusión mutua y sincronización** como semáforos y monitores.

---

## 2. Objetivo
Demostrar el manejo de exclusión mutua mediante:

1. **Semáforos** (`Semaphore` de Java)  
2. **Monitores** (`synchronized` + `wait/notify`)  

Se implementa el clásico problema **Productor-Consumidor**, permitiendo observar la coordinación y evitar condiciones de carrera.

---

## 3. Explicación de Semáforos y Monitores
- **Semáforos:** Contadores protegidos con operaciones `acquire()` y `release()`. Un semáforo binario actúa como mutex; un semáforo contador controla múltiples recursos. Garantiza exclusión y señalización.  
- **Monitores:** Abstracción que combina estado compartido y métodos. En Java, cada objeto tiene monitor implícito. `synchronized` asegura exclusión mutua y `wait()/notify()` permite coordinar hilos. Facilita escribir código seguro y legible.

---

## 4. Código Fuente
- `SemaphoreSolution.java`  
- `MonitorSolution.java`  

---

## 5. Compilación y Ejecución
```bash
# Compilar
javac SemaphoreSolution.java
javac MonitorSolution.java

# Ejecutar
java SemaphoreSolution 2 2 5 10
java MonitorSolution 2 2 5 10
