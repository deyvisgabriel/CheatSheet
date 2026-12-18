# Guía de laboratorio — Sesión 08

## Arquitectura integral de protección de datos, DSPM y gobierno criptográfico

**Módulo XII:** Criptografía Aplicada y Gestión de Claves  
**Programa:** Maestría en Ciberseguridad y Defensa Cibernética · 1ra. Versión – 1ra. Edición  
**Docente:** Deyvis Gabriel  
**Entorno:** Kali Linux · Python 3 · Linux CLI  
**Duración sugerida:** 120 minutos (más discusión y defensa del caso).

---

## 1. ¿Qué vamos a construir?

La empresa ficticia **Atlas** tiene un ERP local, respaldos destinados a la nube, un servicio de IA que resume tickets y un proveedor de soporte. Existen datos personales, financieros y sensibles dispersos en distintos repositorios. La dirección requiere conocer qué información tiene, dónde está, quién debe acceder y cómo demostrar que se encuentra protegida.

Implementaremos una mini arquitectura local:

```mermaid
flowchart LR
    ERP[ERP y RRHH] --> DSPM[Inventario y evaluación DSPM]
    NUBE[Respaldo simulado] --> DSPM
    T[Soporte: tickets] --> DSPM
    DSPM --> R[Priorización y remediación]
    R --> C[Respaldo AES-256-GCM]
    K[Custodia simulada KEK] --> C
    T --> P[Pseudonimización y minimización]
    P --> IA[Prompt local simulado]
    C --> V[Recuperación e integridad]
    V --> E[Evidencias y gobierno]
    R --> E
    IA --> E
```

> **Importante:** todos los datos son sintéticos y todo se ejecuta en un directorio de laboratorio propio. No se necesita conectarse a una organización real, a servicios cloud ni a una API de IA. El ejercicio representa conceptos de DSPM, KMS y gobierno; no implementa productos empresariales completos.

### Resultados de aprendizaje

- Identificar y clasificar activos de información mediante un descubrimiento local.
- Evaluar exposición, probabilidad, impacto y riesgo.
- Aplicar permisos restrictivos y medir el cambio de postura.
- Pseudonimizar y minimizar información antes de su uso en IA.
- Crear una huella SHA-256 y detectar modificaciones de una copia.
- Cifrar un respaldo con AES-256-GCM y utilizar una DEK protegida por una KEK.
- Rotar la KEK sin volver a cifrar el contenido y validar la recuperación.
- Proponer gobierno, métricas y un roadmap hacia crypto-agility y PQC.

### Reglas para trabajar

1. Abrir una terminal de Kali Linux como usuario normal, no como root.
2. Ejecutar los bloques en el orden indicado; copiar el bloque completo.
3. Mantener la misma terminal y directorio durante toda la práctica.
4. Tomar capturas de los resultados identificados como **Evidencia**.
5. No utilizar datos personales reales ni mostrar material criptográfico secreto en capturas.

---

## 2. Preparación del ambiente (10 min)

### Paso 2.1 — Comprobar dependencias

Abrir una terminal y ejecutar:

```bash
bash
```

Los bloques siguientes usan sintaxis Bash. Verificar:

```bash
python3 --version
python3 -c 'import cryptography; print("cryptography:", cryptography.__version__)'
sha256sum --version | head -n 1
```

Si Python o el módulo cryptography no están disponibles, instalar mediante el gestor de paquetes de Kali:

```bash
sudo apt update
sudo apt install -y python3 python3-cryptography
```

Después repetir la verificación anterior. Si no hay conexión a los repositorios, solicitar al docente una VM con las dependencias instaladas. No es necesario instalar Vault, Docker ni servicios externos.

### Paso 2.2 — Crear un ambiente aislado y reproducible

```bash
umask 077
LAB="$(mktemp -d "$HOME/atlas-dspm-XXXXXXXX")"
cd "$LAB"
mkdir -p datos/{erp,rrhh,cloud,soporte,publico} scripts custodia evidencias resultados
chmod 700 custodia
printf 'Directorio del laboratorio: %s\n' "$PWD"
ls -ld datos scripts custodia evidencias resultados
```

