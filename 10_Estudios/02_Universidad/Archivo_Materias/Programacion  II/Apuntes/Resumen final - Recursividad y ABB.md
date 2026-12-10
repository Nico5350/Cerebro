---
tipo: apunte
materia: Programación II
tags:
  - universidad
  - final
---
# 🌳 Resumen para el final: Recursividad, AB y ABB

> [!INFO] En el final (feb 2026)
> **Ejercicio 1 (4 pt):** implementar un método **recursivo** en `ABB<T>` usando el **IREP**, **sin estructuras auxiliares**, y analizar su complejidad (quién es n, peor caso, balanceado vs. no balanceado), además de explicar **cómo aprovechaste el IREP**.

Ver también: [[12-5-26 Clase virtual Recursividad y Arbol binario]] · [[Arboles Binarios.pdf]] · [[Recursividad y arboles.pdf]]

---

## 🔁 1. Recursividad

Una función recursiva tiene:
1. **Uno o más casos base:** se resuelven sin volver a llamarse.
2. **Una llamada recursiva** con un problema **más chico**, que se acerca al caso base.

> [!TIP] Receta para pensar cualquier método recursivo
> 1. ¿Cuál es el caso más chico posible (nodo `null`, lista vacía, `n == 0`)? → **caso base**
> 2. Si ya tuviera resuelto el problema para los hijos (o para `n-1`), ¿cómo armo la respuesta? → **paso recursivo**
> 3. ¿Cada llamada achica el problema? Si no, hay recursión infinita (`StackOverflowError`).

### Búsqueda binaria (arreglo ordenado)

```java
int busqBin(int[] a, int x) {
    return busqBin(a, x, 0, a.length - 1);
}

private int busqBin(int[] a, int x, int desde, int hasta) {
    if (desde > hasta) return -1;               // caso base: no está
    int medio = (desde + hasta) / 2;
    if (a[medio] == x) return medio;            // caso base: lo encontré
    if (x < a[medio]) return busqBin(a, x, desde, medio - 1);
    return busqBin(a, x, medio + 1, hasta);
}
```
Cada llamada descarta la mitad → **O(log n)**.

### Insertar en una lista enlazada ordenada

```java
public void insertar(int x) {
    primero = insertar(primero, x);
}

// Devuelve el nuevo "primero" de la sublista
private Nodo insertar(Nodo actual, int x) {
    if (actual == null || x <= actual.dato) {   // caso base: va acá
        Nodo nuevo = new Nodo(x);
        nuevo.sig = actual;
        return nuevo;
    }
    actual.sig = insertar(actual.sig, x);       // sigo por el resto
    return actual;
}
```
Peor caso: va al final → **O(n)**.

> [!NOTE] Patrón "método público + privado"
> El **público** recibe lo que pide el enunciado y arranca desde la raíz (o el primero).
> El **privado** recibe además el **nodo actual** (y lo que haga falta: nivel, desde/hasta, etc.).
> Es el patrón que se usa en **todos** los ejercicios de árboles.

---

## 🌲 2. Árboles: vocabulario

| Término | Significado |
|---|---|
| Raíz | Único nodo sin padre |
| Hoja | Nodo sin hijos |
| Nodo interno | Tiene al menos un hijo |
| Nivel | La raíz es nivel 1; sus hijos, nivel 2, etc. |
| Altura | Cantidad de niveles: de la raíz a la hoja más lejana (árbol vacío = 0, solo raíz = 1) |
| Grado | Máximo de hijos que tiene un nodo |
| Rama | Camino de la raíz a una hoja |
| Balanceado | En **todos** los nodos: \|altura(izq) − altura(der)\| ≤ 1 |
| Completo | El último nivel tiene todas las hojas posibles → $2^h - 1$ nodos |

**IREP de un AB:** se llega a todos los nodos desde la raíz · cada nodo tiene un solo padre · no hay ciclos · cada nodo tiene a lo sumo 2 hijos.

