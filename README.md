# Simulación de la carga de un servidor web: proceso de difusión y Monte Carlo

Proyecto final de Procesos Estocásticos (Universidad Distrital).

📺 **Video de explicación del código:** https://youtu.be/hFMEVSGPAKM

## Estructura

| Ruta | Contenido |
|---|---|
| `proyecto.ipynb` | Código completo: Euler–Maruyama, verificaciones, validación de Monte Carlo y decisión de réplicas |
| `figuras/` | Figuras generadas por el cuaderno (las dos del reporte) |

## Reproducir

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/jupyter nbconvert --to notebook --execute --inplace proyecto.ipynb   # o abrir con jupyter lab
```

La semilla es fija (`SEMILLA = 20261129`), así que cada ejecución reproduce exactamente los números del reporte.