**¿Qué estamos haciendo?** `mktemp` crea un directorio nuevo en nuestro propio equipo; `umask 077` restringe permisos sobre los archivos que creemos. La carpeta `custodia` representa, únicamente para la práctica, un almacén de claves. No es un KMS real ni proporciona separación efectiva entre administradores y custodios.

Si se cierra la terminal, entrar nuevamente al directorio que mostró el comando `printf` antes de continuar. Para reiniciar el laboratorio, repetir desde este paso; se creará otro entorno sin borrar el anterior.

---

## 3. Descubrimiento, clasificación y exposición (25 min)

### Paso 3.1 — Crear los conjuntos de datos ficticios de Atlas

```bash
cat > datos/erp/clientes.csv <<'EOF'
cliente_id,nombre,correo,documento
C001,Ana Ejemplo,ana@example.invalid,DOC-FICTICIO-001
C002,Luis Ejemplo,luis@example.invalid,DOC-FICTICIO-002
C003,Sofia Ejemplo,sofia@example.invalid,DOC-FICTICIO-003
EOF

cat > datos/rrhh/nomina.csv <<'EOF'
empleado_id,nombre,salario_bob,cuenta_bancaria
E001,Empleado Demo 1,8500,CUENTA-FICTICIA-001
E002,Empleado Demo 2,10500,CUENTA-FICTICIA-002
EOF

cat > datos/soporte/tickets.csv <<'EOF'
ticket_id,cliente_id,correo,categoria,detalle
T001,C001,ana@example.invalid,ACCESO,No puede ingresar al portal
T002,C002,luis@example.invalid,PAGO,Consulta sobre estado de factura
T003,C001,ana@example.invalid,PAGO,Solicita confirmacion de factura
EOF

cp datos/erp/clientes.csv datos/cloud/backup_clientes.csv
printf 'Atlas: horario de soporte de lunes a viernes.\n' > datos/publico/horarios.txt

# Simular una configuración incorrecta exclusivamente sobre el respaldo de prueba.
chmod 644 datos/cloud/backup_clientes.csv
find datos -type f -printf '%m %p\n' | sort
```

**Resultado esperado:** cinco archivos. El respaldo tiene modo `644`; los demás normalmente `600`.

**Interpretación:** `644` permite lectura a grupo y otros en el archivo, mientras que `600` se limita al propietario. Los directorios privados del laboratorio limitan la accesibilidad real; por eso el permiso del archivo es un **indicador de exposición potencial**, no evidencia de acceso por terceros ni de una fuga a internet.

### Paso 3.2 — Construir un scanner DSPM didáctico

El scanner recorre solo la carpeta `datos`, identifica categorías mediante encabezados CSV, revisa bits de permisos y registra un inventario con propietario, clasificación y riesgo. No imprime registros personales.

```bash
cat > scripts/dspm.py <<'PY'
import csv
import json
import stat
from pathlib import Path

ROOT = Path("datos")
owners = {
    "erp": "Finanzas / Clientes", "rrhh": "Recursos Humanos",
    "cloud": "TI / Respaldos", "soporte": "Atencion al cliente",
    "publico": "Comunicacion"
}
rows = []
for p in sorted(ROOT.rglob("*")):
    if not p.is_file() or p.is_symlink():
        continue
    area = p.relative_to(ROOT).parts[0]
    fields = set()
    if p.suffix == ".csv":
        with p.open(encoding="utf-8", newline="") as f:
            fields = set(csv.DictReader(f).fieldnames or [])
    if {"salario_bob", "cuenta_bancaria"} & fields:
        cls, impact = "FINANCIERO_RESTRINGIDO", 5
    elif {"correo", "documento", "nombre"} & fields:
        cls, impact = "PERSONAL_CONFIDENCIAL", 4
    elif area == "publico":
        cls, impact = "PUBLICO", 1
    else:
        cls, impact = "POR_REVISAR", 3

    mode = stat.S_IMODE(p.stat().st_mode)
    exposed = bool(mode & 0o077)
    restricted = cls != "PUBLICO"
    likelihood = 4 if restricted and exposed else (2 if restricted else 1)
    score = impact * likelihood
    level = "ALTO" if score >= 15 else ("MEDIO" if score >= 6 else "BAJO")
    rows.append({
        "activo": str(p), "propietario_propuesto": owners.get(area, "Pendiente"),
        "clasificacion": cls, "permisos": f"{mode:04o}",
        "exposicion_potencial": exposed and restricted,
        "impacto": impact, "probabilidad": likelihood,
        "riesgo": score, "nivel": level
    })

print(f"{'ACTIVO':44} {'CLASIFICACION':26} MODO P I R NIVEL")
for r in rows:
    print(f"{r['activo']:44} {r['clasificacion']:26} "
          f"{r['permisos']} {r['probabilidad']} {r['impacto']} {r['riesgo']:2} {r['nivel']}")
with Path("resultados/inventario_actual.json").open("w", encoding="utf-8") as f:
    json.dump(rows, f, indent=2, ensure_ascii=False)
print("\nTotal:", len(rows))
print("Exposiciones potenciales:", sum(r["exposicion_potencial"] for r in rows))
PY

python3 scripts/dspm.py | tee evidencias/dspm_antes.txt
cp resultados/inventario_actual.json resultados/inventario_antes.json
```

