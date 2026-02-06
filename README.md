# 📝 Resumen de Ejecución — Examen Final ASIR

**Alumno:** Anthony Damián Córdova Cacay
**Constelación:** Aquila
**Dominios configurados:**

* `aquila.ies`
* `aquila-bis.ies` *(modificado de `_` a `-` por compatibilidad con la RFC de nombres DNS)*

---

## 🟢 PARTE 3: DNS — Bind9

### 🎯 Objetivo

Configurar correctamente:

* Resolución **directa** (varios dominios / subdominios con IPs distintas)
* Resolución **inversa** (PTR)

---

### 🔧 Configuración realizada

#### 1️⃣ Declaración de zonas (named.conf.local)

Se han definido **zonas maestras** para:

* `aquila.ies`
* `aquila-bis.ies`
* Zona inversa `102.16.172.in-addr.arpa`

Esto permite al servidor DNS responder tanto a consultas **nombre → IP** como **IP → nombre**.

---

#### 2️⃣ Resolución directa (A)

En los archivos de zona se han creado los siguientes registros, siguiendo exactamente el enunciado:

| Host | Dominio    | IP asignada  |
| ---- | ---------- | ------------ |
| www  | aquila.ies | 172.16.102.5 |
| ftp  | aquila.ies | 172.16.102.6 |
| asir | aquila.ies | 172.16.102.7 |

Cada servicio apunta a una IP distinta, demostrando **multihosting DNS**.

---

#### 3️⃣ Resolución inversa (PTR)

En la zona inversa se han configurado los registros PTR correspondientes:

| IP           | Respuesta PTR                           |
| ------------ | --------------------------------------- |
| 172.16.102.5 | [www.aquila.ies](http://www.aquila.ies) |
| 172.16.102.6 | ftp.aquila.ies                          |
| 172.16.102.7 | asir.aquila.ies                         |

Esto permite validar correctamente el servidor desde herramientas como `dig`.

---

### 🔎 Comprobaciones (mostrar al profesor)

#### A️⃣ Resolución directa

Ejecutar en terminal:

```bash
nslookup www.aquila.ies   # → 172.16.102.5
nslookup ftp.aquila.ies   # → 172.16.102.6
nslookup asir.aquila.ies  # → 172.16.102.7
```

---

#### B️⃣ Resolución inversa

```bash
dig -x 172.16.102.5 +short  # www.aquila.ies.
dig -x 172.16.102.6 +short  # ftp.aquila.ies.
dig -x 172.16.102.7 +short  # asir.aquila.ies.
```

✅ Si estas respuestas aparecen correctamente, la **Parte 3 obtiene la puntuación máxima**.

---

## 🟠 PARTE 4: SERVIDOR WEB — Apache

### 🎯 Objetivo

Implementar:

* Hosting HTTP y HTTPS
* Estructura de directorios sin `index.html`
* Redirección automática de dominio secundario

---

### 🔧 Configuración realizada

#### A️⃣ Estructura y archivos

Se han creado los siguientes directorios y archivos:

```
/var/www/aquila/
├── inicio.html   (root)
├── dir1/
│   └── d1.html
└── dir2/
    └── d2.html
```

📌 **Importante:**

* No se utiliza `index.html`, cumpliendo el enunciado.
* Se configura Apache con:

```
DirectoryIndex inicio.html d1.html d2.html
```

para que cargue automáticamente el archivo correcto en cada directorio.

---

#### B️⃣ Seguridad HTTPS (SSL)

* Certificado **autofirmado** generado para `CN=aquila.ies`
* VirtualHost configurado en el puerto **443**
* `SSLEngine on` habilitado correctamente

---

#### C️⃣ Redirección de dominio secundario

* VirtualHost independiente para `aquila-bis.ies`
* Implementada la directiva:

```
Redirect / https://www.aquila.ies/
```

Esto fuerza que cualquier acceso al dominio secundario redirija al dominio principal seguro.

---

### 🔎 Comprobaciones (mostrar en navegador)

#### 1️⃣ Navegación HTTP por directorios

* `http://www.aquila.ies`
  👉 Muestra: *"Estoy en el directorio root..."*

* `http://www.aquila.ies/dir1/`
  👉 Muestra: *"Estoy en dir1"*

* `http://www.aquila.ies/dir2/`
  👉 Muestra: *"Estoy en dir2"*

---

#### 2️⃣ Verificación HTTPS

* Acceder a: `https://www.aquila.ies`
* Resultado:

  * Sitio carga correctamente
  * Aparece el candado (con advertencia por certificado autofirmado)
  * Certificado muestra **Issued To: aquila.ies**

---

#### 3️⃣ Redirección del dominio secundario

* Acceder a: `http://www.aquila-bis.ies`
* Resultado:

  * El navegador redirige automáticamente a:

```
https://www.aquila.ies
```

* Se muestra el sitio seguro correctamente

---

## ✅ Conclusión

Las partes **DNS (Bind9)** y **Servidor Web (Apache)** cumplen completamente el enunciado:

* Resolución directa e inversa funcional
* Hosting web estructurado
* HTTPS operativo
* Redirección correcta entre dominios

📌 **Estado:** Práctica funcional y verificable — lista para evaluación.