### Esqueleto de la cátedra

```java
public class AB<T> {
    protected Nodo raiz;

    private class Nodo {
        T elem;
        Nodo izq, der;
        Nodo(T elem) { this.elem = elem; }
    }
}
```

### Dos formas de poner el caso base

```java
// Versión 1: chequeo antes de llamar (nunca se llama con null)
private int cantNodos(Nodo n) {
    int izq = (n.izq == null) ? 0 : cantNodos(n.izq);
    int der = (n.der == null) ? 0 : cantNodos(n.der);
    return 1 + izq + der;
}

// Versión 2: el caso base es el nodo null (más corta, menos errores)
private int cantNodos(Nodo n) {
    if (n == null) return 0;
    return 1 + cantNodos(n.izq) + cantNodos(n.der);
}
```

> [!TIP] Recomendación
> Usá la **versión 2** (`if (n == null)`). Es más difícil olvidarse un caso.

### Métodos clásicos de AB (recorren todo → O(n))

```java
private int altura(Nodo n) {
    if (n == null) return 0;
    return 1 + Math.max(altura(n.izq), altura(n.der));
}

private boolean pertenece(Nodo n, T elem) {      // en un AB común hay que mirar todo
    if (n == null) return false;
    return n.elem.equals(elem) || pertenece(n.izq, elem) || pertenece(n.der, elem);
}
```

Fijate que `pertenece` es un **acumulador booleano con OR** (∃), igual que en el primer parcial.

### Recorridos

| Recorrido | Orden | En un ABB da… |
|---|---|---|
| **Preorden** | raíz → izq → der | Sirve para copiar el árbol |
| **Inorden** | izq → raíz → der | Los elementos **de menor a mayor** |
| **Inorden inverso** | der → raíz → izq | Los elementos **de mayor a menor** |
| **Postorden** | izq → der → raíz | Sirve para borrar o calcular desde las hojas |

---

## 🔎 3. ABB (Árbol Binario de Búsqueda)

```java
public class ABB<T extends Comparable<T>> { ... }
```

> [!IMPORTANT] IREP del ABB (lo que te piden "aprovechar")
> Todo lo del AB, y además, **para cada nodo**:
> - todos los elementos del subárbol **izquierdo** son **menores** que el nodo,
> - todos los del subárbol **derecho** son **mayores**,
> - (en general) **no hay repetidos**.

### ¿Qué significa "aprovechar el IREP"?
- **Buscar un elemento:** no hace falta recorrer los dos lados; comparás y bajás por **uno solo** (como la búsqueda binaria).
- **Mínimo:** siempre bajar a la izquierda. **Máximo:** siempre a la derecha.
- **Ordenado:** el inorden ya sale ordenado, sin ordenar después.
- **Podar:** si buscás elementos en un rango, no entrás a los subárboles que seguro quedan afuera.

### Comparar con `compareTo`

```java
int c = elem.compareTo(n.elem);
// c < 0  → elem es menor  → voy a la izquierda
// c == 0 → es este nodo
// c > 0  → elem es mayor  → voy a la derecha
```

### Métodos base del ABB

```java
public boolean pertenece(T elem) { return pertenece(raiz, elem); }

private boolean pertenece(Nodo n, T elem) {
    if (n == null) return false;
    int c = elem.compareTo(n.elem);
    if (c == 0) return true;
    if (c < 0) return pertenece(n.izq, elem);   // ← solo un lado: IREP
    return pertenece(n.der, elem);
}

public void agregar(T elem) { raiz = agregar(raiz, elem); }

private Nodo agregar(Nodo n, T elem) {
    if (n == null) return new Nodo(elem);       // acá va el nuevo
    int c = elem.compareTo(n.elem);
    if (c < 0)      n.izq = agregar(n.izq, elem);
    else if (c > 0) n.der = agregar(n.der, elem);
    // c == 0: ya estaba, no agrego repetidos
    return n;
}

private T minimo(Nodo n) {                      // n != null
    if (n.izq == null) return n.elem;
    return minimo(n.izq);
}
```