**Resultado esperado:** el inventario incluye cuatro conjuntos restringidos y uno público. El respaldo obtiene riesgo 16 (probabilidad 4 × impacto 4) y nivel ALTO; se identifica una exposición potencial.

**¿Cómo funciona?** Utilizamos reglas sencillas de clasificación, puntuaciones de impacto y probabilidad de 1 a 5 y el cálculo `P × I`. Los umbrales son decisiones del caso didáctico, no una escala prescrita por ISO o NIST. En una implementación real hacen falta técnicas adicionales de clasificación, ACL, identidades, contexto, retención, inventario cloud y validación con los dueños de datos.

**Evidencia 1:** capturar la salida del inventario inicial y explicar cuál es el activo prioritario y por qué.

### Paso 3.3 — Aplicar una remediación y verificar el cambio

```bash
chmod 600 datos/cloud/backup_clientes.csv
python3 scripts/dspm.py | tee evidencias/dspm_despues.txt
cp resultados/inventario_actual.json resultados/inventario_despues.json
stat -c '%a %n' datos/cloud/backup_clientes.csv
```

**Resultado esperado:** el respaldo pasa a modo `600`, riesgo 8 y nivel MEDIO. Las exposiciones potenciales detectadas pasan de 1 a 0.

**¿Qué cambió?** Disminuyó la probabilidad estimada de lectura por una identidad no autorizada; el impacto potencial del compromiso del dato sigue siendo el mismo. El riesgo no desaparece: administradores, aplicaciones autorizadas o equipos comprometidos podrían acceder al contenido.

**Evidencia 2:** captura posterior a la remediación.

**Pregunta de reflexión:** ¿por qué este ejercicio representa una parte de DSPM y no un DLP ni un CSPM? ¿Qué controles adicionales necesitaría Atlas para comprobar los permisos en una nube real?

---

## 4. Privacidad y protección de datos en IA (15 min)

### Paso 4.1 — Pseudonimizar los clientes y minimizar el prompt

Atlas quiere clasificar tickets con IA sin exponer nombres, correos ni identificadores originales. Utilizaremos HMAC-SHA-256 con una clave aleatoria propia del laboratorio para generar identificadores consistentes. Los campos de texto libre se excluyen porque podrían contener información sensible no detectada.

```bash
cat > scripts/privacidad.py <<'PY'
import csv
import hashlib
import hmac
import json
import secrets
from pathlib import Path

key_path = Path("custodia/clave_pseudonimos.bin")
if not key_path.exists():
    key_path.write_bytes(secrets.token_bytes(32))
key = key_path.read_bytes()

def pseudo(value):
    return hmac.new(key, value.encode(), hashlib.sha256).hexdigest()[:32]

with open("datos/soporte/tickets.csv", encoding="utf-8", newline="") as f:
    source = list(csv.DictReader(f))

clean = [{"cliente_token": pseudo(row["cliente_id"]),
          "categoria": row["categoria"]} for row in source]
with open("resultados/tickets_minimizados.json", "w", encoding="utf-8") as f:
    json.dump(clean, f, indent=2, ensure_ascii=False)

prompt = {
    "tarea": "Cuenta los tickets por categoria y resume las categorias mas frecuentes.",
    "registros": clean
}
Path("resultados/prompt_ia.json").write_text(
    json.dumps(prompt, indent=2, ensure_ascii=False), encoding="utf-8")

assert clean[0]["cliente_token"] == clean[2]["cliente_token"]
assert all(set(r) == {"cliente_token", "categoria"} for r in clean)
assert all(row["correo"] not in json.dumps(prompt) for row in source)
print("Registros procesados:", len(clean))
print("Minimizacion y consistencia de pseudonimos: OK")
PY

python3 scripts/privacidad.py
cat resultados/prompt_ia.json
```

