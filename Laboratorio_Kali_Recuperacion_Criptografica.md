# Laboratorio en Kali · El HSM cayó: recuperen el cierre financiero

**Módulo 10 · Sesión 2 · Gestión de claves**  
**Duración:** 55–60 minutos. **Equipos:** 3 personas.

## Misión · 5 min

Son las 18:00. El sitio principal quedará fuera de servicio y Finanzas necesita recuperar el cierre del día. Tienen una última ventana para preparar la restauración en el sitio alterno. Auditoría pide dos pruebas: que el respaldo cifrado permanezca idéntico tras rotar la protección de su DEK y que el archivo restaurado coincida con el original.

- **Operaciones** ejecuta el respaldo y la restauración.
- **Custodia** gestiona las claves del sitio principal y del alterno.
- **Auditoría** registra los resultados y verifica las huellas SHA-256.

Antes de empezar, escriban su predicción: **¿rotar la KEK obliga a volver a cifrar el respaldo?**

## 1. Crear el respaldo cifrado · 15 min

Usen Bash en Kali y mantengan la misma terminal para conservar las funciones definidas durante la práctica. Requisitos: OpenSSL y Python 3 con el paquete `python3-cryptography`. Toda la práctica se realiza localmente con datos ficticios.

```bash
openssl version
python3 -c 'from cryptography.hazmat.primitives.ciphers.aead import AESGCM; print("AES-GCM disponible")'

umask 077
directorio_lab=$(mktemp -d)
cd "$directorio_lab" || exit 1

printf 'cuenta,saldo_bob\nCAJA-01,17500\nCAJA-02,8200\n' > cierre.csv
sha256sum cierre.csv > original.sha256
openssl rand -out dek.bin 32

python3 - <<'PY'
from os import urandom
from pathlib import Path
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

nonce = urandom(12)
dek = Path("dek.bin").read_bytes()
datos = Path("cierre.csv").read_bytes()
Path("backup.bin").write_bytes(nonce + AESGCM(dek).encrypt(nonce, datos, None))
PY

sha256sum backup.bin > backup.sha256
```

La DEK cifra el archivo con AES-256-GCM. Ahora Custodia genera dos pares RSA. En cada sitio, la clave pública protege la DEK y la privada permite recuperarla.

```bash
for sitio in principal alterno; do
  openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 \
    -out "$sitio.priv.pem" 2>/dev/null
  openssl pkey -in "$sitio.priv.pem" -pubout -out "$sitio.pub.pem"
done

proteger_dek() {
  openssl pkeyutl -encrypt -pubin -inkey "$1.pub.pem" \
    -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256 \
    -in "$2" -out "$3"
}

recuperar_dek() {
  openssl pkeyutl -decrypt -inkey "$1.priv.pem" \
    -pkeyopt rsa_padding_mode:oaep -pkeyopt rsa_oaep_md:sha256 \
    -in "$2" -out "$3"
}

proteger_dek principal dek.bin dek.principal && rm -- dek.bin
rm -- cierre.csv
```

**Pausa.** Si el operador recibe el respaldo, la DEK protegida y la clave pública principal, ¿qué le falta para recuperar los datos?

## 2. Rotar la protección de la DEK y simular la caída · 15 min

Aprovechen la última ventana de acceso al sitio principal para recuperar la DEK y protegerla con la clave pública alterna.

```bash
recuperar_dek principal dek.principal dek.temporal &&
  proteger_dek alterno dek.temporal dek.alterno &&
  rm -- dek.temporal &&
  sha256sum -c backup.sha256
```

Resultado esperado: `backup.bin: OK`. Cuando lo validen, el docente anuncia la caída del sitio principal.

```bash
mkdir sitio-principal-fuera-de-linea
mv principal.priv.pem sitio-principal-fuera-de-linea/

# Fallo esperado: el sobre fue creado con la clave pública principal.
if recuperar_dek alterno dek.principal intento.bin; then
  printf 'Resultado inesperado: revisar las claves usadas.\n'
else
  printf 'Fallo esperado: la clave alterna no abre el sobre principal.\n'
fi
rm -f -- intento.bin

# Restauración con el sobre creado para el sitio alterno.
recuperar_dek alterno dek.alterno dek.recuperada
```

**Pausa.** Si el sitio principal hubiera caído antes de crear `dek.alterno`, ¿qué capacidad de recuperación tendrían que haber preparado de antemano?

## 3. Recuperar el cierre y entregar evidencias · 15 min

```bash
python3 - <<'PY'
from pathlib import Path
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

backup = Path("backup.bin").read_bytes()
dek = Path("dek.recuperada").read_bytes()
datos = AESGCM(dek).decrypt(backup[:12], backup[12:], None)
Path("cierre.csv").write_bytes(datos)
PY

sha256sum -c original.sha256
sha256sum -c backup.sha256
rm -- dek.recuperada
```

| Evidencia | Resultado esperado |
| --- | --- |
| Intento de abrir el sobre principal con la clave alterna | Fallo controlado |
| Huella del archivo restaurado | `cierre.csv: OK` |
| Huella del respaldo después de rotar la protección de la DEK | `backup.bin: OK` |

## Cierre y reto extra · 5–10 min

- **Discusión.** ¿Qué se rotó y qué permitió mantener intacto el respaldo?
- **Reto extra.** Alguien copió el respaldo, el sobre anterior y la clave privada principal. ¿Cambiar la KEK protege esa copia? ¿Qué harían con los datos que la empresa todavía controla?

**Notas para el docente.** El respaldo se mantiene intacto porque la práctica vuelve a proteger la misma DEK. Si se comprometen la clave privada principal y el sobre anterior, hay que tratar la copia como potencialmente expuesta y considerar volver a cifrar con una DEK nueva los datos que la empresa aún controla. Si el sitio cae antes de preparar el sobre alterno, recuperar el respaldo exige que exista otra vía para recuperar la clave principal o la DEK, como un HSM replicado con las claves correspondientes.

Los archivos PEM representan la custodia de claves y mover un archivo representa la caída del sitio. Los roles se simulan dentro del equipo. En producción, un KMS o HSM puede custodiar las claves y controlar y auditar su uso. Los archivos temporales con la DEK se usan aquí para hacer visible el flujo del laboratorio.
