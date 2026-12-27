# THE EYES

Herramienta en Python para Termux (Android).

## Requisitos

- Termux instalado desde F-Droid
- Conexión a internet

## Instalación

Abre Termux y ejecuta los comandos uno por uno:

```bash
pkg update
pkg install git python
git clone https://github.com/miguelgurrola019-spec/theeyes
python theeyes/theeyes.py --install
```

## Cómo usarla

1. Escribe:

```bash
the eyes
```

2. Copia esta contraseña:

```text
SC;+y.st?d67roIDz/3-R{K*Y0x=mb}4^!28k5lw%iB@e1G(_UNunHQZETvM[qFf$Lg,9j
```

3. Mantén pulsada la pantalla de Termux, toca **Pegar** y pulsa Enter. La contraseña no se ve al escribirla y tienes 3 intentos.
4. Espera a que el ojo se cierre.
5. En el menú, escribe el número de una función y pulsa Enter. Con `0` sales.

## Funciones

| N.º | Función | Qué hace |
|---|---|---|
| 1 | Mi red (IP) | Muestra tu IP local |
| 2 | Ping | Comprueba si un host responde |
| 3 | Buscar DNS | Muestra las IP de un dominio |
| 4 | Mis puertos | Busca puertos abiertos en tu propio equipo |
| 5 | Actualizar | Actualiza los paquetes de Termux |
| 6 | Almacenamiento | Muestra el espacio usado y libre |
| 7 | Batería | Muestra carga, estado y temperatura |
| 8 | Crear clave | Genera una contraseña aleatoria |
| 9 | Hash SHA-256 | Calcula el hash de un texto o archivo |
| 10 | Ver el ojo | Repite la animación |

## Actualizar la herramienta

```bash
cd ~/theeyes
git pull
python theeyes.py --install
```

## Problemas comunes

- **No funciona `the eyes`:** repite `python ~/theeyes/theeyes.py --install`.
- **Contraseña incorrecta:** cópiala completa y sin espacios.
- **La carpeta `theeyes` ya existe:** sigue los pasos de "Actualizar la herramienta".
- **Batería no funciona:** instala la app Termux:API desde F-Droid y ejecuta `pkg install termux-api`.
- **El dibujo se ve pequeño o con poco detalle:** reduce la letra pellizcando la pantalla.

## Desinstalar

```bash
rm $PREFIX/bin/the
rm -r ~/.theeyes ~/theeyes
```
