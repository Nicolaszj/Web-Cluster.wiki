## 1. Información general del proyecto

**Asignatura:** Internet, Arquitectura y Protocolos  
**Proyecto:** PIBL-WS (Proxy Inverso + Balanceador de Carga + Telematics Web Server)  
**Repositorio:** `Nicolaszj/Web-Cluster`  
**Objetivo:** Implementar una arquitectura distribuida en C con sockets, soporte HTTP/1.1, concurrencia, balanceo Round Robin, caché en disco con TTL y servidor web TWS.

---

## 2. Integrantes y roles

> Ajustados con base en la documentación técnica y distribución por ramas/componentes.

- **Nicolás Zapata Jurado**
  - Liderazgo técnico de integración.
  - Desarrollo del **TWS** (parser HTTP, manejo de métodos, respuestas HTTP, logger TWS).
  - Consolidación de documentación técnica y pruebas finales.

- **Felipe Giraldo Neira**
  - Desarrollo del **núcleo del Proxy/Balanceador (PIBL core)**.
  - Implementación de forwarding hacia backends y estructura base del flujo proxy.
  - Soporte en validación funcional del flujo cliente → PIBL → TWS.

- **Abraham Elías Navarro Martínez**
  - Desarrollo del **módulo de caché persistente en disco** con TTL.
  - Reglas de cacheabilidad y control de estados HIT/MISS/EXPIRED.
  - Apoyo a pruebas de rendimiento funcional del PIBL con caché.

---

## 3. Arquitectura de la solución

La solución implementa un esquema:
`Cliente -> PIBL (Proxy + LB + Cache) -> TWS Backend(s)`

### 3.1 Componentes principales

- **PIBL**
  - Recepción de peticiones HTTP entrantes.
  - Selección de backend por **Round Robin**.
  - Caché en disco con TTL para respuestas cacheables.
  - Logger (consola + archivo).

- **TWS**
  - Servidor HTTP/1.1 concurrente.
  - Soporte de métodos `GET`, `HEAD`, `POST`.
  - Respuestas con códigos `200`, `400`, `404`.
  - Entrega de recursos desde `DocumentRoot`.
  - Logger (consola + archivo).

---

## 4. Diagramación técnica

## 4.1 Diagrama de arquitectura general (Imagen 1)

> Insertar aquí la **Imagen 1** (arquitectura general PIBL + TWS)

<img width="2091" height="816" alt="deployment" src="https://github.com/user-attachments/assets/6b5f1b08-ea5b-49d1-9813-32d11db0522b" />
**Descripción sugerida:**  
Este diagrama muestra la interacción de alto nivel entre cliente, PIBL y TWS, incluyendo parseo HTTP, decisión de caché, Round Robin, logger y flujo de respuesta.

---

## 4.2 Diagrama complementario / vista de componentes (Imagen 2)

> Insertar aquí la **Imagen 2** (vista complementaria de arquitectura o desglose por módulos)

<img width="1589" height="2236" alt="componentes" src="https://github.com/user-attachments/assets/5450d5bd-64c9-4665-853d-46e6143cb3bb" />

**Descripción sugerida:**  
Se detalla la organización interna de módulos por componente y su relación con la ejecución concurrente y construcción de respuestas HTTP.

---

## 4.3 Diagramas de secuencia de caché (Imagen 3)

> Insertar aquí la **Imagen 3** (secuencias HIT, MISS, EXPIRED con TTL)

<img width="1162" height="1659" alt="secuencia" src="https://github.com/user-attachments/assets/cb01d43f-c2d9-459e-b252-be72411a3818" />

**Descripción sugerida:**  
Se representan los tres escenarios del caché del PIBL:
1. **CACHE HIT:** respuesta servida desde disco sin contactar backend.  
2. **CACHE MISS:** consulta a backend y almacenamiento posterior.  
3. **CACHE EXPIRED:** invalidación por TTL y recarga desde backend.

---

## 4.4 Evidencia de lineamientos de entrega (Imagen 4)

> Insertar aquí la **Imagen 4** (captura del buzón/instrucciones del curso)

![Lineamientos de entrega](image4)

**Descripción sugerida:**  
Captura con los requisitos formales de entrega: documentación de diseño/implementación y video explicativo disponible para revisión docente.

---

## 5. Flujo operativo (resumen)

1. Cliente envía petición HTTP (`GET`, `HEAD`, `POST`) al PIBL.
2. PIBL parsea request y evalúa caché (si aplica).
3. Si hay HIT válido, retorna respuesta desde disco.
4. Si MISS/EXPIRED, selecciona backend por Round Robin.
5. TWS procesa request y responde con headers/cuerpo correctos.
6. PIBL relaya respuesta al cliente y cachea cuando corresponde.

---

## 6. Compilación y ejecución

> Ajustar comandos exactos a los definitivos del repositorio final.

### 6.1 PIBL
```bash
gcc -Wall -Wextra -pthread -o pibl main.c ...
./pibl config.txt
```

### 6.2 TWS
```bash
gcc -Wall -Wextra -pthread -o server server.c ...
./server <HTTP_PORT> <LOG_FILE> <DOCUMENT_ROOT>
```

---

## 7. Casos de prueba implementados

- Caso 1: HTML + una imagen.
- Caso 2: HTML + múltiples imágenes.
- Caso 3: un archivo ~1 MB.
- Caso 4: múltiples archivos con tamaño total ~1 MB.
- Validaciones HTTP:
  - Métodos `GET`, `HEAD`, `POST`.
  - Códigos `200`, `400`, `404`.
  - `HEAD` sin body.
  - `Content-Type` según extensión.
  - `Content-Length` correcto.

---

## 8. Evidencia de pruebas y resultados

> Incluir capturas, logs y comandos ejecutados para demostrar:
- Concurrencia.
- Balanceo Round Robin.
- Caché con TTL (HIT/MISS/EXPIRED).
- Correctitud de headers HTTP.
- Respuesta correcta de binarios y texto.

---

## 9. Video de sustentación

**Link del video (YouTube/Drive):**  
`[PEGAR_AQUÍ_URL_DEL_VIDEO]`

> Recomendación: mantener acceso “cualquiera con el enlace” y verificar reproducción sin permisos adicionales.

---

## 10. Conclusiones

- Se logró implementar una arquitectura cliente/servidor distribuida con sockets en C.
- Se integraron correctamente proxy inverso, balanceador, caché persistente y servidor web concurrente.
- Se cumplieron los requisitos funcionales de HTTP/1.1 y manejo de errores.
- Se validó el comportamiento con casos de prueba representativos del enunciado.

---

## 11. Referencias

- RFC 2616 (HTTP/1.1): https://datatracker.ietf.org/doc/rfc2616/
- Material de clase y guía oficial del proyecto.
- Documentación técnica interna del repositorio.
