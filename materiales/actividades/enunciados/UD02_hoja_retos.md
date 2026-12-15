# 🎄 Concurso final de Seguridad Informática · Hoja de retos por equipos

**Equipo:** ______________________ **Integrantes:** ______________________________________

> Usad el **PC** para resolver (CyberChef en https://gchq.github.io/CyberChef/ o el terminal de Kali) y **un solo móvil por equipo** para responder en el juego. ¡Gana el equipo que acierte **y** sea rápido!
> Alfabeto de **26 letras sin Ñ** (como en clase).

---

## Ronda 2 · Manos a la obra

| Reto | Qué hay que hacer | Dato |
|---|---|---|
| **1** | Decodificad este texto en **Base64**. | `SEFDS0VSIEVUSUNP` |
| **2** | Está cifrado con **César**, pero **no sabéis la clave**. Probad todas (fuerza bruta). | `YLGTOLO DPRFCL` |
| **3** | Descifrad este **Vigenère** con la clave **SMR**. | `NMTSOZGZVK` |
| **4** | Calculad el **SHA-256** de la palabra `turron` **sin salto de línea** y fijaos en los 8 primeros caracteres. | `echo -n turron \| sha256sum` |
| **5** | Una contraseña tiene este **MD5**. Es una de las 4 opciones del juego: ¡averiguad cuál! | `bf309d6bc17af9a57dbdd8a3e860b28a` |
| **6** | Pasad de **hexadecimal** a texto. | `43 49 46 52 41 44 4F` |
| **7** | **Escítala** con 4 letras por vuelta. Escribid en **columnas de 4** y leed por filas. | `VCETAISOCOYDANAO` |
| **8** | **Análisis de frecuencias**: este texto está en César. ¿Cuál es la clave? (Pista: en español la letra más frecuente es la E). | ver abajo |

**Texto del reto 8:**

```
LS XBL LZABKPH ZLNBYPKHK PUMVYTHAPJH UBUJH WPLYKL ZBZ KHAVZ WVYXBL ZPLTWYL OHJL JVWPHZ KL ZLNBYPKHK
```

---

## Ronda 4 · Reto final: la caja fuerte 🔐

Tres pasos encadenados. Cada paso os da lo necesario para el siguiente.

1. **Paso 1.** Decodificad en Base64: `Q0xBVkU6IFJFWUVT`
2. **Paso 2.** Con la clave que habéis obtenido, descifrad este **Vigenère**:
   ```
   CE NEDRFPE XZRYP WJ HCWURRQS
   ```
3. **Paso 3.** Calculad el **SHA-256** de la **palabra final, en minúsculas y sin salto de línea**. Marcad en el móvil sus **6 primeros caracteres**.

**+5 puntos extra** al **primer equipo** que enseñe al profesor/a la palabra final escrita en el papel.

Palabra final: ____________________  SHA-256 (6 primeros): ________
