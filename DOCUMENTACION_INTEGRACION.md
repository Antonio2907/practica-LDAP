# Integración de Apache con LDAP (OpenLDAP)

Práctica: Configuración de un servidor LDAP paso a paso
Autor: Antonio
Repositorio: https://github.com/Antonio2907/practica-LDAP

## 1. Entorno

La infraestructura se despliega con **Vagrant** y **VirtualBox**, usando la box `debian/bookworm64`. El Vagrantfile define tres máquinas; en esta práctica se utilizan `ldap` y `negocio`. La máquina `dns` queda definida pero sin usar, ya que las conexiones se realizan por IP.

| Elemento | Nombre | IP |
|---|---|---|
| Dominio base | antonio.test | - |
| Servidor DNS | dns.antonio.test | 192.168.57.5/24 |
| Servidor de negocio (Apache) | negocio.antonio.test | 192.168.57.7/24 |
| Servidor LDAP | ldap.antonio.test | 192.168.57.8/24 |

Validación del Vagrantfile:

![Validación del Vagrantfile](imgs/01-vagrantfile-validate.png)

## 2. Instalación y configuración base de OpenLDAP

En la máquina `ldap` se actualizan los repositorios y se instalan los paquetes `slapd` (servidor) y `ldap-utils` (herramientas cliente):

```bash
sudo apt update
sudo apt install -y slapd ldap-utils
sudo dpkg-reconfigure slapd
```

![apt update](imgs/02-apt-update.png)

![Instalación de slapd y ldap-utils](imgs/03-apt-install-slapd.png)

Parámetros usados en `dpkg-reconfigure slapd`:

| Pregunta | Respuesta |
|---|---|
| Omitir la configuración del servidor OpenLDAP | No |
| Nombre del dominio DNS | antonio.test |
| Nombre de la organización | Empresa S.A. |
| Contraseña del administrador | (definida en la práctica) |
| Eliminar la base de datos al purgar slapd | No |
| Mover la base de datos antigua | Sí |

El DN base resultante es `dc=antonio,dc=test`. Se verifica con una búsqueda local autenticada por `EXTERNAL`:

```bash
sudo ldapsearch -Q -LLL -Y EXTERNAL -H ldapi:/// -b "dc=antonio,dc=test"
```

![ldapsearch del árbol base](imgs/04-ldapsearch-base.png)

## 3. Estructura del árbol de directorio (DIT)

Los datos se registran en archivos LDIF dentro de `files/ldif/` y se cargan con `ldapadd`. El directorio de la máquina compartido por Vagrant está disponible en `/vagrant`.

```
dc=antonio,dc=test
├── ou=Usuarios
│   └── uid=jdoe
├── ou=Grupos
│   └── cn=webusers
└── cn=ldap-reader
```

| Archivo LDIF | Contenido |
|---|---|
| `unidades_organizativas.ldif` | Unidades organizativas `Usuarios` y `Grupos` |
| `grupos.ldif` | Grupo `posixGroup` `webusers` (gidNumber 2000, memberUid jdoe) |
| `usuarios.ldif` | Usuario `jdoe` (inetOrgPerson, posixAccount, shadowAccount) |
| `ldap-reader.ldif` | Cuenta de servicio `ldap-reader` para las consultas de Apache |

### 3.1. Unidades organizativas

```bash
ldapadd -x -D "cn=admin,dc=antonio,dc=test" -W -f /vagrant/files/ldif/unidades_organizativas.ldif
```

![Alta de las unidades organizativas](imgs/05-ldapadd-ous.png)

### 3.2. Grupo webusers

`memberUid` almacena el valor del atributo `uid` como texto, no un DN. Por eso el grupo puede cargarse antes de crear al usuario.

```bash
ldapadd -x -D "cn=admin,dc=antonio,dc=test" -W -f /vagrant/files/ldif/grupos.ldif
```

![Alta del grupo webusers](imgs/06-ldapadd-grupos.png)

### 3.3. Usuario jdoe