**Resultado esperado:** tres registros con tokens y categorías. Los tickets 1 y 3 tienen el mismo token, aunque no aparece el identificador original. Los valores de los tokens serán diferentes entre laboratorios.

**¿Por qué HMAC en vez de un hash simple del identificador?** Un identificador predecible podría probarse por diccionario si usamos un hash sin clave. HMAC incorpora una clave secreta. Los pseudónimos siguen siendo vinculables y, bajo ciertas condiciones, reidentificables: esto **no equivale a anonimización**.

### Paso 4.2 — Simular la respuesta analítica de IA localmente

```bash
python3 - <<'PY'
import json
from collections import Counter

with open("resultados/prompt_ia.json", encoding="utf-8") as f:
    prompt = json.load(f)
counts = Counter(r["categoria"] for r in prompt["registros"])
print("Resultado simulado del servicio analitico:")
for name, total in counts.most_common():
    print(name, total)
PY
```

**Resultado esperado:** PAGO 2, ACCESO 1.

Este paso simula la utilidad que tendría el prompt para un servicio analítico, sin invocar un LLM real ni enviar información por internet. Para una simple agregación ni siquiera hace falta enviar tokens; podrían eliminarse también. Los tokens serían útiles si el objetivo requiriera correlacionar tickets de un mismo cliente.

**Evidencia 3:** captura del prompt minimizado y del resultado de análisis.

**Pregunta de reflexión:** ¿por qué TLS no resuelve por sí solo la exposición de datos a un proveedor de IA? ¿Cuándo utilizarías federated learning, MPC, privacidad diferencial o procesamiento en TEE en lugar de esta técnica?

---

## 5. Integridad con SHA-256 (10 min)

### Paso 5.1 — Crear una huella de referencia

```bash
sha256sum datos/cloud/backup_clientes.csv | tee evidencias/backup_original.sha256
sha256sum -c evidencias/backup_original.sha256
```

**Resultado esperado:** `datos/cloud/backup_clientes.csv: OK`.

### Paso 5.2 — Demostrar la detección de un cambio sobre una copia

```bash
cp datos/cloud/backup_clientes.csv resultados/copia_integridad.csv
sha256sum resultados/copia_integridad.csv > evidencias/copia_integridad.sha256

printf '\nREGISTRO-FICTICIO-MODIFICADO\n' >> resultados/copia_integridad.csv

if sha256sum -c evidencias/copia_integridad.sha256; then
    echo "ERROR: se esperaba una diferencia"
else
    echo "CONTROL OK: modificacion detectada"
fi
```

**Resultado esperado:** se muestra un fallo de verificación y el mensaje de detección. Es intencional. El respaldo original permanece intacto.

**¿Qué estamos haciendo?** SHA-256 genera una huella de los bytes del archivo. Una diferencia permite detectar que no coincide con la referencia confiable. No cifra el contenido y, si un tercero puede modificar tanto el archivo como la huella, no basta para demostrar autenticidad. En producción se debe proteger la referencia mediante firma, MAC o almacenamiento de auditoría con controles adecuados.

**Evidencia 4:** capturar la verificación inicial y el fallo de la copia alterada.

---

## 6. Cifrado por envoltura y recuperación (30 min)

### Paso 6.1 — Entender DEK, KEK y KMS

