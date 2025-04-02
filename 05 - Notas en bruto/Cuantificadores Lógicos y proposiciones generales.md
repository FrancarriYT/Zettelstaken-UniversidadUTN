**2025-03-19 18:00**

**Status:** #Kid

**Etiquetas**: [[Lógica y Estructuras Discretas]] [[02 - Areas/etiquetas/Lógica]]

# Cuantificación y proposiciones generales

Cuantificar es decir cuantos elementos de una proposición cumplen el enunciado.
En estos cuantificadores se usan palabras como “todos, algunos, algún, existen un, al menos un, ninguno”.

#### 🔹Ejemplos

Después de un terremoto:   (100 edificios por ejemplo)

- TODOS los edificios quedaron de pie       (100)
- VARIOS edificios quedaron de pie            (2…99)
- AL MENOS UN edificio quedo en pie       (1…100)
- NINGUN edificio quedo de pie                  (0)
  

## 🔹Símbolos

>**Ɐ**   El cual es el _cuantificador universal_ (todos)
>**Ǝ**    El cual es el _cuantificador existencial_ (al menos uno)

- Modos de uso:

**Ɐ**ₓ (P)          TODOS los  ₓ _(x)_  cumplen P
**Ǝ**ₓ (P)           AL MENOD UN  ₓ _(x)_  cumple P
¬**Ɐ**ₓ (P)       NO TODOS los  ₓ _(x)_  cumplen P
¬**Ǝ**ₓ (P)        NINGUN  ₓ _(x)_  cumplen P 

🔹 Teniendo en cuenta el ejemplo anterior, y definiendo que:
    e = edificios       p = de pie
🔹Aplicaremos los modelos de uso

**Ɐ**ₑ (P)          TODOS los  ₑ _(e; edificios)_  cumplen P
**Ǝ**ₑ (P)           AL MENOD UN  ₑ _(e; edificio)_  cumple P
¬**Ɐ**ₑ (P)       NO TODOS los  ₑ _(e; edificios)_  cumplen P
¬**Ǝ**ₑ (P)        NINGUN  ₑ _(e; edificio)_  cumplen P

## 🔹Equivalencia de cuantificadores

### **Ɐ**ₓ (P) = ¬**Ǝ**ₓ (¬P)

- El cuantificador es remplazado y se lo niega (en este caso **Ɐ** pasa a ser **Ǝ** y se le aplica ¬ )
     otro ejemplo es ¬**Ɐ**ₓ (P) = **Ǝ**ₓ (¬P)
- y la cualidad (P en este caso) se niega
  
## 🔹Negación de cuantificadores

Sirve para encontrar frases equivalentes que tengan el mismo significado que la proposición negada

**Ɐ**ₓ (P)   →   ¬**Ɐ**ₓ (P)
### Ver también

- [[[[Proposiciones Generales]]