---
tipo: apunte
materia: Programación II
tags:
  - universidad
  - final
---
# 🧩 Resumen para el final: Objetos y TADs

> [!INFO] En el final (feb 2026)
> **Ejercicio 2, Objetos (5 pt):** a partir de un enunciado (ej. AnimaX):
> 1. Diagrama de clases (nombres y atributos) **con herencia**, y explicar estructuras de datos.
> 2. **Interfaz pública** de la clase principal: tipos de parámetros y de retorno.
> 3. **Constructores** de todas las clases.
> 4. Implementar **2 operaciones** (y los métodos que usen en las otras clases), a veces con un orden pedido (ej. **O(1)**).
>
> Piden **ocultamiento, abstracción y polimorfismo**, y estructuras que **minimicen la complejidad**.
>
> **Ejercicio 3, TADs (1 pt):** decir si una representación es adecuada y proponer una mejor.

Ver también: [[07-4-2026 Tads y Estructura de datos]] · [[14-4-2026 Clase repaso]] · [[17-03-2026 Complejidad Algorítmica y Asintótica]]

---

## 🧱 1. Los 4 conceptos (y cómo se ven en código)

| Concepto | Qué es | En el código |
|---|---|---|
| **Ocultamiento (encapsulamiento)** | Nadie de afuera toca los datos directamente | Atributos `private`; acceso por métodos |
| **Abstracción** | Mostrar *qué* hace, no *cómo* | Clases `abstract`, interfaces, la interfaz pública del TAD |
| **Herencia** | Una clase hija "es un" tipo de la clase padre y reutiliza lo común | `class Pelicula extends Produccion` |
| **Polimorfismo** | El mismo mensaje hace cosas distintas según el objeto real | Una lista de `Produccion` donde cada una calcula su costo a su manera |

### Sobreescritura vs. sobrecarga

| | Sobreescritura (*override*) | Sobrecarga (*overload*) |
|---|---|---|
| Dónde | En la **hija**, el mismo método del padre | En la **misma clase** |
| Firma | **Igual** | Mismo nombre, **parámetros distintos** |
| Ejemplo | `@Override double costo()` | `agregar(Actor a)` y `agregar(String dni)` |
| Se decide | En **ejecución** (polimorfismo) | Al **compilar** |

---

## 🏛️ 2. Herencia con clase abstracta (el patrón del final)

Cuando el enunciado dice "**pueden ser de distintos tipos, pero todas tienen…**" → **clase abstracta** con lo común y una **hija por tipo**.

```java
public abstract class Envio {                     // no se puede instanciar
    private String codigo;                        // ocultamiento
    protected double pesoKg;                      // protected: lo ven las hijas

    public Envio(String codigo, double pesoKg) {
        this.codigo = codigo;
        this.pesoKg = pesoKg;
    }

    public String getCodigo() { return codigo; }

    public abstract double costo();               // cada tipo lo calcula distinto
}

public class EnvioExpress extends Envio {
    private int horasEntrega;

    public EnvioExpress(String codigo, double pesoKg, int horasEntrega) {
        super(codigo, pesoKg);                    // primero el constructor del padre
        this.horasEntrega = horasEntrega;
    }

    @Override
    public double costo() {
        double base = pesoKg * 1000;
        return horasEntrega < 24 ? base * 1.5 : base;
    }
}
```

Después, en la clase principal, **polimorfismo**:

```java
for (Envio e : envios.values())
    total += e.costo();                           // cada uno usa su versión
```

> [!TIP] Dónde poner cada regla del enunciado
> - Regla que vale **para todos** → en la clase padre (método concreto).
> - Regla que **cambia según el tipo** → método abstracto en el padre + `@Override` en cada hija.
> - Regla que depende de **otro objeto** (ej. "si el actor es categoría 1 o 2…") → que ese objeto lo resuelva (método en `Actor`), no la clase principal.
>
> Si un "tipo" tiene `if (tipo.equals("pelicula"))` en la clase principal, **ahí faltó polimorfismo**.

### Relaciones en el diagrama
- **Herencia (es un):** flecha con triángulo de la hija al padre.
- **Asociación / composición (tiene un):** un atributo de ese tipo (o una colección).
- Para el examen alcanza con **nombre de clase y atributos** (con su tipo) y las flechas.

---

## 🗂️ 3. Elegir la estructura de datos (lo que más puntúa)

> [!IMPORTANT] Regla práctica
> **"Buscar por X"** (código, DNI, nombre) → `HashMap<X, Objeto>` → **O(1)**.
> Si además piden **en orden** → `TreeMap` (O(log n)) u ordenar al final.

| Necesito… | Uso | Costo |
|---|---|---|
| Buscar por clave | `HashMap<K, V>` | O(1) |
| Que no haya repetidos, sin clave | `HashSet<T>` | O(1) |
| Recorrer en orden de inserción | `ArrayList<T>` / `LinkedList<T>` | agregar O(1), buscar O(n) |
| Ordenado por clave | `TreeMap<K, V>` | O(log n) |
| FIFO / LIFO | `LinkedList` como `Queue` / `ArrayDeque` como pila | O(1) |
| Relacionar un objeto con un número (ej. actor → palabras) | `HashMap<Actor, Integer>` (o `HashMap<String, Integer>` por DNI) | O(1) |

### Truco del **O(1)** para consultas de totales

