# Conectar-maquina-con-Github-con-SSH-key
Pasos para conectar tu maquina con Github mediante una SSH key

# 🔐 Configuración de GitHub con SSH

Este proyecto usa autenticación mediante **SSH** para conectarse a GitHub.  
A continuación se muestran los pasos para configurar tu entorno y poder hacer `git push` sin tener que introducir usuario/contraseña.

---

## 📌 1. Generar una clave SSH en tu máquina
En la terminal, ejecuta:

```bash
ssh-keygen -t ed25519 -C "tu_email@ejemplo.com"
```
Pulsa Enter en todas las opciones (dejar ruta y passphrase por defecto).

Esto generará dos archivos en ~/.ssh/:

id_ed25519 → clave privada (¡NO la compartas nunca!).

id_ed25519.pub → clave pública (esta sí la usaremos en GitHub).

## 📌 2. Copiar tu clave pública
Muestra la clave con:

```bash
cat ~/.ssh/id_ed25519.pub
```
Copia todo el texto que aparece (empieza por ssh-ed25519).

## 📌 3. Añadir la clave a GitHub
1. Entra en GitHub → Settings → SSH and GPG keys

2. Pulsa New SSH key.

3. Ponle un nombre (ej: Mi portátil).

4. Pega la clave pública que copiaste en el paso anterior.

5. Guarda los cambios.

## 📌 4. Probar la conexión
Ejecuta:

```bash
ssh -T git@github.com
```

Deberías ver un mensaje similar a:

```bash
Hi <tu_usuario>! You've successfully authenticated, but GitHub does not provide shell access.
```

## 📌 5. Configurar el repositorio
Cambia la URL del remoto para usar SSH en lugar de HTTPS:

```bash
git remote set-url origin git@github.com:<tu_usuario>/<tu_repositorio>.git
```

Ejemplo:

```bash
git remote set-url origin git@github.com:Nacherpro02/factorial-java.git
```

## 📌 6. Subir cambios
Ahora ya puedes trabajar con Git sin usuario ni contraseña:

```bash
git add .
git commit -m "Mi primer commit con SSH"
git push -u origin main
```

## ✅ ¡Listo! Ya tienes tu repositorio configurado con SSH.
