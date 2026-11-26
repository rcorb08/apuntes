# Guía de Comandos y Conceptos para el Examen
**Entorno:** Terminal de Linux (Kali Linux / Ubuntu)

---

## 1. Diferencias Clave (Para no confundirlos)

| Concepto | ¿Qué hace? | ¿Usa clave? | ¿Es reversible? | Ejemplo típico |
| :--- | :--- | :---: | :---: | :--- |
| **Codificar** (*Encoding*) | Cambia el formato de representación de los datos para transportarlos o leerlos mejor. | **No** | **Sí** | Base64, Hexadecimal |
| **Hash** | Crea una "huella digital" única, determinista y de longitud fija. | **No** | **No** | MD5, SHA-1, SHA-256 |
| **Cifrar** (*Encryption*) | Transforma el mensaje ocultando su contenido según una regla o clave. | **Sí** (o parámetro fijo) | **Sí** (con la clave) | César, ROT13, AES |

---

## 2. Comandos de Hash (Huellas Digitales)

### Regla de oro: `echo -n` y `|`
* **`echo -n "texto"`**: Imprime el texto **sin añadir un salto de línea invisible (`\n`)** al final. Si olvidas el `-n`, el hash cambiará por completo.
* **`|`** (*pipe* o tubería): Envía el resultado del comando de la izquierda directamente como entrada al comando de la derecha.

### Comandos principales
* **MD5** (32 caracteres hexadecimales / 128 bits):
  ```bash
  echo -n "TextoSecreta" | md5sum
  ```
* **SHA-1** (40 caracteres hexadecimales / 160 bits):
  ```bash
  echo -n "TextoSecreta" | sha1sum
  ```
* **SHA-256** (64 caracteres hexadecimales / 256 bits):
  ```bash
  echo -n "TextoSecreta" | sha256sum
  ```

### Limpiar la salida al encadenar hashes (`awk`)
Los comandos `*sum` devuelven el hash seguido de dos espacios y un guion (`hash  -`). Si vas a pasar ese hash a otro comando (por ejemplo, hacer SHA-256 y luego MD5), debes limpiar esa "basura" extra:
```bash
echo -n "TextoSecreta" | sha256sum | awk '{printf $1}' | md5sum
```
* **`awk '{printf $1}'`**: Se queda únicamente con la primera columna (`$1`, el hash limpio) y la imprime sin salto de línea (`printf`).

### ¿Cómo "romper" o buscar un hash?
Como un hash **no se puede descifrar**, si te piden el texto original de un hash conocido:
1. Búscalo en diccionarios o bases de datos precalculadas (ej. *CrackStation*, *DCode*).
2. **Verifica siempre en tu terminal** hasheando la palabra encontrada con `echo -n "palabra" | md5sum` para confirmar que coincide con el hash del enunciado.

---

## 3. Comandos de Codificación

### Base64
* **Reconocimiento:** Usa letras (`A-Z`, `a-z`), números (`0-9`), `+`, `/` y suele terminar en `=` o `==` de relleno (*padding*).
* **Decodificar texto:**
  ```bash
  echo -n "c3VwZXJzZWNyZXRv" | base64 -d
  ```
* **Decodificar un archivo:**
  ```bash
  base64 -d fichero.txt
  ```
* **Codificar a Base64 (para comprobar):**
  ```bash
  echo -n "supersecreto" | base64
  ```

### Hexadecimal (Base 16)
* **Reconocimiento:** Solo contiene números (`0-9`) y letras de la `a` a la `f` (en mayúsculas o minúsculas). Tiene longitud par porque **2 caracteres hexadecimales = 1 byte**.
* **Decodificar a texto legible:**
  ```bash
  echo -n "4b6572636b686f666673" | xxd -r -p
  ```
  * `-r`: Invierte el proceso (de hex a texto/binario).
  * `-p`: Lee formato plano (*plain*), sin formato de volcado de memoria.
* **Codificar texto a hexadecimal (para comprobar):**
  ```bash
  echo -n "Kerckhoffs" | xxd -p
  ```

---

## 4. Comandos de Cifrado Clásico

### ROT13 (César con desplazamiento 13)
* **Reconocimiento:** Solo letras mezcladas que parecen palabras con las letras desplazadas. Como el alfabeto inglés tiene 26 letras, aplicar ROT13 dos veces ($13 + 13 = 26$) devuelve el texto original.
* **Cifrar o descifrar con `tr`:**
  ```bash
  echo -n "FrthevqnqCbeBfphevqnqAbShapvban" | tr 'A-Za-z' 'N-ZA-Mn-za-m'
  ```
  * **`tr`** (*translate*): Sustituye cada letra del primer grupo por su correspondiente en el segundo grupo desplazado 13 posiciones.

---

## 5. Transformaciones Útiles de Texto

* **Pasar texto a MAYÚSCULAS:**
  ```bash
  echo -n "masterofpuppets" | tr '[:lower:]' '[:upper:]'
  ```
* **Pasar texto a minúsculas:**
  ```bash
  echo -n "MASTEROFMUPPETS" | tr '[:upper:]' '[:lower:]'
  ```

---

## 6. Protocolo Rápido para el Examen (Sin Pistas)

1. **Observa la cadena que te dan:**
   * ¿Tiene solo `0-9` y `a-f`?
     * **32 caracteres** $\rightarrow$ Probablemente **MD5**.
     * **40 caracteres** $\rightarrow$ Probablemente **SHA-1**.
     * **64 caracteres** $\rightarrow$ Probablemente **SHA-256**.
     * **Longitud par distinta** $\rightarrow$ Prueba **Hexadecimal** (`xxd -r -p`).
   * ¿Tiene mayúsculas, minúsculas, números y acaba en `=` o `==`? $\rightarrow$ Prueba **Base64** (`base64 -d`).
   * ¿Son solo letras normales sin sentido aparente? $\rightarrow$ Prueba **ROT13** (`tr 'A-Za-z' 'N-ZA-Mn-za-m'`).
2. **Deshaz las capas de fuera hacia dentro:** Si al decodificar algo sale otra cadena codificada (por ejemplo, Base64 $\rightarrow$ Hex $\rightarrow$ Texto), sigue decodificando hasta obtener palabras legibles.
3. **Lee bien qué pide la flag:** Fíjate si pide `flag{texto}` o `flag{md5}` / `flag{sha256}` y recuerda **no incluir** los espacios ni el guion `-` final de `md5sum`.
4. **Cuidado al pegar en la terminal:** Si al pegar texto aparecen los símbolos `200~` al principio y `201~` al final, bórralos antes de pulsar Enter.