- **DEK (Data Encryption Key):** clave aleatoria de 256 bits que cifrará el respaldo con AES-256-GCM.
- **KEK (Key Encryption Key):** clave aleatoria de 256 bits que protegerá la DEK.
- **KMS/HSM:** en producción generaría o custodiaría la KEK y aplicaría permisos, auditoría y políticas; aquí se simula con archivos de acceso restringido.
- **Nonce:** valor de 96 bits generado para cada operación GCM. No es secreto, pero nunca debe reutilizarse con una misma clave.
- **Etiqueta de autenticación:** AES-GCM verifica la integridad y autenticidad criptográfica del ciphertext antes de entregar el contenido descifrado.

No se escribirán DEK ni KEK en pantalla. La DEK queda almacenada únicamente de manera cifrada dentro de la envoltura.

### Paso 6.2 — Crear el programa de cifrado y rotación

```bash
cat > scripts/envoltura.py <<'PY'
import base64
import hashlib
import json
import os
import sys
from datetime import datetime, timezone
from pathlib import Path
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.exceptions import InvalidTag

CUSTODY = Path("custodia")
PACKAGE = Path("resultados/backup.envelope.json")
PLAIN = Path("datos/cloud/backup_clientes.csv")
AUDIT = Path("evidencias/auditoria_claves.jsonl")
DATA_AAD = b"atlas:backup-clientes:v1"

def b64(x):
    return base64.b64encode(x).decode("ascii")

def raw(x):
    return base64.b64decode(x, validate=True)

def log(event, key_id):
    record = {"fecha_utc": datetime.now(timezone.utc).isoformat(),
              "evento": event, "clave": key_id, "activo": "backup_clientes"}
    with AUDIT.open("a", encoding="utf-8") as f:
        f.write(json.dumps(record) + "\n")

def generate_kek(key_id):
    p = CUSTODY / (key_id + ".bin")
    key = AESGCM.generate_key(bit_length=256)
    with p.open("xb") as f:
        f.write(key)
    log("generacion_KEK", key_id)
    return key

def load_kek(key_id):
    if key_id not in {"kek_v1", "kek_v2"}:
        raise ValueError("Identificador de clave no permitido")
    return (CUSTODY / (key_id + ".bin")).read_bytes()

def wrap(dek, kek, key_id):
    nonce = os.urandom(12)
    aad = b"atlas:dek:" + key_id.encode()
    return {"key_id": key_id, "wrap_nonce": b64(nonce),
            "wrapped_dek": b64(AESGCM(kek).encrypt(nonce, dek, aad))}

def unwrap(package):
    key_id = package["key_id"]
    aad = b"atlas:dek:" + key_id.encode()
    return AESGCM(load_kek(key_id)).decrypt(
        raw(package["wrap_nonce"]), raw(package["wrapped_dek"]), aad)

def read_package(path=PACKAGE):
    return json.loads(path.read_text(encoding="utf-8"))

def save_package(package):
    temp = PACKAGE.with_suffix(".tmp")
    temp.write_text(json.dumps(package, indent=2), encoding="utf-8")
    temp.replace(PACKAGE)

def recover(package):
    dek = unwrap(package)
    return AESGCM(dek).decrypt(raw(package["data_nonce"]),
                               raw(package["ciphertext"]), DATA_AAD)

action = sys.argv[1] if len(sys.argv) > 1 else ""
if action == "cifrar":
    if PACKAGE.exists():
        sys.exit("Ya existe una envoltura. Continuar con recuperar.")
    key_id = "kek_v1"
    kek = generate_kek(key_id)
    dek = AESGCM.generate_key(bit_length=256)
    nonce = os.urandom(12)
    ciphertext = AESGCM(dek).encrypt(nonce, PLAIN.read_bytes(), DATA_AAD)
    package = {"algoritmo": "AES-256-GCM", "data_nonce": b64(nonce),
               "ciphertext": b64(ciphertext), **wrap(dek, kek, key_id)}
    save_package(package)
    log("cifrado_y_envoltura", key_id)
    print("Respaldo cifrado; DEK protegida por", key_id)

elif action == "recuperar":
    p = read_package()
    recovered = recover(p)
    Path("resultados/backup_recuperado.csv").write_bytes(recovered)
    log("recuperacion_autenticada", p["key_id"])
    print("Recuperacion OK; SHA-256:", hashlib.sha256(recovered).hexdigest())

elif action == "alterar":
    p = read_package()
    modified = bytearray(raw(p["ciphertext"]))
    modified[0] ^= 1
    p["ciphertext"] = b64(modified)
    Path("resultados/backup_alterado.json").write_text(json.dumps(p))
    try:
        recover(p)
    except InvalidTag:
        log("rechazo_integridad_GCM", p["key_id"])
        print("CONTROL OK: GCM rechazo el ciphertext alterado")
    else:
        sys.exit("ERROR: la alteracion debio ser rechazada")

elif action == "rotar":
    p = read_package()
    if p["key_id"] != "kek_v1":
        sys.exit("La envoltura ya fue rotada o tiene otra version.")
    recover(p)  # Verificar integridad antes de cambiar la envoltura.
    before = hashlib.sha256(raw(p["ciphertext"])).hexdigest()
    dek = unwrap(p)
    new_kek = generate_kek("kek_v2")
    p.update(wrap(dek, new_kek, "kek_v2"))
    recover(p)  # Verificar nueva envoltura antes de guardarla.
    after = hashlib.sha256(raw(p["ciphertext"])).hexdigest()
    assert before == after
    save_package(p)
    log("rotacion_KEK_reenvoltura", "kek_v2")
    print("Nueva KEK:", p["key_id"])
    print("SHA-256 del ciphertext antes:  ", before)
    print("SHA-256 del ciphertext despues:", after)
    print("Contenido cifrado sin cambios; DEK reenvuelta")
else:
    sys.exit("Usar: cifrar | recuperar | alterar | rotar")
PY
```