La contraseña no se guarda en claro: se genera un hash salado con `slappasswd` (esquema `{SSHA}`) y se incluye en el atributo `userPassword`.

```bash
sudo slappasswd
ldapadd -x -D "cn=admin,dc=antonio,dc=test" -W -f /vagrant/files/ldif/usuarios.ldif
```

![Generación del hash con slappasswd](imgs/07-slappasswd.png)

### 3.4. Comprobación del bind del usuario

Con `ldapwhoami` se comprueba que el usuario puede autenticarse (LDAP Bind) con su propia contraseña. Una contraseña incorrecta devuelve `ldap_bind: Invalid credentials (49)`.

```bash
ldapwhoami -x -D "uid=jdoe,ou=Usuarios,dc=antonio,dc=test" -W
```

![Alta de jdoe y ldapwhoami correcto](imgs/08-ldapadd-usuario-ldapwhoami.png)

![ldapwhoami con contraseña incorrecta](imgs/09-ldapwhoami-error.png)

## 4. Integración de Apache con LDAP

### 4.1. Cuenta de servicio ldap-reader

Apache no debe usar la cuenta administradora para buscar usuarios. Se crea la cuenta `cn=ldap-reader,dc=antonio,dc=test` (objectClass `organizationalRole` y `simpleSecurityObject`), cuya contraseña se almacena también como hash `{SSHA}`. Esta cuenta solo necesita **leer** `objectClass` y `uid` en `ou=Usuarios` y `memberUid` en `ou=Grupos`, y no tiene permisos de escritura.

Se comprueba que la cuenta puede buscar al usuario y leer el grupo:

```bash
ldapsearch -x -D "cn=ldap-reader,dc=antonio,dc=test" -W \
  -b "ou=Usuarios,dc=antonio,dc=test" \
  "(&(objectClass=inetOrgPerson)(uid=jdoe))" dn uid

ldapsearch -x -D "cn=ldap-reader,dc=antonio,dc=test" -W \
  -b "cn=webusers,ou=Grupos,dc=antonio,dc=test" \
  "(objectClass=posixGroup)" cn memberUid
```

![Búsquedas con ldap-reader](imgs/10-ldapsearch-ldap-reader.png)

> Se utilizan las ACL predeterminadas de Debian. Estas ACL no limitan la lectura exclusivamente a `ldap-reader`, por lo que no constituyen una configuración de mínimo privilegio válida para producción.

### 4.2. Recurso protegido en la máquina negocio

Tras instalar `apache2`, se crea el recurso a proteger:

```bash
sudo install -d /var/www/html/privado
echo 'Acceso validado mediante LDAP.' | sudo tee /var/www/html/privado/index.html
```

### 4.3. Configuración de Apache

Archivo `/etc/apache2/conf-available/ldap-auth.conf` (la contraseña de la cuenta de consulta se omite deliberadamente en este documento):

```apache
<Location "/privado">
    AuthType Basic
    AuthName "Acceso LDAP"
    AuthBasicProvider ldap
    AuthLDAPURL "ldap://192.168.57.8:389/ou=Usuarios,dc=antonio,dc=test?uid?sub?(objectClass=inetOrgPerson)"
    AuthLDAPBindDN "cn=ldap-reader,dc=antonio,dc=test"
    AuthLDAPBindPassword "<contraseña de ldap-reader>"
    AuthLDAPGroupAttribute memberUid
    AuthLDAPGroupAttributeIsDN off
    Require ldap-group cn=webusers,ou=Grupos,dc=antonio,dc=test
</Location>
```

Activación:

```bash
sudo chmod 600 /etc/apache2/conf-available/ldap-auth.conf
sudo a2enmod ldap authnz_ldap
sudo a2enconf ldap-auth
sudo apache2ctl configtest
sudo systemctl restart apache2
```

### 4.4. Explicación de las directivas

**URL LDAP (`AuthLDAPURL`)**

