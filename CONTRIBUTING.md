# Guía para Contribuir

¡Gracias por tu interés en contribuir al proyecto **LifeSkills for Power Women**!

## 📋 Cómo empezar

Consulta los [issues abiertos](https://github.com/DaliaEmpower/LifeSkills4PowerWomen/issues) y revisa si alguien ya trabaja en la tarea. Busca la etiqueta `good first issue` si es tu primera contribución o `help wanted` si quieres ayudar con una tarea pendiente.

1. En [LifeSkills4PowerWomen](https://github.com/DaliaEmpower/LifeSkills4PowerWomen), pulsa **Fork** y después **Create fork** para crear una copia en tu cuenta.
2. Sustituye `TU-USUARIO` por tu nombre de usuario de GitHub y clona tu copia.

   ```bash
   git clone https://github.com/TU-USUARIO/LifeSkills4PowerWomen.git
   cd LifeSkills4PowerWomen
   ```

3. Crea una rama para tu cambio. Este ejemplo usa una mejora de la guía.

   ```bash
   git switch -c docs/guia-contribuciones
   ```

## 🛠️ Prepara y comprueba tu cambio

- **Documentación**. Puedes editar Markdown sin instalar Python. Revisa la vista previa y comprueba los enlaces.
- **Datos**. Sigue las [indicaciones de Data](Data/Readme.md). Documenta la fuente, comprueba que puedas redistribuir los datos y evita incluir información personal.
- **Análisis**. Consulta la [guía de Notebooks](Notebooks/Readme.md) y las [fuentes sugeridas](README.md). Indica cómo obtener los datos y ejecuta todas las celdas en orden desde una sesión nueva, en Google Colab o en tu entorno local.

Para instalar las bibliotecas de análisis en tu equipo, crea un entorno virtual desde la raíz del proyecto. El ejemplo usa Python 3.11 en macOS o Linux.

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
python -c "import pandas, matplotlib, seaborn"
```

En Windows con PowerShell, usa `py -3.11 -m venv .venv` y `.\.venv\Scripts\Activate.ps1` para los dos primeros pasos.

## 🚀 Envía un Pull Request (PR)

1. Revisa los archivos modificados. Añade solo los que correspondan a tu tarea. En este ejemplo, el único archivo es `CONTRIBUTING.md`.

   ```bash
   git status --short
   git add CONTRIBUTING.md
   git diff --cached
   git diff --cached --check
   ```

2. Comprueba que el cambio no incluya credenciales, archivos de `.venv` ni resultados privados. Corrige cualquier aviso de formato, vuelve a añadir los archivos corregidos y sube tu rama al fork.

   ```bash
   git commit -m "Aclara cómo enviar contribuciones"
   git push -u origin docs/guia-contribuciones
   ```

3. En el repositorio original, abre **Pull requests → New pull request → compare across forks**. Elige `DaliaEmpower/LifeSkills4PowerWomen` y `main` como destino, y tu fork y `docs/guia-contribuciones` como origen.
4. Revisa la comparación. Usa un título que describa el cambio y explica qué problema resuelve, qué modificaste y cómo lo probaste. Si el PR resuelve un issue por completo, incluye `Closes #N` y sustituye `N` por su número.
5. Pulsa **Create pull request**. Si el equipo pide ajustes, haz los cambios en la misma rama, repite las comprobaciones, crea otro commit y ejecuta `git push`. El PR se actualizará automáticamente.

---

## 💡 **Reglas de Contribución**

- **Código Limpio**: Intenta seguir las buenas prácticas de Python (PEP8). Puedes usar herramientas como `flake8` para verificar el estilo.
- **Documentación**: Si agregas una nueva función o análisis, asegúrate de documentarlo de manera clara y concisa.
- **Testea tu Código**: Si es posible, prueba el código localmente antes de abrir un Pull Request. ¡Queremos evitar errores!

---

## 👥 **Código de Conducta**

Este proyecto sigue el [Código de Conducta de la Contributor Covenant](https://www.contributor-covenant.org/es/version/2/0/code_of_conduct/), para garantizar un entorno inclusivo y respetuoso para todos, todas y todes. Te pedimos que lo leas y lo sigas en todo momento.

---

## 💬 **Comunicación**

Si tienes alguna duda o necesitas orientación para contribuir, no dudes en abrir un "Issue" o contactar con los mantenedores del proyecto. También puedes participar en las discusiones del repositorio.

---

¡Esperamos tus contribuciones y que disfrutes del proceso! Hacktoberfest es una excelente oportunidad para aprender, colaborar y construir algo increíble. ¡Gracias por tu tiempo y apoyo!

---

Powered by ⚡ **Dalia ImaginEering** ⚡

© 2024 Dalia Empower | [Terms and Conditions](https://daliaempower.com/en/terminos-y-condiciones/) | [Privacy Notice](https://daliaempower.com/en/aviso-de-privacidad/)