Si piden "consultar el total de X **en O(1)**", **no se recorre nada al consultar**: se guarda un **acumulado** que se actualiza **cada vez que se registra** algo.

```java
private HashMap<String, Double> totalPorZona;     // zona → total acumulado

public void registrarEnvio(Envio e, String zona) {
    envios.put(e.getCodigo(), e);
    double actual = totalPorZona.getOrDefault(zona, 0.0);
    totalPorZona.put(zona, actual + e.costo());   // actualizo al registrar
}

public double totalZona(String zona) {            // O(1)
    return totalPorZona.getOrDefault(zona, 0.0);
}
```

> [!WARNING] Ojo
> Esto funciona si el costo **no cambia** después de registrarlo. Si puede cambiar, hay que actualizar el acumulado en ese momento también.

### Top N (ej. "top 10 con más…")
Pasar los valores a una lista, ordenarla con un `Comparator` y tomar los primeros N → O(n log n). Hay que explicarlo así en el examen.

---

## ☕ 4. Herramientas de Java que la cátedra quiere ver

### `equals` y `hashCode`
Si usás un objeto propio como **clave** de un `HashMap` o en un `HashSet`, tenés que sobreescribir **los dos**, comparando por el identificador (ej. DNI):

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (!(o instanceof Actor)) return false;
    return dni.equals(((Actor) o).dni);
}

@Override
public int hashCode() { return dni.hashCode(); }
```

### Iteradores y foreach

```java
for (Envio e : envios.values()) { ... }           // foreach

Iterator<Envio> it = lista.iterator();            // iterador: permite borrar mientras recorrés
while (it.hasNext()) {
    Envio e = it.next();
    if (e.costo() == 0) it.remove();
}
```
Borrar con `lista.remove()` **dentro de un foreach** tira `ConcurrentModificationException`; con `it.remove()` no.

### `StringBuilder`
Concatenar Strings con `+` dentro de un bucle crea un String nuevo en cada vuelta. Con `StringBuilder` se modifica el mismo:

```java
StringBuilder sb = new StringBuilder();
for (Envio e : envios.values())
    sb.append(e.getCodigo()).append(": ").append(e.costo()).append("\n");
return sb.toString();
```

### Validar con excepciones
```java
if (envios.containsKey(codigo))
    throw new IllegalArgumentException("El envío ya existe");
```

### Interfaces
Un contrato **sin estado**: solo firmas de métodos (como `IBilletera` del TP). Una clase puede implementar **varias** interfaces pero heredar de **una sola** clase.

---

## 📝 5. Cómo resolver el ejercicio de objetos en el examen

1. **Subrayar sustantivos** del enunciado → candidatos a clases. Los que tienen "distintos tipos" → herencia.
2. **Subrayar las consultas** (C, D, E, F) → definen qué estructura necesita la clase principal (¿busco por código? `HashMap` por código; ¿total por franquicia en O(1)? acumulado por franquicia).
3. **Diagrama:** clases, atributos con tipo, herencia y colecciones.
4. **Interfaz pública** de la principal: una línea por operación del enunciado, con tipos y qué devuelve.
5. **Constructores:** todos inicializan sus colecciones (`new HashMap<>()`), y las hijas llaman a `super(...)`.
6. **Implementar** las 2 operaciones pedidas y los métodos de las otras clases que usen.
7. Al lado, **justificar**: dónde hay ocultamiento, abstracción y polimorfismo, y la complejidad de cada operación implementada.

---

## 🧠 6. TADs: ¿la representación es adecuada?

Un TAD define **qué datos y qué operaciones** tiene, **no cómo** está implementado. La representación (la estructura que elegís) tiene que:
- poder hacer **todas** las operaciones del TAD,
- hacerlo de forma **eficiente** para las operaciones frecuentes,
- **no duplicar** datos que se puedan desincronizar,
- dejar que cada TAD maneje **lo suyo** (no meterse en los datos de otro).

### Preguntas para hacerse frente a una representación
1. ¿Qué operaciones va a tener que hacer el TAD? (Si el enunciado no las dice, suponé las obvias: registrar, buscar, consultar.)
2. ¿Hay **listas donde se busca por clave**? → buscar en una lista es O(n); un **diccionario** (`HashMap`) por esa clave da O(1).
3. ¿Hay datos **repetidos** en dos lugares (ej. el mismo equipo guardado en el club y dentro de cada reserva como copia)?
4. ¿Falta información para alguna operación? (ej. no se puede saber qué reservas tiene un equipo sin recorrer todas las canchas)
5. ¿Algún TAD conoce detalles internos de otro que no debería?

### Plantilla de respuesta
> "**No es adecuada** porque [operación] obliga a recorrer [lista] → O(n), y [otro problema]. Propongo [diccionario por clave X / conjunto / …], así [operación] queda en O(1) y [cada TAD se encarga de lo suyo / no hay datos duplicados]."

### IREP
El **invariante de representación**: lo que **siempre** tiene que cumplirse en los datos para que el objeto sea válido. Ejemplos:
- Las colecciones nunca son `null`.
- La clave del diccionario coincide con el código del objeto guardado (`envios.get(c).getCodigo().equals(c)`).
- Los acumulados coinciden con la suma real (`totalPorZona.get(z)` = suma de costos de los envíos de esa zona).
- Categoría entre 1 y 5; cantidades ≥ 0; no hay repetidos.
