# Sistema automatizado de verificación de cheques con Deep Learning

## Descripción

Este proyecto implementa un sistema multi-etapa para detectar campos
en cheques bancarios, reconocer texto manuscrito mediante TrOCR
y verificar firmas.

## Arquitectura

Cheque
→ detección de campos
→ extracción de ROI
→ modelos TrOCR especializados
→ datos estructurados
→ verificación de firma

## Campos reconocidos

- Monto numérico
- Monto en palabras
- Nombre del beneficiario
- Fecha

## Dataset

Se utilizó el dataset:
shivalikasingh/cheques_sample_data

Distribución:

| Subconjunto | Imágenes |
|---|---:|
| Entrenamiento | 2800 |
| Validación | 800 |
| Prueba | 400 |

## Modelos

Todos los modelos OCR se inicializaron desde:

microsoft/trocr-small-handwritten

Se realizó fine-tuning independiente para cada campo.

## Resultados

| Campo | Exact Match | CER | WER |
|---|---:|---:|---:|
| Monto numérico | 36.02% | 0.3831 | — |
| Monto en palabras | 0.75% | 0.3629 | 0.5787 |
| Beneficiario | 25.75% | 0.2750 | 0.6485 |
| Fecha | 75.00% | 0.2500 | — |

## Instalación

```bash
git clone <URL_DEL_REPOSITORIO>
cd cheque-verification-trocr
pip install -r requirements.txt