### Paso 6.3 — Cifrar el respaldo y revisar los metadatos

```bash
python3 scripts/envoltura.py cifrar
ls -l resultados/backup.envelope.json custodia/kek_v1.bin

python3 - <<'PY'
import json
from pathlib import Path
p = json.loads(Path("resultados/backup.envelope.json").read_text())
print("Algoritmo:", p["algoritmo"])
print("Version de KEK:", p["key_id"])
print("Campos de envoltura:", ", ".join(p.keys()))
print("DEK en claro almacenada en la envoltura:", "dek" in p)
PY
```

**Resultado esperado:** la envoltura contiene los nonces, ciphertext, identificador de KEK y DEK cifrada. El campo `dek` en claro no existe. Base64 es únicamente una representación para almacenar bytes en JSON, no cifrado.

### Paso 6.4 — Recuperar y verificar el respaldo

```bash
python3 scripts/envoltura.py recuperar
sha256sum datos/cloud/backup_clientes.csv resultados/backup_recuperado.csv
cmp -s datos/cloud/backup_clientes.csv resultados/backup_recuperado.csv && echo "CONTROL OK: archivos identicos"
```

**Resultado esperado:** ambas huellas coinciden y `cmp` confirma igualdad byte a byte.

**Evidencia 5:** captura de los metadatos, las huellas iguales y el mensaje de recuperación. No mostrar los archivos de custodia.

### Paso 6.5 — Validar cifrado autenticado

```bash
python3 scripts/envoltura.py alterar
```

**Resultado esperado:** `CONTROL OK: GCM rechazo el ciphertext alterado`. Se modificó solo una copia del paquete y no se sobrescribió la envoltura válida.

**Evidencia 6:** captura del rechazo de integridad.

### Paso 6.6 — Rotar la KEK y conservar el ciphertext del dato

```bash
python3 scripts/envoltura.py rotar
python3 scripts/envoltura.py recuperar
cmp -s datos/cloud/backup_clientes.csv resultados/backup_recuperado.csv && echo "CONTROL OK: recuperacion posterior a rotacion"
cat evidencias/auditoria_claves.jsonl
```

**Resultado esperado:** la KEK pasa de `kek_v1` a `kek_v2`, las dos huellas del ciphertext son iguales y el respaldo vuelve a recuperarse correctamente. Se registra la generación, recuperación, rechazo y rotación.

**Interpretación:** reenvolver la misma DEK evita cifrar todo el respaldo otra vez. Si se sospecha que la DEK fue comprometida, sí corresponde evaluar el recifrado de los datos con una nueva DEK. La KEK v1 se conserva durante el ejercicio; en producción la retirada depende de otras envolturas, la retención y la recuperación. La rotación no elimina exposiciones históricas.