### Quitar (el más difícil)

Se busca el nodo y hay 3 casos:
1. **Es hoja** → se reemplaza por `null`.
2. **Tiene un solo hijo** → se reemplaza por ese hijo.
3. **Tiene dos hijos** → se reemplaza su valor por el **mínimo del subárbol derecho** (o el máximo del izquierdo) y se quita ese otro nodo.

```java
private Nodo quitar(Nodo n, T elem) {
    if (n == null) return null;
    int c = elem.compareTo(n.elem);
    if (c < 0)      n.izq = quitar(n.izq, elem);
    else if (c > 0) n.der = quitar(n.der, elem);
    else {
        if (n.izq == null) return n.der;        // casos 1 y 2
        if (n.der == null) return n.izq;
        n.elem = minimo(n.der);                 // caso 3
        n.der = quitar(n.der, n.elem);
    }
    return n;
}
```

### Trabajar con niveles

Cuando el ejercicio habla de **niveles**, se pasa el nivel actual como parámetro:

```java
private int cantEnNivel(Nodo n, int nivelActual, int nivelBuscado) {
    if (n == null) return 0;
    if (nivelActual == nivelBuscado) return 1;  // no hace falta bajar más
    return cantEnNivel(n.izq, nivelActual + 1, nivelBuscado)
         + cantEnNivel(n.der, nivelActual + 1, nivelBuscado);
}
```

> [!TIP] Para armar un String ordenado sin estructuras auxiliares
> Recorrer en **inorden** (menor → mayor) o **inorden inverso** (mayor → menor) y concatenar en ese orden: así no hace falta guardar en una lista y ordenar.

---

## ⏱️ 4. Complejidad en árboles

**n = cantidad de nodos del árbol.** Y **h = altura**.

| Operación | Balanceado | No balanceado (peor caso: degenerado en "lista") |
|---|---|---|
| Recorrer todo (cantNodos, altura, toString, pertenece en un AB) | O(n) | O(n) |
| Buscar / agregar / quitar en un **ABB** | O(log n) | O(n) |
| Mínimo / máximo en un ABB | O(log n) | O(n) |

> [!IMPORTANT] Por qué
> En un ABB las operaciones bajan por **un solo camino** → cuestan **O(h)**.
> - **Balanceado:** $h \approx \log_2 n$ → O(log n).
> - **Degenerado** (por ejemplo, insertando 1, 2, 3, 4, … en orden): cada nodo tiene un solo hijo, $h = n$ → O(n).

### Cómo escribir el análisis en el examen (plantilla)
1. **Quién es n:** "n es la cantidad de nodos del ABB".
2. **Qué hace el método:** "baja por un solo camino (compara y elige un lado)" o "visita todos los nodos una vez".
3. **Peor caso:** describirlo (el elemento no está / está en la hoja más profunda / el árbol es una lista).
4. **Resultado:** balanceado → O(log n) o O(n); no balanceado → O(n).
5. **Ojo con lo que hacés en cada nodo:** si en cada nodo llamás a `altura()` (O(n)), el total puede ser **O(n²)**, como en `balanceado()` versión 1. Y concatenar Strings en cada nodo también cuesta.

> [!WARNING] Errores comunes
> - Decir "O(log n)" sin aclarar que es **solo si está balanceado**.
> - Usar una lista o un arreglo auxiliar cuando el enunciado dice **sin estructuras auxiliares**.
> - Recorrer los dos subárboles en un ABB cuando con el IREP alcanzaba con uno → piden que **expliques** la poda.
> - Olvidar el caso del **árbol vacío** (`raiz == null`) y del **elemento que no está** (el enunciado suele pedir `null`).
