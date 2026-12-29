# Calculadora Epidemiológica de Dengue — SIVIGILA Colombia

Aplicación web clínica de una sola página para apoyo a la toma de decisiones y diligenciamiento de la **Ficha de Notificación Individual SIVIGILA** de dengue en Colombia (**Hospital de la Vega**, Cundinamarca).

## Características principales

- **Ficha oficial SIVIGILA en PDF (páginas 1 y 2 exactas):**
  - Cara A: Datos básicos (`FOR-R02.0000-001 V:08`)
  - Cara B: Datos complementarios (`FOR-R02.0000-075 V:00`, INS `210` Dengue, `220` Dengue grave, `580` Mortalidad por dengue)
  - Los datos diligenciados y las marcas `X` se superponen directamente sobre el formato oficial en tamaño carta (`215,9 × 279,4 mm`).
- **Clasificación clínica en tiempo real (A, B1, B2 y C):**
  - Antecedentes, comorbilidades y riesgo social personalizados por edad y sexo para **Grupo B1**.
  - Interpretación automática de hemograma, plaquetas (trombocitopenia leve, moderada y severa) y transaminasas (AST/ALT) según cortes de edad y sexo.
- **Evaluación del estado de hidratación (solo para resumen HC):**
  - Se activa automáticamente al marcar pérdidas de líquido (vómitos, diarrea, hipotensión ortostática, oliguria o somnolencia/irritabilidad).
  - Tablas diferenciadas para **adultos (≥ 18 años)** y **pediatría (< 18 años, AIEPI)**.
- **Cálculo de líquidos y medicamentos:**
  - Líquidos vía oral (Holliday-Segar en pediatría / meta en adultos) y cristaloides endovenosos por grupo.
  - Detección de obesidad (IMC) y cálculo automático/manual de **Peso Corporal Ideal (PCI)** para el ajuste hídrico.
  - Dosis y horario de **acetaminofén** por edad y peso.
- **Resumen para Historia Clínica (copiar y pegar):**
  - Incluye identificación, `SUBJETIVO`, `PARACLÍNICOS`, `IMPRESIÓN DIAGNÓSTICA` (`1. Síndrome febril agudo`, `1.1` dengue calculado, antecedentes B1, enfermedad diarreica aguda si aplica y estado de deshidratación), `CONDUCTA` y **recomendaciones médicas de egreso** (disponibles únicamente en estadio **A** o **B1**).

## Despliegue en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `calculadora-dengue-sivigila`).
2. Sube todos los archivos de este paquete a la raíz del repositorio (`index.html`, `README.md`, `manifest.json`, `sw.js`, `LICENSE`, `.gitignore`).
3. Ve a **Settings → Pages**.
4. En **Source**, selecciona `Deploy from a branch`, elige la rama `main` y carpeta `/ (root)`, y pulsa **Save**.
5. En pocos minutos tu calculadora estará disponible en `https://<tu-usuario>.github.io/<nombre-repositorio>/`.

*(También es compatible directamente con despliegue automático en Netlify conectando el repositorio).*

## Aviso médico

Esta herramienta es de apoyo a la decisión clínica y documentación epidemiológica. No reemplaza el juicio clínico del profesional de salud; verifique siempre las dosis, criterios y datos de la ficha SIVIGILA antes de su radicación.

## Autor

**William David Estevez Melo, MD, MSc** — Hospital de la Vega, Cundinamarca, Colombia.