**Evidencia 7:** captura de la rotación, recuperación posterior y auditoría.

---

## 7. Gobierno, métricas y decisiones de arquitectura (20 min)

### Paso 7.1 — Generar una comparación antes/después

```bash
python3 - <<'PY' | tee evidencias/metricas.txt
import json
from pathlib import Path

before = json.loads(Path("resultados/inventario_antes.json").read_text())
after = json.loads(Path("resultados/inventario_despues.json").read_text())
def metrics(rows):
    restricted = [r for r in rows if r["clasificacion"] != "PUBLICO"]
    return {
        "activos_inventariados": len(rows),
        "activos_clasificados": sum(r["clasificacion"] != "POR_REVISAR" for r in rows),
        "activos_restringidos": len(restricted),
        "exposiciones_potenciales": sum(r["exposicion_potencial"] for r in restricted),
        "riesgos_altos": sum(r["nivel"] == "ALTO" for r in rows)
    }
a, b = metrics(before), metrics(after)
for name in a:
    print(f"{name:30}: {a[name]} -> {b[name]}")
print("Cobertura de clasificacion: {:.0%}".format(b["activos_clasificados"]/b["activos_inventariados"]))
print("Respaldo seleccionado protegido con envoltura:", Path("resultados/backup.envelope.json").exists())
print("NOTA: el original y las copias de recuperacion permanecen en claro, con permisos limitados.")
PY
```

**Resultados esperados:**

| Indicador | Inicial | Posterior |
|---|---:|---:|
| Activos inventariados | 5 | 5 |
| Activos clasificados | 5 | 5 |
| Activos restringidos | 4 | 4 |
| Exposiciones potenciales de permisos | 1 | 0 |
| Riesgos altos registrados | 1 | 0 |

El 100 % de cobertura se refiere **únicamente al directorio de cinco activos de origen**. La existencia de una envoltura se valida criptográficamente en la etapa anterior, pero el respaldo original y las copias de trabajo siguen en texto claro. No debe reportarse 100 % de cifrado, ni remediación completa de toda la arquitectura. En producción deben inventariarse también las copias, aplicar retención y eliminar las que ya no sean necesarias mediante el procedimiento aprobado.

**Evidencia 8:** captura de las métricas.

### Paso 7.2 — Definir responsabilidades

Completar o ajustar esta matriz para Atlas:

| Actividad | Responsable propuesto | Evidencia esperada |
|---|---|---|
| Inventariar y clasificar datos | Propietario del dato con TI | Inventario validado |
| Evaluar riesgos y establecer política | Seguridad de la información | Matriz de riesgo y política aprobada |
| Corregir permisos y operar respaldos | TI / Cloud | Registro de cambios y permisos |
| Custodiar claves y operar rotación | Custodio KMS o HSM | Registro de versión y rotación |
| Revisar uso de datos por IA | Privacidad y propietario del dato | Evaluación y autorización |
| Verificar ejecución y cumplimiento | Auditoría | Informe de revisión independiente |

Responder: ¿qué conflicto existiría si un único administrador pudiera modificar el respaldo, la KEK y todos los registros de auditoría? ¿Cómo separarías las funciones y accesos en un KMS real?

### Paso 7.3 — Proponer cobertura de los tres estados del dato

| Estado | Implementado o demostrado | Propuesta para producción |
|---|---|---|
| Reposo | Permisos y copia AES-GCM | Cifrado de BD, volúmenes y backups, KMS/HSM |
| Tránsito | No se implementa comunicación externa | TLS autenticado, control de API, identidad de servicio |
| Uso | Pseudonimización y minimización | RBAC, control de prompts y evaluación PET/TEE según riesgo |

### Paso 7.4 — Crypto-agility y hoja de ruta PQC

Sin instalar algoritmos nuevos, construir el roadmap para el caso Atlas:

1. Inventariar criptografía de aplicaciones, certificados, TLS, VPN, respaldo y firmas.
2. Identificar RSA/ECC y clasificar información que debe permanecer confidencial a largo plazo.
3. Evaluar pilotos con ML-KEM (establecimiento de secretos), ML-DSA y SLH-DSA (firmas).
4. Probar interoperabilidad, rendimiento, certificados y compatibilidad con proveedores.
5. Definir responsables, plazos, métricas y excepciones aprobadas.