`ldap://192.168.57.8:389/ou=Usuarios,dc=antonio,dc=test?uid?sub?(objectClass=inetOrgPerson)`

| Parte | Significado |
|---|---|
| `ldap://192.168.57.8:389` | Servidor LDAP (IP de la máquina `ldap`) y puerto 389, sin cifrado |
| `ou=Usuarios,dc=antonio,dc=test` | Base de búsqueda: dónde se buscan los usuarios |
| `uid` | Atributo que se compara con el nombre de usuario introducido |
| `sub` | Alcance: se busca en toda la rama bajo la base |
| `(objectClass=inetOrgPerson)` | Filtro: solo se consideran entradas de ese tipo |

**Cuenta de consulta (`AuthLDAPBindDN` y `AuthLDAPBindPassword`)**

Apache se conecta con `ldap-reader` para localizar el DN del usuario que intenta acceder. Una vez localizado, Apache realiza un segundo bind con ese DN y la contraseña presentada por el usuario; así se valida la contraseña contra LDAP. Usar una cuenta de solo lectura evita exponer las credenciales del administrador en el servidor web.

**Autorización por grupo**

- `AuthLDAPGroupAttribute memberUid`: la pertenencia al grupo se comprueba con el atributo `memberUid`.
- `AuthLDAPGroupAttributeIsDN off`: `memberUid` contiene el nombre de usuario (por ejemplo `jdoe`), no un DN completo.
- `Require ldap-group cn=webusers,ou=Grupos,dc=antonio,dc=test`: solo pueden acceder los miembros de `webusers`. Un usuario LDAP válido que no pertenezca al grupo es rechazado.

## 5. Pruebas

### 5.1. Árbol completo del directorio

```bash
sudo ldapsearch -Q -LLL -Y EXTERNAL -H ldapi:/// -b "dc=antonio,dc=test"
```

El resultado contiene la raíz, las dos unidades organizativas, el grupo `webusers`, el usuario `jdoe` y la cuenta `ldap-reader`. Los atributos `userPassword` no aparecen en la salida.

![ldapsearch del árbol completo (1/2)](imgs/11-ldapsearch-arbol-1.png)

![ldapsearch del árbol completo (2/2)](imgs/12-ldapsearch-arbol-2.png)

### 5.2. Acceso HTTP a /privado/

Se instala `curl` en la máquina `negocio` y se prueba el acceso:

```bash
sudo apt install -y curl
curl -i -u jdoe http://192.168.57.7/privado/
```

![Instalación de curl](imgs/13-apt-install-curl.png)

| Caso | Resultado esperado | Resultado obtenido |
|---|---|---|
| `jdoe` con su contraseña | `HTTP/1.1 200 OK` y contenido del recurso | Correcto |
| `jdoe` con contraseña incorrecta | `HTTP/1.1 401 Unauthorized` | Correcto |

![Acceso autorizado (200) y rechazado (401)](imgs/14-curl-200-401.png)

## 6. Limitaciones de seguridad

Esta configuración es **solo para pruebas** y no debe usarse en producción:

- HTTP y LDAP se usan **sin TLS**: las credenciales viajan sin cifrar por la red (autenticación Basic). La protección de las comunicaciones (StartTLS/LDAPS y HTTPS) se aborda en otra práctica.
- `ldap-auth.conf` contiene la contraseña de consulta en texto claro. Por ello tiene permisos `600` y **no se sube al repositorio**.
- Se usan las ACL predeterminadas de Debian, que no limitan la lectura exclusivamente a `ldap-reader`.
- La autenticación se valida solo para el sitio web; no configura el inicio de sesión del sistema operativo.

## 7. Historial de trabajo en Git

Los cambios se han confirmado paso a paso:

| Commit | Descripción |
|---|---|
| `dadcd2d` | Añadido Vagrantfile con MV LDAP |
| `0230931` | Agregadas OUs y grupo posix webusers |
| `eb4480c` | Agregado usuario jdoe |
| `49acea3` | Cuenta de servicio ldap-reader |