**Discusión:** ¿por qué tener un respaldo con AES-256 no significa que todo Atlas esté preparado para computación cuántica? La arquitectura puede seguir dependiendo de mecanismos de intercambio y firma de clave pública, además de sus proveedores y ciclos de vida.

### Paso 7.5 — Relacionar con marcos de control

Relacionar el trabajo con estas referencias utilizadas en la clase. Constituyen orientación; la actividad no certifica cumplimiento.

| Marco | Evidencia o actividad del laboratorio |
|---|---|
| NIST CSF 2.0 — Govern / Identify | Roles, inventario y riesgos |
| NIST CSF 2.0 — Protect | Permisos, privacidad y cifrado |
| NIST CSF 2.0 — Detect | Inventario de exposición y verificaciones de integridad |
| NIST CSF 2.0 — Respond / Recover | Propuesta de manejo de hallazgos y recuperación verificada |
| NIST SP 800-57 | Custodia, uso, rotación y planificación de retiro de claves |
| ISO/IEC 27001 | Riesgos, responsabilidades, controles y evidencias |
| FIPS 203–205 | Inventario y roadmap de migración PQC |

---

## 8. Cierre técnico y entrega

### Paso 8.1 — Revisar qué se produjo

```bash
find evidencias resultados -maxdepth 1 -type f -printf '%p\n' | sort
```

Para entregar, preparar un paquete que excluya material de custodia, archivos en claro y copias recuperadas. Incluir solo inventarios sin registros, estadísticas y registros de control de este laboratorio ficticio:

```bash
mkdir -p entrega
cp evidencias/dspm_antes.txt evidencias/dspm_despues.txt evidencias/metricas.txt evidencias/auditoria_claves.jsonl entrega/
cp resultados/inventario_antes.json resultados/inventario_despues.json entrega/
tar -czf evidencias_atlas.tar.gz entrega/
tar -tzf evidencias_atlas.tar.gz
```

**No entregar** la carpeta `custodia`, los archivos de datos, las copias recuperadas ni la envoltura cifrada. Verificar que las capturas tampoco revelen claves.

### Entregables para Moodle

Presentar un informe PDF con nombre del estudiante, fecha, capturas numeradas, explicación breve y conclusiones. Adjuntar opcionalmente el paquete generado con registros no sensibles.

1. Evidencia del descubrimiento y clasificación.
2. Evidencia antes/después de la remediación de permisos.
3. Evidencia del prompt minimizado y utilidad analítica.
4. Evidencia de verificación SHA-256 y detección de modificación.
5. Evidencia de cifrado y recuperación con comparación de huellas.
6. Evidencia del rechazo de modificación mediante AES-GCM.
7. Evidencia de rotación de KEK y recuperación posterior.
8. Evidencia de métricas de postura antes/después.
9. Matriz de responsabilidades, arquitectura propuesta y breve roadmap PQC.
10. Conclusión individual de qué riesgos se redujeron, cuáles permanecen y qué controles adicionales priorizaría Atlas.

### Preguntas para la defensa

- ¿Qué diferencias existen entre clasificar, cifrar y pseudonimizar?
- ¿Qué control redujo probabilidad y cuál protege la confidencialidad?
- ¿Por qué SHA-256 no es un algoritmo de cifrado?
- ¿Qué diferencia existe entre rotar la KEK y rotar la DEK?
- ¿Qué puede ocurrir si el servidor de aplicación accede tanto al dato como a todas las claves?
- ¿Cómo comprobarías que las exposiciones no reaparecen?
- ¿Qué controles faltan para convertir el ejercicio en una arquitectura multi-cloud real?

### Criterio de cierre

El objetivo no es simplemente ejecutar comandos. El estudiante debe explicar cómo cada control se relaciona con el riesgo del dato, el responsable de la operación y la evidencia necesaria para demostrar su efectividad.

### Referencias de la clase

- NIST CSF 2.0: https://www.nist.gov/cyberframework
- NIST SP 800-57 Part 1: https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final
- NIST Post-Quantum Cryptography: https://www.nist.gov/pqc
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- OpenFHE: https://openfhe.org/
